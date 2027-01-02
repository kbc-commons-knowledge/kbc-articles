# 云原生落地金仓数据库(KingbaseES)：K8s 部署的概念边界与配置核验

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/279abcea-53cc-49cb-833e-93327151a20f.webp)

在 Kubernetes 环境中落地金仓数据库(KingbaseES)（[KingbaseES 相关资料](https://bbs.kingbase.com.cn/knowledge/kes/%E6%95%B0%E6%8D%AE%E8%BF%81%E7%A7%BB/%E6%95%B0%E6%8D%AE%E5%90%8C%E6%AD%A5%E4%BA%A7%E5%93%81KFS/%E9%87%91%E4%BB%93KFS%E9%83%A8%E7%BD%B2%E5%AE%9E%E6%88%98%EF%BC%9A%E4%BB%8E%E7%8E%AF%E5%A2%83%E5%87%86%E5%A4%87%E5%88%B0%E8%BF%81%E7%A7%BB%E4%B8%8A%E7%BA%BF%E7%9A%84%E5%85%B3%E9%94%AE%E6%AD%A5%E9%AA%A4%E4%B8%8E%E9%97%AE%E9%A2%98%E8%A7%A3%E7%AD%94)）时，首先应当回答的并不是“怎么装”，而是哪些边界必须由平台承担、哪些约束必须由数据库自身保证。数据库属于有状态应用，容器频繁重启、存储卷挂载混乱、主备流复制中断等问题，往往都源于把无状态应用的思路直接套用过来。本文围绕金仓 KES 的 K8s 部署，梳理概念边界、架构原理、配置核验与落地实践，帮助运维与架构人员判断适用场景，减少实施过程中的误区。

## 一、先厘清边界：哪些场景适用，哪些做法需规避

在容器化部署中，最大的误区是将“无状态应用”的逻辑直接套用于数据库。数据库是典型的有状态应用（Stateful Application），这意味着数据持久性、实例身份与网络稳定性都至关重要。

**概念边界：金仓 KES 在 K8s 中的核心定位**

金仓 KES 在 Kubernetes 中并非简单地把进程跑起来，而是通过 StatefulSet 控制器进行生命周期管理。其核心边界在于：K8s 负责计算资源的调度与容错，而 KingbaseES 负责数据的一致性、事务完整性和存储挂载。

**易混淆场景对照**

为了更清晰地界定部署范围，可以把常规路径与需要规避的反例作对照：

| 部署维度 | 常规路径（适用） | 反例（不适用/需特殊处理） |
| --- | --- | --- |
| **存储持久化** | 使用 PVC（持久卷声明）绑定云存储或本地磁盘，确保 Pod 重启后数据不丢失。 | 使用 EmptyDir 或 HostPath 存储业务数据，导致 Pod 迁移时数据丢失。 |
| **网络通信** | 通过 Headless Service 提供稳定的 DNS 名称（如 `node-0.kes-svc`），用于主备同步。 | 使用普通 Service 负载均衡，导致主备节点 IP 变化，流复制连接中断。 |
| **配置管理** | 使用 ConfigMap 注入 `kingbase.conf` 和 `sys_auth.conf`，实现配置与镜像分离。 | 将敏感配置硬编码在 Dockerfile 中，导致每次修改需重新构建镜像。 |
| **[高可用](https://bbs.kingbase.com.cn/forumDetail?articleId=Prefixtrans_3845)架构** | 部署 KingbaseES 主备集群，结合 K8s Liveness/Readiness 探针实现故障检测。 | 单节点部署且无外部监控，Pod 假死（Deadlock）时无法自动切换。 |

**适用范围识别**

启动 K8s 部署前，需要先明确需求：

1. **弹性伸缩需求**：业务流量波动大，需要快速扩容只读副本（KES RWC 或 KES Sharding 场景）。
2. **环境标准化**：开发、测试、生产环境需要一致的数据库交付标准。
3. **自动化运维**：希望通过 GitOps 流程管理数据库配置变更。

若只是单一静态业务且没有自动化需求，传统虚拟机部署可能更简单直接；但若追求资源利用率与管理效率，KES K8s 部署则是更合适的选择。

## 二、核心架构原理：StatefulSet 与存储引擎

理解 KES 在 K8s 中的运行原理，关键在于掌握 **StatefulSet** 的工作机制。与 Deployment 不同，StatefulSet 会为每个 Pod 分配固定且唯一的标识符。

**为什么必须是 StatefulSet？**

在 K8s 中，Pod 是 ephemeral（易失）的。如果 KES 使用 Deployment，当 Pod 重启时，其 IP 和名称都会改变。对于数据库而言，主库 IP 变化会导致备库流复制连接失败，客户端连接也会中断。

StatefulSet 通过 **Headless Service**（无头服务）为每个 Pod 提供稳定的 DNS 记录。例如，第一个 Pod 永远对应 `kes-0`，第二个对应 `kes-1`。这种稳定性是金仓 KES 主备流复制（基于 WAL 日志）能够正常工作的网络基础。

**存储引擎的适配**

金仓 KES 的存储引擎深度集成于 K8s 的 **PersistentVolumeClaim (PVC)** 机制中。

- **数据目录挂载**：KingbaseES 的数据目录（PGDATA）必须挂载到持久卷。这确保了即使容器被删除，数据文件依然保留在云存储或本地磁盘上。
- **日志分离**：建议将 WAL 日志目录单独挂载。在 K8s 环境中，WAL 写入频率极高，独立挂载可以避免日志 I/O 与数据 I/O 争抢带宽，提升吞吐量。

**技术原理落地：金仓 KES 的流复制机制**

金仓 KES 采用基于 WAL（Write-Ahead Logging）的物理日志流复制技术。主库事务提交后生成 WAL 日志，通过网络实时传输至备库。在 K8s 环境中，这种复制是物理层面的日志信息传输，不检查数据库版本号，主备节点版本可以存在差异。

复制槽机制（Replication Slot）在 K8s 中同样关键。通过 `pg_create_physical_replication_slot` 创建物理复制槽，确保备库所需的 WAL 日志不被提前清理。在 K8s 故障切换场景中，若备库因网络抖动暂时离线，复制槽能保留其缺失的 WAL 日志，待网络恢复后自动追赶，实现无损升级或故障恢复。

## 三、关键配置核验与实施步骤

部署成功不等于运行稳定。配置核验是 K8s 部署中容易被忽视的环节。以下从输入、步骤、输出三个维度梳理核验责任。

**输入：配置清单**

1. **镜像版本**：明确 KingbaseES V9 的具体补丁版本。
2. **资源限制**：CPU 和 Memory 的 Requests 与 Limits，避免 OOM（内存溢出）被 K8s 强制杀死。
3. **存储策略**：PVC 的 StorageClass，是否启用动态供给，以及文件系统类型（ext4/xfs）。
4. **网络策略**：Namespace 间的网络隔离规则，确保主备节点间端口（默认 54321 或自定义）互通。

**实施步骤与核验点**

1.  **初始化数据库实例**：  
    首次启动 StatefulSet 时，需执行 `initdb` 或导入初始数据。
    
    -   *核验点*：检查 `kingbase.log` 中是否有“database system is ready to accept connections”字样。
    -   *命令示例*：
        
        ```bash
        kubectl exec -it kes-0 -- bash -c "source /home/kingbase/.bash_profile && initdb -D /data/kes/data"
        ```
        
2.  **配置主备同步**：  
    修改 `kingbase.conf` 中的 `wal_level` 为 `replica`，并配置 `sys_auth.conf` 认证规则。
    
    -   *核验点*：在主库执行 `SELECT * FROM pg_stat_replication;`，应看到备库连接状态为 `streaming`。
    -   *注意*：K8s 中的 Pod 重启不会自动同步配置，需通过 ConfigMap 更新或手动执行 `sys_ctl reload`。
3.  **健康检查探针（Probes）配置**：  
    配置 Liveness（存活）和 Readiness（就绪）探针。
    
    -   *Liveness*：执行 `sys_ctl status`，若失败则重启容器。
    -   *Readiness*：执行 `psql -c "SELECT 1;"`，若连接成功则标记 Pod Ready，允许流量进入。
    -   *核验责任*：DBA 需确认 SQL 查询逻辑正确，避免因慢查询导致 Readiness 探针频繁失败，引发流量抖动。

**输出：部署状态报告**

- **Pod 状态**：`kubectl get pods` 应显示所有 Pod 为 `Running` 且 `READY` 为 `1/1`。
- **存储挂载**：`kubectl describe pod <pod-name>` 中，Volume 应显示为 `Bound` 状态。
- **服务连通性**：通过 ClusterIP 或 NodePort 测试客户端连接。

## 四、实践应用：监控、高可用与安全合规

在实际项目中，金仓 KES 的 K8s 部署并非一蹴而就，而是需要结合运维体系进行持续优化。

**智能运维体系的集成**

金仓 KES 提供了完善的智能运维体系，在 K8s 环境中，这些能力通过 Sidecar 模式或外部监控平台集成。

- **性能监控**：通过 `sys_stat_statements` 扩展模块，实时捕获慢 SQL。在 K8s 中，建议将监控数据导出至 Prometheus，利用 K8s 的 Service 发现机制自动发现新的数据库实例。
- **自动备份恢复**：结合 K8s 的 CronJob 机制，定时执行 `sys_backup` 或 `pg_dump`。备份文件可上传至对象存储（如 MinIO），实现数据异地容灾。

**高可用与故障切换**

在 K8s 中实现数据库高可用，通常采用“应用层主备 + K8s 探针”的双重保障。

- **应用层**：金仓 KES [主备集群](https://bbs.kingbase.com.cn/knowledge/kes/%E8%BF%90%E7%BB%B4%E4%B8%8E%E6%95%85%E9%9A%9C%E8%AF%8A%E6%96%AD/%E6%95%85%E9%9A%9C%E6%8E%92%E6%9F%A5%E4%B8%8E%E5%A4%84%E7%90%86/%E9%87%91%E4%BB%93V8R6%E4%B8%BB%E5%A4%87%E9%9B%86%E7%BE%A4%E5%86%99%E5%85%A5%E9%98%BB%E5%A1%9E%E6%95%85%E9%9A%9C%E6%8E%92%E6%9F%A5%E5%A4%84%E7%90%86)自身具备自动故障切换能力（如通过 `sys_ha` 或外部脚本）。
- **K8s 层**：当主库 Pod 发生 OOM 或进程崩溃时，K8s 会自动重启该 Pod。由于数据存储在 PVC 上，重启后 KingbaseES 会自动加载数据并恢复服务。
- **协同机制**：建议部署 Patroni 或类似工具管理 PostgreSQL 兼容生态的高可用，或者使用金仓自带的 `sys_ha` 工具配合 K8s 的 InitContainer 实现更精细的切换控制。

**安全合规配置**

金仓 KES 在 K8s 部署中需严格遵循安全合规要求。

- **国密算法支持**：KingbaseES V9 支持 SM2、SM3、SM4 国密算法，可在 `sys_auth.conf` 中配置 `password_encryption = scram-sha-256` 并结合国密插件，满足等保三级要求。
- **细粒度访问控制**：通过 K8s 的 NetworkPolicy 限制数据库端口的访问来源 IP，仅允许应用服务器所在 Namespace 访问数据库端口，实现网络层面的隔离。

## 结语

金仓 KES 在 Kubernetes 中的部署，本质上是将对状态敏感的传统数据库，通过 StatefulSet、PVC 和探针机制，转化为云原生环境下的可管理、可观测、高可用的核心组件。理解其概念边界，做好配置核验，是实现平滑上云的关键。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

* * *

**💡 更多资源推荐**

如果您希望更深入地了解金仓数据库(KingbaseES)及其在各行业的应用实践，我们为您整理了以下官方资源，助您快速上手、高效开发与运维：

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
