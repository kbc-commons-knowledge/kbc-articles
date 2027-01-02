# 金仓数据库(KingbaseES)插件sys_stat_statements：精准锁定慢SQL瓶颈

当业务响应变慢、数据库CPU飙升时，金仓数据库(KingbaseES)中的sys_stat_statements插件可以把历史SQL执行统计转化为可读指标，帮助DBA从“盲猜”走向数据驱动，精准锁定慢SQL瓶颈。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/da24886d-c4da-4482-83a7-bf2e42b82fb1.webp)

业务系统突然变慢、数据库CPU飙升，而开发人员面对满屏日志却无从下手——这样的场景并不少见。有人第一反应是重启服务，或者盲目地给所有表加索引，结果问题没解决，系统反而更加脆弱。对DBA和技术管理者来说，这种“盲猜式”的性能调优不仅低效，而且危险。真正的瓶颈定位不应依赖运气，而应依赖数据。

当查询响应时间超出预期，或者系统吞吐量出现异常波动时，你需要的是一个能看见“后台发生了什么”的工具。在KingbaseES（KES）中，这个工具就是`sys_stat_statements`插件。它并不是用来执行SQL的，而是用来记录和分析已经执行过的SQL语句的统计信息。借助它，你可以从海量执行记录中揪出消耗资源最多的“TOP SQL”，从而把优化精力集中在真正影响业务的地方。

## 先厘清能力边界

在深入技术细节之前，需要明确`sys_stat_statements`的能力边界，避免把它误用为通用性能诊断工具。很多初学者容易把它与`pg_stat_activity`或`EXPLAIN`混淆。下面的对照表可以帮你更清晰地理解它的定位：

| 场景/需求 | 是否适用 sys_stat_statements | 替代方案/说明 |
| --- | --- | --- |
| 定位长期运行、高频执行的慢SQL | **适用** | 该插件专门统计历史执行开销，适合发现“积少成多”的性能杀手。 |
| 排查当前正在卡死的阻塞会话 | 不适用 | 应使用`pg_stat_activity`查看当前活跃会话状态及锁等待情况。 |
| 分析单条SQL的执行计划与成本 | 不适用 | 应使用`EXPLAIN`或`EXPLAIN ANALYZE`获取具体的执行路径和节点耗时。 |
| 实时监控数据库的瞬时CPU峰值 | 不适用 | 该插件提供的是累积统计，存在时间窗口延迟，不适合毫秒级实时监控。 |
| 识别因参数未共享导致的重复编译开销 | **适用** | 通过统计同一SQL文本的不同`queryid`，可发现未使用绑定变量导致的冗余开销。 |

从表中可以看出，`sys_stat_statements`的核心价值在于**“历史统计”**与**“聚合分析”**。它不关心某条SQL当前是否正在运行，也不关心具体的执行计划树长什么样；它关心的是：这条SQL过去一段时间被调用了多少次、总耗时多少、平均耗时多少。这些累积数据是发现性能瓶颈最直观的依据。

## 归一化与QueryID：插件如何“看见”SQL

要理解`sys_stat_statements`为何精准，需要深入其底层工作原理。在KingbaseES V9版本中，该插件已实现内置化管理，这意味着你无需像早期版本那样手动编译安装.so文件，初始化实例时即可自动加载，极大地降低了使用门槛。

其核心机制在于**“文本归一化”**与**“QueryID计算”**。当一条SQL语句在数据库中执行时，插件会捕获其原始文本，并进行标准化处理。例如，对于`SELECT * FROM users WHERE id = 1`和`SELECT * FROM users WHERE id = 2`，在语义上它们是同一条SQL。插件会将常量值替换为占位符`?`，从而生成唯一的`queryid`。这样，无论参数如何变化，只要SQL结构不变，它们的统计信息就会累加到同一条记录中。

这种设计解决了[数据库性能](https://docs.kingbase.com.cn/cn/KES-V9R1C10/administration/troubleshooting/%E6%95%B0%E6%8D%AE%E5%BA%93%E6%80%A7%E8%83%BD)分析中的一个巨大痛点：如果每次参数不同都视为新SQL，那么统计视图将膨胀到无法阅读的程度。通过聚合，你可以清晰地看到，“查找用户”这个动作虽然参数不同，但总共执行了10万次、总耗时100秒，这才是真正的性能瓶颈所在。

此外，插件还区分了顶层SQL与子层SQL。在KingbaseES中，你可以通过查询不同的视图来观察不同层级的开销。例如，`sys_stat_statements`视图展示顶层SQL，而`sys_stat_statements_all`则包含顶层和子层SQL。这对于排查复杂的存储过程或PL/SQL函数内部的性能问题尤为重要。

## 让统计真正可用：关键配置参数

在KingbaseES中启用`sys_stat_statements`并非简单地开启一个开关，合理的参数配置直接决定了统计数据的准确性和可用性。以下是适用于大多数业务场景的生产环境配置建议。

首先，你需要修改`kingbase.conf`配置文件，把插件加载到共享内存库中。这是插件生效的前提，因为插件需要在数据库启动时就初始化统计数据结构。

```sql
# kingbase.conf
shared_preload_libraries = 'sys_stat_statements'
```

加载插件后，你需要调整以下关键参数：

1.  **`sys_stat_statements.max`**：该参数定义了插件能够跟踪的最大唯一SQL语句数量。默认值通常较小，建议根据业务复杂度设置为`10000`或更高。如果设置过小，新的SQL可能会覆盖旧的统计信息，导致数据丢失。
2.  **`sys_stat_statements.track`**：这是控制采集范围的核心参数。
    -   设置为`'top'`（默认推荐）：仅追踪顶层SQL语句。这适用于绝大多数场景，能有效减少插件自身的开销，同时覆盖90%以上的性能瓶颈。
    -   设置为`'all'`：追踪顶层及所有子层SQL语句。如果你需要优化复杂的PL/SQL函数或存储过程，必须将该值设为`'all'`，否则函数内部的SQL开销将无法被统计。
3.  **`compute_query_id`**：建议设置为`'auto'`，确保系统自动计算QueryID，这是实现SQL文本归一化的基础。

配置完成后，需要重启数据库实例以使`shared_preload_libraries`参数生效。对KingbaseES V9用户而言，这一过程非常简洁，无需复杂的插件安装步骤，只需修改配置并重启即可。

## 从统计视图提炼优化方向

配置完成只是第一步，真正的价值在于如何解读`sys_stat_statements`生成的统计视图。在KingbaseES中，你可以通过查询`sys_stat_statements`视图来获取关键指标。

一个典型的排查流程如下：

1.  **查询总耗时最高的SQL**：
    
    ```sql
    SELECT query, calls, total_exec_time, mean_exec_time 
    FROM sys_stat_statements 
    ORDER BY total_exec_time DESC 
    LIMIT 10;
    ```
    
    这条命令会列出过去一段时间内总执行时间最长的前10条SQL。如果某条SQL的`calls`（调用次数）很高，且`mean_exec_time`（平均耗时）也很高，那么它就是首要优化对象。
    
2.  **查询平均耗时最高的SQL**：
    
    ```sql
    SELECT query, calls, mean_exec_time 
    FROM sys_stat_statements 
    ORDER BY mean_exec_time DESC 
    LIMIT 10;
    ```
    
    有些SQL可能调用次数不多，但每次执行都非常慢（例如全表扫描）。这类SQL对单次用户体验影响巨大，需要通过`mean_exec_time`来识别。
    
3.  **分析[PL/SQL](https://docs.kingbase.com.cn/cn/KES-V9R1C10/application/application-develop-guide/kes-vs-oracle/kes-vs-oracle-5)内部开销**：  
    如果你将`sys_stat_statements.track`配置为`'all'`，可以查询`sys_stat_statements_all`视图。它将揭示存储过程内部调用的具体SQL开销，帮助你判断是存储过程逻辑复杂，还是内部查询效率低下。
    

在KingbaseES的实际项目中，我们常结合`sys_stat_statements_reset()`函数来定期重置统计信息。这对于分析“特定时间段”内的性能变化非常有用，例如在发布新版本后重置统计信息，并观察新代码带来的性能影响。

需要注意的是，出于安全考虑，非超级用户无法查看其他用户执行的SQL文本或`queryid`。这确保了统计数据的隔离性和安全性，同时也提醒DBA在配置多租户环境时，需要合理分配权限。

## 结语与核验责任

`sys_stat_statements`是KingbaseES中用于精准定位慢SQL瓶颈的利器。它通过聚合统计和归一化技术，把复杂的数据库执行历史转化为可读、可分析的指标。从配置`kingbase.conf`到查询统计视图，每一步都旨在帮助你从“盲猜”走向“数据驱动”的性能优化。

**核心要点总结**：启用插件需修改`shared_preload_libraries`；常规优化使用`track='top'`，PL/SQL优化需改为`'all'`；优先关注`total_exec_time`和`mean_exec_time`这两个核心指标。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件、参数默认值及版本差异请以电科金仓KingbaseES官方文档为准。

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
-   [拾光速递](https://bbs.kingbase.com.cn/forumDetail?articleId=b90ac273f11d3a852cec2a41bcd9bffb)：每月社区精选，汇总热门活动、精华文章、热门问答等核心内容，助你一键掌握最新动态与技术热点。
-   [KingbaseFlySync实践探索](https://www.kingbase.com.cn/KingbaseFlySync/)：异构数据源之间的大规模数据流转与实时同步
-   [金仓一体机建设百科](https://www.kingbase.com.cn/KXData-explorer/)：金仓数据库一体机建设百科，提供一体机相关的技术文档和实践指南。

**开源资源：**

-   [GitHub – Kingbase-docs](https://github.com/hgsandy/Kingbase-docs)：金仓数据库文档开源仓库，欢迎 Star 与贡献。
-   [Gitee – Kingbase-docs](https://gitee.com/hgsandy/kingbase-docs)：金仓数据库文档国内镜像仓库，访问更便捷。

欢迎访问以上资源，开启您的金仓数据库之旅！
