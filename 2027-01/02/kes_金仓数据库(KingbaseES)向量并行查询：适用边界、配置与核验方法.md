# 金仓数据库(KingbaseES)向量并行查询：适用边界、配置与核验方法

在向量检索场景里，金仓数据库(KingbaseES)的并行查询常被误认为是一项“打开就快”的开关。面对数百万条高维向量，相似度检索或向量连接查询一旦变慢，很多团队会先加内存、再期待多核 CPU 自动加速，结果却可能看到查询仍然很慢，甚至因为资源争用拖慢其他业务。并行查询并不是无条件生效的加速器；它需要额外的协调进程和元组传输开销，数据量小或单核扫描已经足够快时，强行并行反而会增加调度成本。本文围绕金仓数据库(KingbaseES)的向量能力（KES [Vector](https://www.kingbase.com.cn/product/details_726_371139.html)），说明并行查询的适用边界、关键参数、配置步骤和核验方法，帮助技术决策者判断何时值得开启，以及如何确认它确实带来了收益。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/180a29a5-a2d1-433a-af54-28ddab7cd129.webp)

## 先划边界：哪些向量查询值得并行

并行查询允许优化器为同一条 SQL 启动多个后台工作进程（Background Worker），协同完成大表扫描、聚合和连接。在 KingbaseES V9 的向量数据模型中，这一机制与传统关系型数据遵循相同逻辑：只有查询涉及的数据量足够大，并行收益超过启动和管理多个 worker 的开销时，并行才有意义。下面这张对照表可作为快速判断依据。

| 场景特征 | 是否建议开启并行 | 原因分析 | 替代/优化方案 |
| --- | --- | --- | --- |
| 向量表行数 > 100万，且查询涉及全表扫描或大范围索引扫描 | **是** | 数据块划分后，多 worker 可显著降低扫描时间，收益大于启动开销。 | 调整 `max_parallel_workers_per_gather` 至 4-8。 |
| 高维向量（如 768 维以上）的精确相似度检索，且过滤条件复杂 | **视情况** | 向量计算本身消耗 CPU，若 IO 瓶颈不明显，并行可能因 CPU 争用效果不佳。 | 优先优化索引类型（如 HNSW 参数），或使用 Partial Aggregate。 |
| 向量表行数 < 10万，或查询仅返回少量结果（Top-K） | **否** | 小表扫描速度快，[worker](https://bbs.kingbase.com.cn/forumDetail?articleId=cc904a06de739e3444fd230ada57fd87) 启动和结果汇总的开销超过扫描节省的时间。 | 关闭并行，依赖单线程快速扫描。 |
| OLTP 高频短查询（如实时推荐接口） | **否** | 并行查询的延迟抖动可能影响在线业务的响应时间稳定性。 | 使用连接池，优化应用层逻辑，避免长事务。 |
| 系统资源已饱和（CPU 100% 或内存不足） | **否** | 并行会加剧资源争用，可能导致系统不稳定或 OOM。 | 扩容资源或限制并发查询数量。 |

表格说明：并行不是默认开启即最优，需要按数据规模与查询类型权衡。在[金仓](https://www.kingbase.com.cn/news/details_584_194103.html)数据库中，优化器会基于统计信息和成本估算做决定，管理员可以通过参数调优引导优化器行为。

## 并行执行在向量表上的形态

在 KingbaseES V9 中，并行查询把大任务拆成多个子任务，由后台工作进程（Worker）并行执行，主进程通过 Gather 节点收集并汇总结果。向量查询中常见的是 `Parallel Seq Scan` 或 `Parallel Index Scan`：数据库把表的数据块划分为多个区间，每个 Worker 扫描其中一部分。若查询包含聚合操作（例如计算平均向量），还会出现 `Partial Aggregate`：各 Worker 先做局部聚合，生成部分结果，再由 Gather 节点完成最终聚合。这种分而治之的方式能利用多核 CPU，但前提是扫描和聚合的工作量足以摊平并行开销。

优化器是否选择并行，受一组“门槛”和“上限”参数影响：

- `min_parallel_table_scan_size`：表大小超过该阈值时才考虑并行，默认 8MB。若向量表经过压缩或索引优化后实际扫描数据量低于该值，优化器会放弃并行。对于大规模向量数据，默认值通常不是瓶颈，但仍需确认表足够大。
- `max_parallel_workers_per_gather`：单个 Gather 节点可使用的最大 Worker 数，建议设置为 4-8。过高会让单条查询占用过多 CPU 核心，影响其他查询；过低则难以发挥并行优势。
- `max_parallel_workers`：整个实例允许的最大并行 Worker 总数。它是全局限制，需要考虑其他查询也在使用并行资源；设置过小会让需要并行的查询因资源不足而退化为串行。
- `parallel_tuple_cost` 与 `parallel_setup_cost`：分别影响并行传输元组和并行启动的成本估算。降低这些值会让优化器更倾向并行计划，但向量数据体积较大，传输成本通常较高，因此不建议盲目降低，以免优化器误判。

## 落地配置：从资源评估到执行计划

实际项目中配置金仓向量数据库的并行查询，需要按步骤评估资源、修改配置并验证计划，而不只是改一个参数。

第一步，评估系统资源。开启并行前确认服务器 CPU 核心数与内存容量。并行查询是 CPU 密集型任务，每个 Worker 都需要独立的 CPU 时间和内存空间（如 `work_mem`）。CPU 核心数不足时，设置过高的并行度只会增加进程上下文切换开销。

第二步，修改 `kingbase.conf`。以下是推荐的初始配置示例：

```sql
-- 设置整个实例最大并行 worker 数为 16
max_parallel_workers = 16

-- 设置单个查询最大并行 worker 数为 4
max_parallel_workers_per_gather = 4

-- 设置考虑并行的最小表大小为 1GB（针对大型向量表）
min_parallel_table_scan_size = 1GB

-- 启用并行查询（默认通常已启用）
enable_parallel_query = on
```

这里需要注意，`min_parallel_table_scan_size` 的默认值 8MB 对向量数据库可能偏小，因为向量数据通常体积较大。将其调整为 1GB 或更高，可以避免小表扫描时的无效并行尝试，减少优化器计算负担。

第三步，验证配置是否生效。使用 `EXPLAIN` 或 `EXPLAIN ANALYZE` 查看查询计划，例如：

```sql
EXPLAIN (ANALYZE, BUFFERS, COSTS, VERBOSE)
SELECT * FROM vector_table
WHERE embedding <-> '[1.0, 2.0, ...]' < 0.5;
```

在输出中寻找 `Gather` 节点和 `Parallel Seq Scan`（或 `Parallel Index Scan`）节点。如果存在这些节点，并且 `Workers Planned` 与 `Workers Run` 显示有 Worker 参与，说明并行查询已成功开启。如果只看到 `Seq Scan` 而没有 `Gather` 节点，说明优化器选择了串行计划；此时应检查表是否太小、统计信息是否过时，或参数配置是否不当。

## 用统计视图核验效果

配置完成并不代表任务结束，核验和调优才能确认并行查询是否发挥效能。在金仓数据库中，可以通过 `sys_stat_statements` 扩展追踪并行查询执行情况。该视图提供 SQL 执行统计信息，包括执行次数、解析时间、共享缓冲区命中情况以及临时缓冲区使用情况。通过查询该视图，可以识别哪些向量查询使用了并行及其性能表现。

```sql
SELECT query, calls, total_exec_time, mean_exec_time
FROM sys_stat_statements
WHERE query LIKE '%vector%'
ORDER BY total_exec_time DESC;
```

核验时重点看以下指标：

1. **并行度匹配**：检查 `Workers Run` 是否等于 `Workers Planned`。若不一致，说明部分 Worker 未能成功启动，可能是资源不足或锁竞争导致。
2. **成本收益比**：对比开启并行前后的执行时间。若并行查询没有显著缩短时间甚至更长，说明并行开销过大，可能需要调整 `max_parallel_workers_per_gather`，或重新评估表大小阈值。
3. **资源利用率**：用 `top` 或 `htop` 等操作系统工具监控 CPU。并行期间 CPU 使用率未显著上升，说明并行没有有效利用多核；CPU 使用率过高且伴随大量上下文切换，则说明并行度过高。

此外，还要关注 `work_mem`。并行查询会为每个 Worker 分配独立的 `work_mem` 空间；设置过小可能导致排序或哈希操作溢出到磁盘，严重影响性能。应根据并发查询数量和可用内存合理设置 `work_mem`，确保大部分向量计算和聚合在内存中完成。

定期更新表统计信息也很重要。表分布发生变化后，优化器可能基于过时统计信息做出错误的并行决策。可使用 `ANALYZE` 命令手动更新统计信息，让优化器准确评估数据规模和分布，从而选择更优执行计划。

## 结语

金仓数据库(KingbaseES)向量数据库的并行查询是一项有力的性能优化手段，但并非银弹。技术决策者应结合数据规模、查询类型和系统资源审慎评估是否开启并行，并通过合理参数配置与持续监控核验，使其在实际业务中发挥价值。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考

* * *

**💡 更多资源推荐**

如果您希望更深入地了解金仓数据库（KingbaseES）及其在各行业的应用实践，我们为您整理了以下官方资源，助您快速上手、高效开发与运维：

-   [金仓社区](https://bbs.kingbase.com.cn/)：技术交流、问题答疑、经验分享的一站式互动平台，与DBA和开发者同行共进。
-   [金仓解决方案](https://www.kingbase.com.cn/solution/details_522_491.html)：一站式全栈数据库迁移与云化解决方案，兼容多源异构数据平滑迁移，保障业务高可用、实时集成与持续高性能。
-   [金仓案例](https://www.kingbase.com.cn/category/case.html)：真实用户场景与落地成果，展现金仓数据库在高可用、高性能、信创适配等方面的卓越能力。
-   [金仓文档](https://docs.kingbase.com.cn/)：权威、详尽的产品手册与技术指南，涵盖安装部署、开发编程、运维管理等全生命周期内容。
-   [金仓知识库](https://bbs.kingbase.com.cn/knowledge)：结构化知识图谱与常见问题解答，快速定位技术要点。
-   [用户实践](https://bbs.kingbase.com.cn/blog)：汇聚用户真实心得与实践智慧，让你的数据库之旅有迹可循。
-   [免费在线体验](https://kesonline.kingbase.com.cn/)：无需安装，即开即用，快速感受KingbaseES核心功能。
-   [免费下载](https://www.kingbase.com.cn/download.html)：获取最新版安装包、驱动、工具及补丁，支持多平台与国产芯片环境。
-   [数字化建设百科](https://www.kingbase.com.cn/explore/)：涵盖数字化战略规划、数据集成、指标管理、数据库可视化应用等各个方面的应用，助力企业数字化转型。
-   [拾光速递](https://bbs.kingbase.com.cn/forumDetail?articleId=b90ac273f11d3a852cec2a41bcd9bffb)：每月社区精选，汇总热门活动、精华文章、热门问答等核心内容，助您一键掌握最新动态与技术热点。
-   [KingbaseFlySync实践探索](https://www.kingbase.com.cn/KingbaseFlySync/)：异构数据源之间的大规模数据流转与实时同步
-   [金仓一体机建设百科](https://www.kingbase.com.cn/KXData-explorer/)：金仓数据库一体机建设百科，提供一体机相关的技术文档和实践指南。

**开源资源：**

-   [GitHub – Kingbase-docs](https://github.com/hgsandy/Kingbase-docs)：金仓数据库文档开源仓库，欢迎 Star 与贡献。
-   [Gitee – Kingbase-docs](https://gitee.com/hgsandy/kingbase-docs)：金仓数据库文档国内镜像仓库，访问更便捷。

欢迎访问以上资源，开启您的金仓数据库之旅！
