# 金仓数据库(KingbaseES)监控告警调优：工具边界与场景取舍

做分布式数据库运维时，金仓数据库(KingbaseES)的监控告警参数调优，关键不是把告警开得越多越好，而是划清“该报”与“可忽略”的边界。深夜被短信轰炸、第二天却发现业务正常，或者系统已出现瓶颈而监控面板毫无波澜，这类反差往往来自监控职责不清与阈值失当。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/4986f61e-32f4-4b2f-9163-e20d19aebe15.webp)

## 先划清工具边界：从“什么都看”到“看对地方”

[监控告警](https://www.kingbase.com.cn/solution/details_659_30349.html)的本质，是把数据库内部隐性状态转化为显性的运维动作。在分布式或大规模集群里，信息过载比指标不足更常见。未经调优的监控系统容易制造“告警疲劳”：阈值过敏或粒度粗糙时，无效告警会淹没真正的问题。

金仓数据库（[KingbaseES](https://www.kingbase.com.cn/product/details_553_30290.html)）提供了从宏观到微观的多维性能视图。调优的第一步，是理解各工具的职责边界，而不是把所有开关一次性打开。

**KWR（Kingbase Workload Report）** 面向宏观趋势。后台进程定期采集动态性能视图的差值并形成快照，默认每小时一次，适合回答“过去一小时系统负载是否异常”这类问题。

**KSH（Kingbase [Session](https://docs.kingbase.com.cn/cn/KES-V9R1C10/perf/db-optimization/%E6%80%A7%E8%83%BD%E8%B0%83%E4%BC%98%E5%B7%A5%E5%85%B7/KSH%E6%8A%A5%E5%91%8A) History）** 面向微观会话。它以秒级频率采集活跃会话状态，包括正在执行的SQL、等待事件和会话状态，特点是可以还原特定时间点具体发生了什么。

**sys_stat_statements** 是SQL级别的统计插件，跟踪已执行SQL语句的统计信息，是识别TOP SQL、分析查询开销的核心工具。

| 工具/组件 | 核心职责 | 适用场景 | 调优边界 |
| --- | --- | --- | --- |
| KWR | 宏观性能趋势采集 | 整体负载监控、容量规划 | 不适合定位单条SQL慢因 |
| KSH | 微观会话状态追踪 | 瞬时故障排查、等待事件分析 | 数据量大，存储成本高 |
| `sys_stat_statements` | SQL执行统计 | TOP SQL识别、性能回归测试 | 聚合统计可能掩盖参数差异 |
| KDDM | 自动诊断与建议 | 性能瓶颈快速定位 | 基于快照分析，非实时干预 |

## 采集参数：以 sys_stat_statements 为例

理解了职责分工，再看采集参数。以 `sys_stat_statements` 为例，它是[SQL调优](https://bbs.kingbase.com.cn/knowledge/kes/%E6%80%A7%E8%83%BD%E8%AF%8A%E6%96%AD%E5%92%8C%E4%BC%98%E5%8C%96/SQL%E4%BC%98%E5%8C%96/%E5%8F%82%E6%95%B0%E8%B0%83%E4%BC%98/%E6%80%A7%E8%83%BD%E4%BC%98%E5%8C%96%EF%BC%9A%E7%9B%91%E6%8E%A7%E5%8F%82%E6%95%B0%E3%80%81%E5%8C%96%E6%9F%A5%E8%AF%A2%E5%88%86%E6%9E%90%E3%80%81SQL%E8%B0%83%E4%BC%98%E5%85%A8%E5%AE%9E%E6%88%98)中常用的插件之一。在 KingbaseES V9 系列版本中，该插件已内置。

`sys_stat_statements.max` 定义跟踪或存储的最大统计信息语句数，默认值通常为5000。业务并发高、SQL种类多时，默认值可能让统计信息被覆盖，从而丢失历史性能数据。实际调优中可根据业务规模调整到10000或更高，但要同时评估内存占用。

`sys_stat_statements.track` 控制跟踪级别：

- `top`：只跟踪顶层查询，不含子查询。大多数性能瓶颈发生在顶层SQL，因此这是推荐默认设置。
- `all`：跟踪全部语句，包括子查询。开销会显著增加，仅在深度诊断时开启。
- `none`：不跟踪任何语句。

还有几个关键参数需要了解：

- `sys_stat_statements.track_parse`：是否跟踪解析时间和次数。默认开启，有助于分析SQL解析阶段耗时。
- `sys_stat_statements.track_plan`：是否跟踪计划时间和次数。默认开启，帮助识别优化器生成执行计划的问题。
- `sys_stat_statements.track_utility`：是否跟踪DDL等实用操作。默认开启，有助于监控结构变更对性能的影响。

这些参数通过修改 `kingbase.conf` 配置，并把 `sys_stat_statements` 加入 `shared_preload_libraries`。

```sql
-- 示例配置片段
shared_preload_libraries = '...,sys_stat_statements'
sys_stat_statements.max = 10000
sys_stat_statements.track = 'top'
```

修改后需要重启数据库才能生效。重启前应评估业务窗口，避免影响线上服务。

## 从采集到诊断：组合流程与自动分析

参数调优只是起点，价值在于把数据转化为行动。金仓数据库的运维体系把采集、分析、诊断和优化串联起来。

**KDDM（Kingbase Dynamic Diagnostic and Monitor）** 是其中的自动诊断引擎，基于KWR快照和数据库时间模型（DB Time），分析等待事件、IO、网络、内存和SQL执行时间。在 KingbaseES V9R2C16 版本中，KDDM 报告支持文本格式输出，可以通过 KStudio 或 SQL 函数 `SELECT * FROM perf.kddm_report(1, 2);` 生成报告。报告起始和结束快照ID需严格配置，且起始ID必须小于结束ID。

KDDM 的作用是减少人工逐条分析SQL的工作量：它通过算法识别性能瓶颈并给出优化建议，例如建议增加某索引或调整某参数。

**KWR Diff 报告** 用于对比两个不同时间段的性能差异。调整参数或升级版本后，可用 Diff 报告量化评估优化效果；该报告支持 HTML 格式输出，便于可视化分析。

实践时可遵循下面的闭环：

1. **基线采集**：在业务平稳期采集 KWR 快照，建立性能基线。
2. **问题复现**：出现性能问题时再次采集快照。
3. **差异分析**：用 KWR Diff 对比两次快照，定位性能变化根因。
4. **自动诊断**：生成 KDDM 报告，获取自动调优建议。
5. **验证效果**：再次采集快照，确认问题是否解决。

此外，`kbbadger` 可以基于日志文件生成可视化性能报告，包括占用时间最多的查询详情和查询时间直方图，适合对系统级性能指标做深入分析。

## 按场景取舍：日常、故障、深度优化与反例

参数调优没有“银弹”，必须结合场景。

**场景一：日常性能巡检**  
建议开启 `sys_stat_statements`，将 `track` 设为 `top`、`max` 设为 10000，并配置 KWR 每小时自动快照。这样能捕捉主要性能问题，又不会带来过大的存储和计算压力。

**场景二：故障紧急排查**  
系统出现瞬时卡顿或响应变慢时，可启用 KSH。KSH 以秒级频率采集活跃会话，能还原故障发生时的具体会话内容。但 KSH 数据量大，建议只在故障排查期间开启，排查结束后关闭，以免影响数据库性能。

**场景三：SQL深度优化**  
需要深度优化某条复杂SQL时，可临时把 `sys_stat_statements.track` 设为 `all`，并开启 `track_parse` 和 `track_plan`，以分析SQL解析、计划和执行全链路耗时。优化完成后恢复为 `top` 模式。

**反例：盲目开启所有监控**  
有人为了“保险”打开全部监控指标，包括 KSH 高频采集和 `sys_stat_statements` 的 `all` 模式。结果数据库CPU和内存占用急剧上升，反而引发性能问题。监控本身也有开销，必须权衡收益与成本。

## 结语

监控告警参数调优，本质上是在“可见性”与“性能开销”之间找平衡。合理配置 `sys_stat_statements`、KWR、KSH 和 KDDM，才能构建既敏感又智能的监控体系。最好的监控不是报警最多，而是报警最准。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件及版本能力以对应版本的官方资料为准。

* * *

**💡 更多资源推荐**

如果您希望更深入地了解金仓数据库（KingbaseES）及其在各行业的应用实践，我们整理了以下官方资源，助您快速上手、高效开发与运维：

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
