# 方案推演｜从 MySQL 迁移到金仓数据库(KingbaseES)：DBA 的可观测性建设与异常处置独白

本文以从 MySQL 迁移到金仓数据库(KingbaseES) 的假设场景为线索做方案推演，实际效果仍需在目标环境中验证。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/cd224537-146c-401a-bde4-df26bfa988c7.png)

凌晨三点，监控大屏上的延迟曲线突然拉平，紧接着报错日志开始刷屏。

那一刻我盯着屏幕，手心全是汗。

这不是我第一次做数据库迁移，但这一次要从 MySQL 迁到电科金仓（原人大金仓）的 [KingbaseES](https://www.kingbase.com.cn/news/details_584_21993.html)。此前我在脑海里预演过很多故障场景，可当告警真正响起，那种“未知”带来的压迫感仍然真实得让人窒息。

如果问我，从 [MySQL](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/best_practice/mysql_best_practice) 迁移过来最担心什么？

不是 SQL 语法不兼容，也不是迁移工具 KDTS 跑不完数据。我真正担心的是**黑盒**。

在 MySQL 时代，我们有 `performance_schema`、`sys` 库和熟悉的慢查询日志。到了金仓，虽然兼容 [PostgreSQL](https://www.kingbase.com.cn/solution/details_522_30276.html) 生态与语法，但那些“老朋友”不见了。

查询变慢该看谁？连接数爆了该找谁？

这就是本文要分享的——**可观测性异常处置单**。它不是官方手册的搬运，而是我在适配 KingbaseES 博客站时，用无数个深夜换来的实战记录。

* * *

## 方案推演的前提与验证路径

在动手之前先明确几个核心假设，它们决定了后续可观测性策略。

**假设一：兼容模式下的行为一致性**  
我们假设金仓数据库(KingbaseES) 的 [MySQL](https://bbs.kingbase.com.cn/blogDetail?postsId=468f853b9fc311d1e10cbe81342964c5) 兼容模式，在大多数 DML 和 DDL 操作上与原生 MySQL 高度一致。  
*验证步骤*：在测试环境选取 100 条典型业务 SQL，分别在 MySQL 和 KingbaseES 上执行，对比执行计划（Explain Plan）和返回结果集。  
*注意*：兼容不等于完全一致，涉及字符集、时区、默认值等边界条件时必须逐项验证。

**假设二：可观测性工具的迁移路径**  
我们假设无法直接使用 MySQL 的原生监控脚本，必须建立基于 KingbaseES 系统视图的新监控体系。  
*验证步骤*：检查 KingbaseES 的 `sys_stat_activity`、`sys_stat_statements` 等系统视图，确认其字段定义与 MySQL 的 `information_schema` 或 `performance_schema` 是否可映射。

**假设三：迁移工具的可控性**  
我们假设使用 KDTS（Kingbase Data Transformation Service）进行对象与数据搬迁时，能够捕获迁移过程中的异常并记录日志。  
*验证步骤*：模拟中断、网络抖动、数据冲突等场景，验证 KDTS 的重试机制和错误报告是否完整。

> 声明：以上为方案推演及假设，具体适用条件以对应版本的官方资料为准。

* * *

## 为什么决定重构可观测性

迁移初期，团队内部有过激烈争论。

一部分同事认为：“既然兼容 MySQL 生态，那直接复用现有的 Zabbix 监控模板不就行了？”

我摇了摇头。

兼容，指的是**语法和应用层**的兼容，而不是**运维层**的完全一致。

KingbaseES 内核虽然兼容 PostgreSQL 生态与语法，但其内部实现、锁机制、事务隔离级别的细节，都与 MySQL 有本质区别。

**最真实的担忧是：**  
当业务出现性能抖动时，我拿着 MySQL 的监控指标去分析 KingbaseES，就像拿着西医的体检报告去给中医把脉——方向错了，努力白费。

我们需要一套**属于金仓自己的可观测性体系**。

* * *

## 迁移初期的“盲人摸象”

迁移实施的第一周，简直是灾难。

我们使用 KDTS 完成了数据搬迁，应用也顺利切换上线。但第二天，DBA 群里就炸了锅。

“为什么这个查询突然变慢了？”  
“连接池满了，但数据库进程数没满？”  
“死锁？不，是锁等待！”

我打开 KingbaseES 的日志，发现满屏都是 `LOG: duration: xxx ms statement: ...`。

这就是 PostgreSQL 系数据库的典型日志格式。但在 MySQL 时代，我们更习惯看 `Slow Query Log` 的格式化输出，或者直接用 `pt-query-digest` 分析。

**挑战一：慢查询日志的解析**  
KingbaseES 的慢查询日志虽然可以通过 `log_min_duration_statement` 参数开启，但其格式与 MySQL 不同。  
*应对*：我们需要编写新的日志解析脚本，或者使用 KES OPS 等集中运维管控一体化平台，将日志标准化。

**挑战二：锁等待的可视化**  
在 MySQL 中，`SHOW ENGINE INNODB STATUS` 是排查锁问题的利器。在 KingbaseES 中，我们需要查询 `sys_locks` 和 `sys_stat_activity` 视图。  
*应对*：编写 SQL 脚本，实时监控 `sys_stat_activity` 中 `wait_event_type` 为 `Lock` 的会话，并关联 `sys_locks` 视图，找出阻塞链。

**挑战三：执行计划的获取**  
MySQL 的 `EXPLAIN` 输出直观易懂。KingbaseES 同样支持 `EXPLAIN` 和 `EXPLAIN ANALYZE`，但输出格式是 JSON 或 ASCII 树状图。  
*应对*：引入可视化工具，如 KES Studio，或在运维脚本中集成 JSON 解析器，将执行计划转化为可读性更强的格式。

* * *

## 凌晨三点的“死锁”事件

真正让我意识到可观测性重要性的，是那个凌晨三点的“死锁”事件。

业务反馈，部分接口响应超时，但 CPU 和内存使用率正常。

我登录数据库，发现 `sys_stat_activity` 中有很多会话处于 `idle in transaction` 状态。

在 MySQL 中，我们可能会直接去查 `information_schema.innodb_locks`。但在 KingbaseES 中，我们需要查 `sys_locks`。

我快速编写了一条查询语句：

```sql
SELECT 
    a.pid, 
    a.usename, 
    a.query, 
    l.locktype, 
    l.mode, 
    a.wait_event_type, 
    a.wait_event
FROM 
    sys_stat_activity a
JOIN 
    sys_locks l ON a.pid = l.pid
WHERE 
    a.state != 'idle' 
    AND a.wait_event_type = 'Lock';
```

结果出来了。

原来，是一个后台批处理任务，持有了一张大表的锁，而前台的用户查询正在等待这个锁。

在 MySQL 中，我可能会用 `SHOW PROCESSLIST` 快速定位。在 KingbaseES 中，我通过这条 SQL，清晰地看到了**阻塞者**和**被阻塞者**的关系。

那一刻，我松了一口气。

**可观测性，不是监控指标越多越好，而是当你遇到问题时，你能否在 5 分钟内定位到根因。**

* * *

## 可观测性异常处置单

基于这次经历，我整理了一份**《需求评估 · 可观测性异常处置单》**。

这份清单不是理论，而是我们团队在适配 KingbaseES 博客站时，实际使用的排查路径。

### 需求评估 · 可观测性异常处置单

| 异常场景 | 第一步：先看什么 | 关键视图/工具 | 判据与适用限制 |
| --- | --- | --- | --- |
| **查询慢** | 查看 `sys_stat_statements` 中的平均执行时间 | `sys_stat_statements` 扩展 | 需先启用 `pg_stat_statements` 扩展；数据为累计值，需结合采样间隔分析。 |
| **连接数满** | 查看 `sys_stat_activity` 中的活跃会话数与状态 | `sys_stat_activity` | 区分 `active`、`idle`、`idle in transaction`；注意连接池配置与数据库 `max_connections` 的匹配。 |
| **锁等待/死锁** | 查看 `sys_locks` 和 `sys_stat_activity` 的关联查询 | `sys_locks`, `sys_stat_activity` | 需结合 `wait_event_type` 过滤；死锁通常会自动检测并报错，锁等待需人工介入排查阻塞链。 |
| **事务阻塞** | 查看长事务与锁的关联 | `sys_stat_activity` (xmin), `sys_locks` | 长事务会持有锁，导致其他事务等待；需关注 `state_change` 时间。 |
| **IO 瓶颈** | 查看 `sys_stat_database` 中的读写量 | `sys_stat_database` | 需结合操作系统层面的 `iostat` 或 `vmstat` 综合判断；数据库层仅反映逻辑 IO。 |
| **迁移异常** | 查看 KDTS 迁移日志与校验报告 | KDTS 控制台 / 日志文件 | KDTS 提供对象与数据搬迁的完整日志；需关注 `校验失败` 和 `重试次数` 指标。 |

> **说明**：
> 
> 1.  `sys_stat_statements` 是 PostgreSQL 系数据库的通用扩展，KingbaseES 兼容并支持。
> 2.  `sys_` 前缀是 KingbaseES 对 PostgreSQL 系统视图的规范化命名，便于记忆和迁移。
> 3.  所有视图的使用，建议在非生产高峰时段进行，避免增加额外负载。

* * *

## 复盘：如果重来一次

如果让我重新做这次迁移，我会在**第一天**就搭建好可观测性体系，而不是等到上线后出了问题再补救。

**第一，不要依赖直觉，要依赖数据。**  
在 MySQL 时代，我们可能靠经验判断“这个查询有点慢”。在 KingbaseES 时代，我们必须靠 `sys_stat_statements` 的数据说话。

**第二，标准化监控脚本。**  
不要每次遇到问题都去查文档、写 SQL。要把常见的排查路径固化成脚本或 KES OPS 中的监控项。

**第三，重视 KDTS 的校验能力。**  
迁移不仅仅是数据的搬运，更是数据的验证。KDTS 提供了强大的校验功能，我们必须充分利用它，确保迁移后的数据一致性。

**第四，保持谦逊，持续学习。**  
KingbaseES 虽然兼容 MySQL 生态，但它有自己的内核逻辑。我们需要放下对 MySQL 的依赖，去理解 KingbaseES 的“脾气”。

* * *

## 结语

从 MySQL 到金仓，不是简单的“换数据库”，而是一次**运维思维的升级**。

可观测性，是我们在这条升级之路上的“指南针”。

它不能阻止故障的发生，但能让我们在故障发生时，不再惊慌失措。

它不能保证系统永远不出问题，但能让我们在问题出现时，更快地找到答案。

希望这份独白，能为你正在经历的数据库替代之路，提供一点真实的参考。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准。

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
