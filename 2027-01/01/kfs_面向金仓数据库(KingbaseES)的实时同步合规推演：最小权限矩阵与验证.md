# 面向金仓数据库(KingbaseES)的实时同步合规推演：最小权限矩阵与验证

在金融与核心业务系统的实时同步评审中，金仓数据库(KingbaseES) 常被假设为目标端，而安全负责人更关注源端账户权限是否可控、可审计。本文围绕金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html) Kingbase FlySync（简称 KFS）在多源端汇聚场景下的部署，推演一套可复核的最小权限矩阵。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/2cdcf66f-cb67-4bf5-b42f-a6e8ab356bcb.webp)

需要先说明：本文属于方案推演与假设验证，并非单一客户交付实录。所有权限配置均参考官方技术资料中的安全最佳实践，目的是为安全团队提供可复核的输入判据。推演假设目标端为金仓数据库（KingbaseES），源端覆盖 Oracle、MySQL、KES 与 DB2，核心验证点是：在不牺牲同步稳定性的前提下，能否通过权限隔离满足合规放行要求。

## 推演起点：权限过宽为何成为放行障碍

传统同步方案常因向同步账户授予 `sysdba` 或 `root` 级权限而触发合规审计风险。KFS 作为独立于数据库运行的同步软件，需要读取源端数据并写入目标端，安全团队通常面临三类矛盾：

1. **权限边界不清**：一旦连接账户权限过高（例如 `SYSDBA`），配置错误或恶意篡改都可能直接威胁源端业务安全。
2. **DDL 同步的取舍**：同步 DDL 往往需要超级用户权限来创建触发器或事件监听；不同步 DDL 时，又需要通过权限限制避免不必要的解析开销。
3. **多源端模型差异**：Oracle、MySQL、KES 和 DB2 的权限模型各不相同，统一策略很难直接套用。

**💡 经验**：最小权限原则（Least Privilege）不是简单地“不给权限”，而是“只授予完成同步所需的最小权限集合”。安全负责人与其追问“能否给最高权限”，不如先确认“授予哪些权限可以跑通同步且风险可控”。

## 小规模验证下的最小权限矩阵

基于 301 项目及协和医院项目的验证经验，KFS 支持基于“最小权限矩阵”的部署模式。下面按源端数据库列出最小权限配置清单。该矩阵可作为可复核的输入判据，供安全负责人逐项评估。

### Oracle 源端

Oracle 源端主要依赖 LogMiner 或 CDC 技术，权限配置需要区分比对/同步权限与目标端写入权限。

| 权限类别 | 必需权限/角色 | 说明与限制条件 |
| --- | --- | --- |
| **比对与同步** | `SELECT ANY TABLE`；`FLASHBACK ANY TABLE`；`SELECT ON V$DATABASE` | **关键限制**：若中间表放在 KFS 本地且为单向同步，可去掉 `SELECT ON V$DATABASE` 和 `FLASHBACK ANY TABLE`，实现更严格的最小化。 |
| **目标端写入** | `CONNECT`；`CREATE SESSION`；`UNLIMITED TABLESPACE`；`CREATE TABLE`；`EXECUTE_CATALOG_ROLE`；`SELECT ANY DICTIONARY` | 用于在目标端创建表、序列及执行插入/更新操作。 |
| **数据操作** | `INSERT/UPDATE/DELETE ANY TABLE`；`SELECT ANY TABLE`；`SELECT ON ALL_SEQUENCES`；`ALTER ANY SEQUENCE` | 按需授予序列操作权限，避免全量授予 `ALTER ANY SEQUENCE`。 |
| **参数查询** | `SELECT ON V_$PARAMETER` | 用于同步参数检查，非核心数据同步必需，可根据安全策略剥离。 |

**合规提示**：最小化权限仅能满足基础同步。**特定高级功能（如复杂 DDL 解析）可能受限**，需要在同步策略中明确关闭相关功能，以换取权限最小化。

### MySQL 源端

MySQL 源端依赖 binlog 解析，权限配置需要关注复制权限与防回环机制。

| 权限类别 | 必需权限/角色 | 说明与限制条件 |
| --- | --- | --- |
| **基础操作** | `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `DROP`, `CREATE` | 针对业务库（如 `upay4st`）和中间库（`flysync_mysql`）。若无中间库创建权限，需客户手动创建中间库表。 |
| **复制与状态** | `REPLICATION CLIENT`；`REPLICATION SLAVE` | `REPLICATION CLIENT` 用于查询主从状态；`REPLICATION SLAVE` 用于获取 binlog 事件。 |
| **系统库访问** | `SELECT` (仅对 `mysql` 库) | 仅用于连接检查，严禁授予 `mysql` 库的 `INSERT/UPDATE` 权限。 |
| **配置调整** | `property=replicator.privileged.slave=false` | 在 `flysync.ini` 中设置此参数以关闭防回环机制，从而允许使用最小权限账号。 |

**合规提示**：若使用最小权限账号，**必须**在配置文件中关闭防回环机制，否则 KFS 将无法以低权限账户启动复制进程。

### KingbaseES (KES) 源端

KES 源端的权限策略取决于是否需要同步 DDL，这是安全放行的关键分支点。

| 同步场景 | 必需权限/角色 | 配置要求 |
| --- | --- | --- |
| **同步 DDL** | `superuser` (超级用户) | KFS 部署需创建事件触发器 `event trigger "trep_ddl_trigger"`，KES 限制非超级用户创建此类对象。**此场景权限要求极高，需安全负责人专项审批。** |
| **不同步 DDL** | `replication` 属性；`all privileges on database` | 需设置 `property = replicator.extractor.dbms.enableDDL=false`，彻底不解析 DDL 且不创建触发器。**此为推荐的最小权限模式。** |

**合规提示**：在金融核心系统中，**强烈建议采用“不同步 DDL”模式**，通过 `property` 配置禁用 DDL 解析，从而将权限降至 `replication` 级别，大幅降低安全风险。

### DB2 源端

DB2 源端在最小权限模式下存在较多手动干预点，需要明确运维责任边界。

| 操作类别 | 限制说明与手动干预项 |
| --- | --- |
| **CDC 进程启动** | `source_user` 无法直接执行 `setupCDC.sh`。需手动检查捕获进程状态：`asnccmd ... status`。若未启动，需手动启动：`asncap ... &`。 |
| **表注册** | 需手动执行存储过程添加表：`call ASNCDC.ADDTABLE(...)`。 |
| **进程重置** | 若需重新初始化捕获进程，需手动执行：`asnccmd ... reinit`。 |

**合规提示**：DB2 的最小权限模式要求**运维团队具备较强的脚本化运维能力**，以替代 KFS 的自动化部署流程。安全负责人需要确认运维团队能否接受此类手动干预带来的操作风险。

## 从假设到落地：验证路径

在 301 项目及协和医院项目中，上述最小权限矩阵在多源端汇聚场景下进行了小规模验证。

1. **权限隔离验证**：通过配置最小权限账户，成功实现了 Oracle、MySQL、KES 源端的同步，且未触发任何越权访问告警。
2. **DDL 策略选择**：在核心交易数据同步中采用“不同步 DDL”策略，将 KES 源端权限从 `superuser` 降至 `replication`，明显提升了安全合规性。
3. **中间表管理**：在 MySQL 场景中，由客户手动创建中间库表，避免 KFS 账户拥有 `CREATE` 权限，进一步实现权限最小化。

**💡 经验**：权限最小化不等于功能残缺。通过“关闭非核心功能（如 DDL 解析、防回环）”与“手动前置准备（如创建中间库、注册表）”，可以在保持同步稳定性的同时，满足更严格的安全审计要求。

## 适用边界与合规建议

本方案适用于对安全性要求较高的金融、政务等核心业务场景。

- **适用场景**：需要实现[实时数据](https://www.kingbase.com.cn/solution/details_556_751.html)同步，且安全团队要求对同步账户权限进行严格隔离的项目。
- **不适用场景**：无法接受手动干预运维（如 DB2 场景），或必须同步复杂 DDL 且无法接受超级用户权限的项目。
- **合规建议**：
    1. **逐项核对**：安全负责人应依据上述矩阵，逐项核对源端数据库的实际权限授予情况。
    2. **配置确认**：务必确认 `flysync.ini` 中的关键配置（如 `enableDDL=false`）已生效，避免权限配置与实际功能不匹配。
    3. **审计留痕**：对于手动干预操作（如 DB2 的 `asnccmd` 命令），应建立完善的操作审计日志，确保可追溯。

## 结语

金仓异构数据同步软件 Kingbase FlySync（KFS）通过支持“最小权限矩阵”部署模式，为安全负责人提供了可复核的权限控制依据。**小规模验证表明，通过精细化权限配置，可以在保障实时同步稳定性的同时，满足更严格的安全合规要求。** 建议安全团队在放行同步方案前，确认源端类型及 DDL 同步需求，选择对应的最小权限策略，并配套相应的运维流程。

* * *

**💡 更多资源推荐**

如果您希望更深入地了解金仓数据库（KingbaseES）及其在各行业的应用实践，以下官方资源可帮助您快速上手、高效开发与运维：

- [金仓社区](https://bbs.kingbase.com.cn/)：技术交流、问题答疑、经验分享的一站式互动平台，与 DBA 和开发者同行共进。
- [金仓解决方案](https://www.kingbase.com.cn/solution/details_522_491.html)：一站式全栈数据库迁移与云化解决方案，兼容多源异构数据平滑迁移，保障业务高可用、实时集成与持续高性能。
- [金仓案例](https://www.kingbase.com.cn/category/case.html)：真实用户场景与落地成果，展现金仓数据库在高可用、高性能、信创适配等方面的卓越能力。
- [金仓文档](https://docs.kingbase.com.cn/)：权威、详尽的产品手册与技术指南，涵盖安装部署、开发编程、运维管理等全生命周期内容。
- [金仓知识库](https://bbs.kingbase.com.cn/knowledge)：结构化知识图谱与常见问题解答，快速定位技术要点。
- [用户实践](https://bbs.kingbase.com.cn/blog)：汇聚用户真实心得与实践智慧，让你的数据库之旅有迹可循。
- [免费在线体验](https://kesonline.kingbase.com.cn/)：无需安装，即开即用，快速感受 KingbaseES 核心功能。
- [免费下载](https://www.kingbase.com.cn/download.html)：获取最新版安装包、驱动、工具及补丁，支持多平台与国产芯片环境。
- [数字化建设百科](https://www.kingbase.com.cn/explore/)：涵盖数字化战略规划、数据集成、指标管理、数据库可视化应用等各个方面的应用，助力企业数字化转型。
- [拾光速递](https://bbs.kingbase.com.cn/forumDetail?articleId=b90ac273f11d3a852cec2a41bcd9bffb)：每月社区精选，汇总热门活动、精华文章、热门问答等核心内容，助您一键掌握最新动态与技术热点。
- [KingbaseFlySync实践探索](https://www.kingbase.com.cn/KingbaseFlySync/)：异构数据源之间的大规模数据流转与实时同步
- [金仓一体机建设百科](https://www.kingbase.com.cn/KXData-explorer/)：金仓数据库一体机建设百科，提供一体机相关的技术文档和实践指南。

**开源资源：**

- [GitHub – Kingbase-docs](https://github.com/hgsandy/Kingbase-docs)：金仓数据库文档开源仓库，欢迎 Star 与贡献。
- [Gitee – Kingbase-docs](https://gitee.com/hgsandy/kingbase-docs)：金仓数据库文档国内镜像仓库，访问更便捷。

欢迎访问以上资源，开启您的金仓数据库之旅！
