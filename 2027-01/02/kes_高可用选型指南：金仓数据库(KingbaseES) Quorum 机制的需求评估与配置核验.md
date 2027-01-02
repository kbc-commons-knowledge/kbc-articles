# 高可用选型指南：金仓数据库(KingbaseES) Quorum 机制的需求评估与配置核验

在金融核心交易、电力调度等关键业务中，金仓数据库(KingbaseES) 的高可用架构常要回答一个现实问题：网络抖动导致主备失联时，系统应继续服务还是停止服务？这背后是对一致性与可用性的业务权衡，而 Quorum（法定人数）机制正是选型时绕不开的一环。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/bd230182-6145-4cec-9861-4434e7624fa4.webp)

本文结合[金融核心](https://www.kingbase.com.cn/case2/details_570_22566.html)交易与[高可用架构](https://docs.kingbase.com.cn/cn/KES-V9R1C10/availability/haoverview/haoverview-02)的典型诉求，拆解 KingbaseES 中 Quorum 的判定逻辑、同步复制配合方式以及配置核验路径，帮助你在选型阶段明确需求边界，避免用“一刀切”方案把运维复杂度推高。

## 网络分区下的核心难题：集群是否仍具备服务资格

高可用（High Availability, HA）集群真正棘手的地方，往往不是切换速度，而是网络分区（Network Partition）发生后，集群状态是否仍然一致。

可以把 Quorum 想象成三人委员会的表决规则：其中一人失联时，剩下两人是否还能形成有效决议？在分布式数据库里，这就是 Quorum 机制要回答的问题。对 KingbaseES 来说，Quorum 不只是一个投票算法，更是集群在节点故障或网络隔离时维持数据强一致性的防线。

不少运维人员在搭建高可用集群时，会默认选择“同步复制”。但当同步节点超过两个、网络环境又较复杂时，简单的“全同步”容易带来性能瓶颈；而“异步复制”又可能引入数据丢失风险。Quorum 机制在两者之间提供了灵活平衡：只要集群满足“法定人数”，就可以继续提供服务，从而在可用性与一致性之间寻找更合适的落点。

## 法定人数与同步复制：两个层面的机制

Quorum 常被译为“法定人数”或“多数派机制”。在 KingbaseES 的主备集群中，它用于判断集群是否拥有足够的健康节点来维持服务。

### 法定人数如何判定

通俗地说，Quorum 就是集群达成共识所需的最低节点数。如果 KingbaseES 集群中的活跃节点数达到 Quorum 要求，集群可以继续处理读写请求；如果低于该阈值，集群将自动停止服务，以避免数据不一致，也就是防止“脑裂”。

以 KingbaseES 的 Corosync 配置为例，Quorum 计算通常遵循 `(2 * 节点数 - 1)` 的逻辑。以 3 节点集群为例，`expected_votes` 通常设为 5；若配置了 qdevice（外部投票设备），其 `votes` 固定为节点数减 1，即 2 票。主节点在线时，3 个节点贡献 3 票，加上 qdevice 的 2 票，总计 5 票，达到 `expected_votes`，集群可以维持 Quorum；主节点失联时，剩余 2 个备节点贡献 2 票，加上 qdevice 的 2 票，总计 4 票，因 4 小于 5，未达到法定票数，集群会进入安全停止状态。

### 与同步复制的区别

这两个概念很容易混淆，需要分开理解：

-   **同步复制（Synchronous Replication）**：关注的是**数据写入**过程。事务必须在主节点和至少一个备节点同时落盘后，才向应用返回成功，保证的是数据一致性。
-   **Quorum 机制**：关注的是**集群存活**状态。它决定节点失联时，集群是否还有“资格”继续提供服务。

在 KingbaseES V9 中，两者可以结合使用。例如，将 `synchronous_standby_names` 配置为 `quorum` 模式，意味着主节点等待任意数量的备节点确认收到日志后，才认为事务提交成功，具体数量通常由配置决定，如 `ANY N`。这种组合既利用了 Quorum 的灵活性，也保留了同步复制的数据安全性。

## 需求评估：哪些场景更适合启用 Quorum

并非所有场景都需要复杂的 Quorum 配置。选型的关键，是评估业务对 RPO（恢复点目标）和 RTO（恢复时间目标）的容忍度，以及网络环境的稳定性。

### 适用场景分析

1.  **多节点分布式事务场景**：当集群节点数大于 2 时，全同步复制会让写入性能随节点数增加而线性下降。此时启用 Quorum 模式，例如 `ANY 1` 或 `ANY N-1`，只需少数备节点确认即可提交，有助于提升写入吞吐量。
2.  **网络不稳定的边缘计算或广域网部署**：在基站、变电站等网络波动较大的环境，全同步容易因网络延迟导致主节点挂起。Quorum 机制允许在部分节点通信超时、但集群整体仍具备法定人数时继续提供服务，避免业务中断。
3.  **混合云或异地多活架构**：当主备节点分布在不同地域、网络延迟差异较大时，Quorum 机制可以灵活配置哪些节点拥有投票权，从而优化跨区域的数据同步效率。

### 不适用或需谨慎的场景

-   **对数据零丢失有绝对要求的金融核心库**：如果业务要求 RPO=0，且网络环境极度可靠，传统的“全同步”（ALL）模式可能更合适，尽管它会牺牲部分可用性。
-   **仅有两个节点的简单集群**：在两节点集群中，Quorum 机制的效果有限。若其中一个节点故障，剩余节点通常无法达到法定人数，除非配置了外部 qdevice，否则会导致服务中断。此时更建议引入第三节点或外部投票设备。

## 概念边界与常见误区对照

为了更清晰地界定 Quorum 机制的适用范围，下表将常见误区与正确实践进行对照。

| 评估维度 | 常见误区 | 正确实践（KingbaseES 视角） | 适用条件/证据 |
| --- | --- | --- | --- |
| 性能与一致性 | 以为启用 Quorum 就会牺牲数据一致性 | Quorum 是同步复制的一种策略，仍保证强一致性，只是要求确认的节点数少于全同步 | 需配置 `synchronous_standby_names = 'quorum'` |
| 节点数量影响 | 认为两节点集群用 Quorum 效果最好 | 两节点集群若无 qdevice，Quorum 容易在单点故障时停服；三节点及以上效果更佳 | 参考 KingbaseES [高可用](https://bbs.kingbase.com.cn/blogDetail?postsId=d1d1d134c80f57f7b3e05ebdc2a6b658)最佳实践文档 |
| 网络分区处理 | 以为 Quorum 能自动修复网络故障 | Quorum 只决定集群是否继续服务，不修复网络，需结合 Fence 机制隔离故障节点 | 需配合 Corosync 的 quorum.device 配置 |
| 资源消耗 | 认为 Quorum 会带来大量 CPU 开销 | Quorum 投票逻辑轻量，主要开销在网络往返确认，对 CPU 影响极小 | 适用于高并发写入场景 |

## 配置落地：数据库层与集群层

在 KingbaseES V9 中，启用 Quorum 机制主要涉及数据库参数配置和集群管理器（如 Kingbase Clusterware）的配合。

### 数据库层配置

在 `kingbase.conf` 或系统配置中设置同步模式，示例如下：

```sql
-- 设置同步模式为 quorum
ALTER SYSTEM SET synchronous_standby_names = 'quorum';

-- 设置需要多少个备节点确认即可提交事务（例如：至少 1 个）
ALTER SYSTEM SET synchronous_commit = 'on';
```

这里的关键是 `quorum` 关键字。在 KingbaseES 中，它通常与 `synchronous_commit` 参数结合使用。当设置为 `quorum` 时，主节点会等待任意 N 个备节点返回确认信息，而不是等待所有备节点。

### 集群层配置：Quorum 与 Voting

在 Kingbase Clusterware 中，Quorum 配置更偏底层，涉及 Corosync 的投票机制。

```ini
# corosync.conf 示例片段
quorum {
    provider: corosync_votequorum
    expected_votes: 5  # 期望投票数，通常与节点数相关，3节点时为5
}

# 若使用外部投票设备（qdisk）
quorum.device {
    mode: disk
    votes: 2  # 外部设备票数，通常为节点数-1
}
```

在 KingbaseES V9 的高可用架构中，若集群节点数为 3，通常将 `expected_votes` 设为 5，即 `2 * 3 - 1`。若配置了 qdevice，其票数通常设为“节点数减 1”，即 2。当主节点失联时，剩余 2 个备节点贡献 2 票，加上 qdevice 的 2 票，总计 4 票；若未达到 `expected_votes` 的 5 票，集群将停止服务，避免脑裂。

## 核验与监控：确认法定人数状态

配置完成后，可以通过以下步骤核验 Quorum 状态：

1.  **查看同步状态**：
    
    ```sql
    SELECT * FROM sys_stat_replication;
    ```
    
    观察 `sync_state` 列。在 Quorum 模式下，可能会看到 `quorum` 状态，表示该备节点是法定人数的候选者；或者看到 `sync`，表示其已确认。
    
2.  **检查集群 Quorum**：  
    使用 `pcs status` 或 Kingbase Clusterware 的管理工具，查看集群是否处于 `Online` 且 `Quorum` 状态为 `Yes`。如果显示 `No`，说明集群已因法定人数不足而停止服务。
    

## 结语

Quorum 机制并非银弹，而是在高可用架构中平衡“一致性”与“可用性”的手段。在 KingbaseES 中，合理配置同步复制模式与集群投票权重，可以构建既稳健又高效的数据底座。选型时请基于真实业务 SLA 和网络环境进行评估，不要盲目追求节点数量或同步级别。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。

* * *

**💡 更多资源推荐**

如需进一步了解金仓数据库（KingbaseES）及其在行业中的应用实践，可以参考以下官方资源，快速上手、高效开发与运维：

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
