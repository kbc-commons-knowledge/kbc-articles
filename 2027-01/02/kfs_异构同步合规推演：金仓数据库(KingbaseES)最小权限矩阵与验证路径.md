# 异构同步合规推演：金仓数据库(KingbaseES)最小权限矩阵与验证路径

在金融、医疗等强监管行业，金仓数据库(KingbaseES)生态中的异构数据库同步既要打通链路，也要在审计中证明权限可控、配置可复核。以下内容按假设场景推演，实际效果仍需在目标环境中验证。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/69142240-8635-4607-af28-65558a096924.png)

安全负责人在评估同步方案时，通常会追问三件事：**同步链路是否遵循最小权限原则？权限配置能否复核？是否存在越权操作风险？** 在金融、医疗等对数据安全要求严格的行业，异构数据库同步不只是技术连通，更是合规审计的核心环节。

电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）支持在异构数据库同步场景下采用“最小权限”部署模式。但不同源端数据库（如 MySQL、Oracle、DB2、[KingbaseES](https://www.kingbase.com.cn/news/details_584_212597.html)）以及不同同步功能（如 DDL 变更、不停机比对）对权限的要求差异明显。本文结合项目经验，整理最小权限矩阵与合规验证流程，为安全决策提供可复核依据。

## 权限矩阵：按源端与功能精细化收敛

KFS 的最小权限部署不是“一刀切”，而是要根据源端类型和功能需求做精细化配置。下面的清单列出经实测验证的源端最小权限要求，可作为安全审计的关键依据。

### MySQL 源端

MySQL 源端在最小权限模式下，需要向业务库及中间表库授予特定 DML 权限，并关闭防回环机制以适配低权限账号。

| 权限对象 | 所需权限 | 说明与配置要求 |
| --- | --- | --- |
| 业务库 (`upay4st.*`) | `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `DROP`, `CREATE` | 用于源端数据读取及目标端写入（若中间表在源端）。 |
| KFS 中间表库 (`flysync_mysql.*`) | `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `DROP`, `CREATE` | 存储同步过程中的临时数据与状态信息。 |
| 全局 (`*.*`) | `RELOAD`, `REPLICATION CLIENT`, `REPLICATION SLAVE` | 用于获取 Binlog 位置及复制状态监控。 |
| 系统库 (`mysql.*`) | `SELECT` | 读取系统元数据，确保同步链路正常。 |
| 全局配置 | `property=replicator.privileged.slave=false` | **关键配置**：在 `flysync.ini` 中关闭防回环机制，否则低权限账号无法启动。 |

> **注意**：如果仅做源端同步且使用最小权限账号，理论上只需要 `SELECT`；但部分内部参数可能报错，实践中建议保留必要的 DML 权限，或使用 `ALL` 进行受限授权。

### Oracle 源端

Oracle 源端权限控制更严格，尤其是“不停机比对”功能需要额外的 flashback 权限。

| 权限对象 | 所需权限 | 说明与配置要求 |
| --- | --- | --- |
| 全局/系统视图 | `SELECT ANY TABLE`, `FLASHBACK ANY TABLE` | **关键权限**：用于实现不停机数据比对与一致性校验。 |
| 数据库视图 | `SELECT ON V$DATABASE` | 仅用于单向同步场景，若中间表放本地可去除。 |
| 目标端账号 | `CONNECT`, `CREATE SESSION`, `UNLIMITED TABLESPACE` | 目标端写入基础权限。 |
| 目标端账号 | `CREATE TABLE`, `EXECUTE_CATALOG_ROLE` | 创建同步元数据表及执行系统包。 |
| 目标端账号 | `SELECT ANY DICTIONARY` | 读取数据字典以生成元数据映射。 |
| 目标端账号 | `INSERT/UPDATE/DELETE ANY TABLE` | 执行数据变更操作。 |

### DB2 源端

DB2 的最小权限部署较复杂，需要通过 CDC 配置文件做精细控制，自动化程度相对较低。

| 配置项/权限 | 设置值/内容 | 说明 |
| --- | --- | --- |
| CDC 配置文件 | `auto_setup=false` | 在 `setupCDC.conf` 中设置，启用最小权限模式，禁止自动创建高权限对象。 |
| 进程管理 | 手动启动/停止 `asncap` | 最小权限用户需手动管理捕获进程，无法全自动拉起。 |
| DDL 变更流程 | 停止 KFS -> 移除捕获 -> 执行 DDL -> 重新添加 -> 重启 | **严格流程**：任何 DDL 操作必须经过此串行流程，防止权限冲突与数据不一致。 |
| 存储过程 | `ASNCDC.ADDTABLE` 等 | 需手动执行相关存储过程以注册同步对象。 |

### KingbaseES (KES) 源端

KES 源端涉及 DDL 同步时权限要求最高；若不需要同步 DDL，可显著降低权限要求。

| 场景 | 所需权限 | 配置与说明 |
| --- | --- | --- |
| **同步 DDL** | `superuser` | 需创建事件触发器 `trep_ddl_trigger` 以捕获 DDL 变更。 |
| **不同步 DDL** | 基础权限 | 配置 `property = replicator.extractor.dbms.enableDDL=false`，无需 superuser。 |
| **报错处理** | 手动创建触发器 | 若权限不足导致 `permission denied to create event trigger`，需 DBA 手动创建对应函数与触发器。 |

## 合规验证：把权限矩阵变成可审计闭环

权限矩阵落地离不开严格验证。KFS 实施流程中的“需求及可行性评估”和“功能和性能验证”是两个关键阶段，也是满足合规审计的必要环节。

### 权限收敛与 1:1 验证

上线前执行 1:1 功能验证。安全团队用脚本扫描 KFS 连接账号的权限，确认权限严格落在上述矩阵内。对于 DB2 和 Oracle 源端，验证重点还包括 CDC 捕获进程在最小权限下的稳定性，避免权限受限造成数据捕获中断。

### 不停机比对与一致性视图

KFS 在 Oracle 和 MySQL 源端支持“不停机比对”。其中涉及快照一致性读取的权限要求，例如 Oracle 源端的 `FLASHBACK ANY TABLE`，用于在同步过程中即使源端持续写入，也能获得一致性读取视图。安全负责人关注的数据一致性由该机制保障，不依赖停机窗口。

### 标准化实施与审计留痕

项目案例（如协和医院、301医院）显示，KFS 支持“最小化权限”“无中间库”“标准化实施”等合规要求。实施过程中，权限变更、配置修改和同步任务启动都会记录在案。尤其是 DB2 源端的 DDL 变更流程，每一步操作都有日志可查，满足金融级审计对可追溯性的要求。

## 经验与边界：精准匹配而非一味削减

### 实践经验

项目中常见一个误区：把最小权限理解成只给 `SELECT`。实际上，**KFS 的同步机制依赖特定的元数据读写与系统视图访问权限**。盲目削减权限会导致同步进程启动失败或数据捕获中断，反而增加运维成本。更稳妥的做法是：

1. **区分同步功能**：明确是否需要同步 DDL。若不需要，在 KES 源端关闭 DDL 捕获，可大幅降低权限要求。
2. **区分源端类型**：不同数据库的最小权限差异很大，应依据官方文档制定针对性的权限脚本，而不是套用通用模板。
3. **配置先行**：MySQL 场景务必在同步任务启动前配置 `flysync.ini` 中的 `replicator.privileged.slave=false`，否则低权限账号无法通过防回环检查。

### 适用边界

本方案适用于对数据安全要求严格、需遵循最小权限原则的异构数据同步场景，尤其是金融、医疗等行业在满足合规审计前提下实现实时数据集成。

- **适用源端**：MySQL、Oracle、DB2、KingbaseES 等主流关系型数据库。
- **适用场景**：实时增量同步、数据校验、不停机比对。
- **限制条件**：
    - DB2 源端的最小权限模式需手动管理 CDC 进程，自动化程度低于全权限模式。
    - KES 源端若需同步 DDL，必须使用高权限账号或手动预置触发器，无法完全自动化的最小权限部署。
    - 权限配置需结合具体版本确认，部分内部配置项可能随版本迭代调整，建议在实际部署前查阅对应版本的官方技术文档。

通过上述最小权限矩阵与合规验证流程，KFS 帮助客户在保障数据安全的同时实现异构数据高效同步。对安全负责人而言，这不仅是一个技术工具，更是一套可审计、可复核的合规解决方案。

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
