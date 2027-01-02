# 存量改造中的权限收敛：金仓数据库(KingbaseES) 实时同步最小权限矩阵推演

在存量系统迁移与实时同步项目中，金仓数据库(KingbaseES) 的落地往往不仅涉及链路连通性，还要回应安全团队对最小权限与审计合规的追问。以下内容基于假设场景进行方案推演，实际效果需在目标环境中验证。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/39391654-8e82-41b8-8104-2cecb28d0408.png)

面向安全负责人，在推动存量系统向金仓数据库（[KingbaseES](https://www.kingbase.com.cn/news/details_584_21596.html)）迁移时，真正棘手的并非技术实现本身，而是**如何在保障业务连续性的前提下，把最小权限原则（Least Privilege）和合规审计要求同时落到实处**。传统迁移常常依赖 DBA 全管权限，但在金融、政务等强监管行业，这种做法很容易触碰合规红线。

本文围绕一个典型的存量改造场景展开：某大型金融机构使用**电科金仓异构数据同步软件 [Kingbase](https://www.kingbase.com.cn/news/details_584_22155.html) FlySync（简称 KFS）**进行实时数据同步与增量校验，需要在 MySQL、Oracle、KingbaseES、PostgreSQL 等多源异构环境中构建“最小权限矩阵”，实现权限隔离与安全合规。

## 背景与合规痛点

该机构的核心交易系统运行在 MySQL 与 Oracle 混合架构上，数据量大、变更频繁。规划向 KingbaseES 迁移时，安全团队提出明确要求：**同步过程不得让 KFS 连接账号获得超出业务同步所需的最高权限**，同时必须支持不停机比对与增量校验，避免业务中断风险。

在传统方案里，为了获取 Binlog 或 Redo Log 信息，同步工具往往要求账号具备 `SUPER`、`RELOAD` 甚至 `ALL PRIVILEGES`。这种“宽权限”部署既会放大内部威胁或外部攻击的利用面，也与零信任架构的基本理念相悖。因此，需要一套标准化的权限配置方案：既满足 KFS 对元数据读取、日志解析和 DDL 同步的技术需求，又把权限收敛到“最小可用”范围。

## 最小权限矩阵：按源端差异配置

KFS 是独立于数据库运行的数据同步软件，其权限需求高度依赖源端数据库类型和同步策略，例如是否同步 DDL 结构。结合官方技术资料与实测案例，可以梳理出面向主流数据库的最小权限矩阵。需要注意，这不是固定模板，而要根据中间表位置、DDL 同步需求等具体场景裁剪。

### 1. MySQL 源端权限配置

MySQL 源端主要涉及 Binlog 解析和元数据读取。最小权限配置需要覆盖数据读取、复制状态获取以及必要的结构操作。

| 权限类别 | 具体权限项 | 说明与适用场景 |
| --- | --- | --- |
| **数据操作** | `CREATE`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `DROP` | 用于源端数据抽取及中间表操作。若仅做源端且无中间表创建权限，建议授予 `ALL` 或手动建表。 |
| **复制状态** | `RELOAD`, `REPLICATION CLIENT`, `REPLICATION SLAVE` | 用于获取 Binlog 位置、复制状态及刷新权限，是实时同步的基础。 |
| **系统库访问** | `SELECT` (on `mysql` 库) | 需连接默认 `mysql` 库以读取用户权限及系统变量信息。 |
| **生效方式** | `FLUSH PRIVILEGES` | 权限变更后需执行此命令生效。 |

**关键实践**：在 MySQL 8.0+ 环境中，建议避免授予 `SUPER` 权限；精确配置 `REPLICATION SLAVE` 与 `REPLICATION CLIENT`，即可满足 Binlog 拉取需求。

### 2. Oracle 源端权限配置

Oracle 源端的权限重点在于闪回查询（Flashback）以支持不停机比对，以及基本的表数据访问。

| 权限类别 | 具体权限项 | 说明与适用场景 |
| --- | --- | --- |
| **表数据访问** | `SELECT ANY TABLE` | 用于全量及增量数据抽取。 |
| **闪回查询** | `FLASHBACK ANY TABLE` | **关键权限**。用于实现不停机比对，确保源端业务写入时仍能获取一致性快照数据。 |
| **数据库状态** | `SELECT ON V$DATABASE` | 用于获取数据库全局标识。若中间表放置于本地（KFS 所在服务器），此项可省略。 |

**关键实践**：如果架构设计把中间表放在 KFS 本地而不是 Oracle 源端，可以移除 `SELECT ON V$DATABASE` 权限，进一步缩小攻击面。

### 3. KingbaseES V8 源端权限配置

KingbaseES 作为源端时，权限配置要按是否同步 DDL（数据定义语言）区分，这是存量改造中常见的复杂场景。

| 同步场景 | 所需权限/角色 | 关键参数/说明 |
| --- | --- | --- |
| **基本同步** | `REPLICATION`；`ALL PRIVILEGES ON DATABASE` | 基础数据同步所需权限。 |
| **同步 DDL** | `SUPERUSER` | 需创建事件触发器 `trep_ddl_trigger`，需要超级用户权限。 |
| **不同步 DDL** | `CREATE USER`；`ALTER USER REPLICATION`；`GRANT ALL PRIVILEGES ON DATABASE` | **推荐方案**。通过设置参数 `property = replicator.extractor.dbms.enableDDL=false` 禁用 DDL 同步，避免使用高权限账号。 |

**关键实践**：在存量改造中，如果 DDL 变更频率低，或可以通过手动脚本处理，强烈建议采用“不同步 DDL”模式，并配合上述低权限账号，从而显著降低安全风险。

### 4. PostgreSQL 源端权限配置

PostgreSQL 源端的权限模型相对简洁，主要依赖复制槽和数据库级权限。

| 权限类别 | 具体权限项 | 说明与适用场景 |
| --- | --- | --- |
| **复制权限** | `REPLICATION` | 用于逻辑解码或流复制，是获取变更日志的关键。 |
| **数据库访问** | `ALL PRIVILEGES ON DATABASE` | 允许访问指定数据库。 |

**关键实践**：PostgreSQL 10+ 支持逻辑复制，需要确保账号具备 `REPLICATION` 角色。若还要同步 DDL，需额外评估 `pg_dump` 相关权限或手动同步策略；当前最小权限矩阵主要覆盖数据同步场景。

### 5. 特殊场景：ASM 与目标端权限

对于 Oracle ASM（Automatic Storage Management）环境，KFS 连接源端时需要具备 `sysasm` 权限，以读取 ASM 元数据。

**目标端（KingbaseES）最小权限**：

目标端权限主要用于数据写入与校验。典型配置包括 `CONNECT`、`CREATE SESSION`、`UNLIMITED TABLESPACE`、`CREATE TABLE`、`EXECUTE_CATALOG_ROLE`、`SELECT ANY DICTIONARY`，以及针对具体业务表的 `INSERT/UPDATE/DELETE` 权限。对于序列同步，需按需授予 `SELECT ON ALL_SEQUENCES` 和 `ALTER ANY SEQUENCE`。此外，`FLASHBACK ANY TABLE` 在目标端也可用于校验时的快照读取。

## 实施效果：安全与性能的平衡

按上述最小权限矩阵实施后，可以观察到三方面效果：

1. **合规性提升**：所有同步账号权限均经过安全团队逐项审核，符合“最小权限”原则。审计中未再发现因工具账号权限过大带来的安全隐患。
2. **部署更复杂，但安全性更强**：与直接授予 DBA 权限相比，配置最小权限需要 DBA 与 KFS 实施人员更紧密配合，还要根据每个库的 DDL 同步需求单独调整参数。**使用最小权限安装比 DBA 权限部署复杂但更安全**，能有效降低内部误操作和外部攻击风险。
3. **不停机迁移更可行**：借助 Oracle 源端的 `FLASHBACK ANY TABLE` 和 KingbaseES 的增量校验机制，可以实现业务无感知的平滑迁移。**支持不停机迁移与增量校验，降低业务影响**，这是存量改造中客户最核心的诉求。

## 💡 经验：权限矩阵要动态裁剪

**这条经验的价值在于**：最小权限不是“一刀切”的静态列表，而是随场景变化的动态集合。

- **DDL 同步开关**：在 KingbaseES 源端，通过 `enableDDL=false` 参数禁用 DDL 同步，可以避免使用 `SUPERUSER` 权限，这是平衡功能与安全的最优解。
- **中间表位置决策**：在 Oracle 源端，把中间表放在 KFS 本地而不是 Oracle 端，可以移除 `V$DATABASE` 访问权限，减少源端暴露面。
- **按需授权**：序列、字典查询等权限应根据实际同步对象按需授予，而不是全部开放。

## 适用边界与限制

本方案适用于以下场景：

- **适用**：MySQL、Oracle、KingbaseES、PostgreSQL 等主流关系型数据库的存量改造与实时同步。
- **适用**：对数据安全、合规审计有严格要求的金融、政务、能源等行业。
- **适用**：需要不停机比对、增量校验及 DDL 可控同步的场景。

**不适用或需额外评估的场景**：

- 需要极高并发下毫秒级权限校验的性能敏感场景，需结合版本/组件确认性能影响。
- 源端数据库版本过低（如 Oracle 10g 以下），可能不支持部分闪回或复制特性，需评估替代方案。
- 涉及非关系型数据（如 NoSQL、消息队列）的同步，当前最小权限矩阵主要针对关系型数据源。

通过构建并严格执行最小权限矩阵，既能完成数据同步的技术目标，也能在合规层面为存量系统安全改造提供可复用的参考。KFS 作为独立的数据同步工具，其价值不仅在于速度，更在于可控、可审计的安全架构。

* * *

**💡 更多资源推荐**

如果您希望更深入地了解金仓数据库（KingbaseES）及其在各行业的应用实践，以下官方资源可帮助快速上手、高效开发与运维：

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
