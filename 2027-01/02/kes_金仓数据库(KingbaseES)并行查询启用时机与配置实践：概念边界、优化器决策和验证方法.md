# 金仓数据库(KingbaseES)并行查询启用时机与配置实践：概念边界、优化器决策和验证方法

当报表查询在千万级大表上因聚合统计而卡顿时，金仓数据库(KingbaseES)的并行查询往往是最先值得评估的优化方向，而不是立刻增加硬件。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/e84f8b09-d4d2-44b3-ac3e-6c20a63529ab.png)

在 KingbaseES V9 的运维实践中，经常看到服务器有 32 核甚至更多，数据库却像单核在跑：优化器有时选择串行，有时又开启并行后因进程间通信开销反而变慢。并行查询并不是“打开就生效”的万能开关，它受成本模型和适用场景约束。下面从概念边界、优化器决策、配置步骤和验证方法几个层面展开。

## 并行执行的价值与适用边界

并行查询不是简单的多线程，而是一套资源调度机制。在 KingbaseES V9 中，优化器可以为同一条 SQL 启动多个后台工作进程（Background Worker），协同完成大表扫描、聚合和连接操作。可以把主进程中的 Gather 节点理解为任务分配和结果汇总者，多个 Worker 则分别扫描表的不同数据块，或者完成局部聚合计算。

以 `SELECT count(*) FROM large_table` 为例，串行执行时只有一个进程遍历全表；启用并行后，多个 Worker 同时扫描表的不同区间，最后由 Gather 节点汇总结果。它的核心价值是打破单线程瓶颈，利用现代服务器普遍具备的多核能力。

但并行查询有明确边界。它主要面向大表扫描（Parallel Seq Scan / Parallel Index Scan）和复杂聚合（Partial Aggregate），不适合高频短查询（OLTP）。因为并行查询需要启动 Worker 进程、划分数据分片、传输并合并结果，这些动作本身会带来启动开销（Setup Cost）和通信开销（Tuple Cost）。对于毫秒级响应的简单查询，额外开销可能超过并行带来的收益。

因此，判断是否启用并行查询时，应优先看查询特征：数据量大、计算复杂、执行时间较长。这类查询更可能通过并行把串行执行时间压缩下来。

## 优化器为什么选择串行：成本模型与关键参数

即使配置了并行，查询仍可能串行执行。原因在于 KingbaseES V9 优化器会在生成执行计划时比较并行收益与开销；如果判断并行加速无法抵消启动 Worker 和传输数据的成本，就会选择串行。

要影响优化器的判断，需要理解几个参数。`min_parallel_table_scan_size` 定义表大小超过阈值后优化器才考虑并行，KingbaseES V9 的默认值通常为 8MB。也就是说，几百 KB 的小表即使配置了更多 Worker，优化器也可能认为并行不划算。

`max_parallel_workers_per_gather` 限制单个 Gather 节点可使用的最大 Worker 数，建议值通常在 4-8 之间，需要结合业务负载和系统资源调整。Worker 过多会带来频繁的上下文切换，反而降低效率。

成本参数 `parallel_tuple_cost` 和 `parallel_setup_cost` 分别估算 Worker 间传输元组的成本和启动并行组的成本。值越小，优化器越倾向于并行。实际调优中，如果发现优化器经常保守地选择串行，可以适当调低这些值，但要谨慎评估；过低可能让优化器在不合适的场景下强行并行，造成性能抖动。

以[金仓数据](https://www.kingbase.com.cn/news/details_584_119289.html)库为例，并行查询方案高度依赖优化器的精确估算。调整这些参数，本质上是微调优化器偏好，使其更贴合硬件环境和业务特征。

## 配置落地：从全局参数到表级并行度

在项目中启用并行查询，建议先确认业务中存在大表（如日志表、订单表）的复杂查询，服务器有足够空闲 CPU 核心，并检查当前 `max_parallel_workers` 和 `max_parallel_workers_per_gather` 配置。

配置步骤如下：

1.  **全局配置**：在 `kingbase.conf` 中设置 `max_parallel_workers`（实例总并行数）和 `max_parallel_workers_per_gather`（单查询并行数）。例如：
    
    ```sql
    max_parallel_workers = 16
    max_parallel_workers_per_gather = 4
    ```
    
2.  **表级控制**：对特定大表执行 `ALTER TABLE ... SET (parallel_workers = N)`，指定该表的并行度，覆盖全局默认值。
3.  **成本调优**：根据实测结果调整 `parallel_tuple_cost` 和 `parallel_setup_cost`。默认值可能偏保守，可适当降低以鼓励并行。

预期的输出是：优化器执行计划中出现 `Gather` 和 `Parallel Seq Scan` 节点，查询执行时间明显缩短，CPU 利用率更均衡。

核验时建议使用 `EXPLAIN ANALYZE` 确认执行计划是否包含并行节点；监控数据库服务器 CPU 使用情况，确认多个核心被有效利用；对比开启并行前后的查询耗时，确认性能提升且没有资源争抢。配置只是第一步，持续监控和调优才是保障性能的关键。

## 适用场景与反例对照

下面的对照表基于[金仓](https://www.kingbase.com.cn/news/details_584_194103.html)数据库实际运行经验整理，可用于快速判断典型场景是否适合并行查询。

| 场景描述 | 是否适用并行查询 | 原因分析 | 建议操作 |
| --- | --- | --- | --- |
| 千万级订单表，按月份聚合统计总额 | **是** | 数据量大，计算复杂，并行收益远大于启动开销 | 启用并行，调整 `max_parallel_workers` |
| 用户登录验证，单条记录查询 | **否** | 查询极快，并行启动开销超过查询本身耗时 | 保持串行，优化索引或[连接池](https://docs.kingbase.com.cn/cn/KES-V9R1C10/question/interface/java/connection-pool) |
| 实时大屏，每秒更新一次的小表计数 | **否** | 高频短查询，并行会导致资源争抢和上下文切换开销 | 考虑物化视图或缓存，而非并行查询 |
| 历史数据归档，批量删除或移动 | **是** | 大表扫描，IO 密集型，并行可显著加速 | 启用并行，监控 IO 带宽 |

**使用提醒**：

- **OLTP 场景慎用**：高频短查询的并行启动开销（Setup Cost）可能得不偿失。
- **资源监控**：并行查询会消耗更多 CPU 和内存，需要确保系统资源充足，避免影响其他关键业务。
- **版本差异**：不同版本的 KingbaseES 在并行查询默认参数和实现细节上可能存在差异，请以对应版本的官方文档为准。

并行查询是 KingbaseES V9 提升大数据分析性能的重要工具，但不是银弹。只有理解原理、明确边界并持续调优，才能发挥其价值。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

* * *

**💡 更多资源推荐**

如果您希望更深入地了解金仓数据库（KingbaseES）及其在各行业的应用实践，我们为您整理了以下官方资源，助您快速上手、高效开发与运维：

- [金仓社区](https://bbs.kingbase.com.cn/)：技术交流、问题答疑、经验分享的一站式互动平台，与DBA和开发者同行共进。
- [金仓解决方案](https://www.kingbase.com.cn/solution/details_522_491.html)：一站式全栈数据库迁移与云化解决方案，兼容多源异构数据平滑迁移，保障业务高可用、实时集成与持续高性能。
- [金仓案例](https://www.kingbase.com.cn/category/case.html)：真实用户场景与落地成果，展现金仓数据库在高可用、高性能、信创适配等方面的卓越能力。
- [金仓文档](https://docs.kingbase.com.cn/)：权威、详尽的产品手册与技术指南，涵盖安装部署、开发编程、运维管理等全生命周期内容。
- [金仓知识库](https://bbs.kingbase.com.cn/knowledge)：结构化知识图谱与常见问题解答，快速定位技术要点。
- [用户实践](https://bbs.kingbase.com.cn/blog)：汇聚用户真实心得与实践智慧，让你的数据库之旅有迹可循。
- [免费在线体验](https://kesonline.kingbase.com.cn/)：无需安装，即开即用，快速感受KingbaseES核心功能。
- [免费下载](https://www.kingbase.com.cn/download.html)：获取最新版安装包、驱动、工具及补丁，支持多平台与国产芯片环境。
- [数字化建设百科](https://www.kingbase.com.cn/explore/)：涵盖数字化战略规划、数据集成、指标管理、数据库可视化应用等各个方面的应用，助力企业数字化转型。
- [拾光速递](https://bbs.kingbase.com.cn/forumDetail?articleId=b90ac273f11d3a852cec2a41bcd9bffb)：每月社区精选，汇总热门活动、精华文章、热门问答等核心内容，助您一键掌握最新动态与技术热点。
- [KingbaseFlySync实践探索](https://www.kingbase.com.cn/KingbaseFlySync/)：异构数据源之间的大规模数据流转与实时同步
- [金仓一体机建设百科](https://www.kingbase.com.cn/KXData-explorer/)：金仓数据库一体机建设百科，提供一体机相关的技术文档和实践指南。

**开源资源：**

- [GitHub – Kingbase-docs](https://github.com/hgsandy/Kingbase-docs)：金仓数据库文档开源仓库，欢迎 Star 与贡献。
- [Gitee – Kingbase-docs](https://gitee.com/hgsandy/kingbase-docs)：金仓数据库文档国内镜像仓库，访问更便捷。

欢迎访问以上资源，开启您的金仓数据库之旅！
