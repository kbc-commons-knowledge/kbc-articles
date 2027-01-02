# 金仓数据库(KingbaseES)存量改造实战：KFS可复核测试用例与一致性校验方法

金仓数据库(KingbaseES)存量改造的关键，是在最小化环境中验证KFS同步链路与数据一致性。本文面向已采购 **电科金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html)Kingbase FlySync（简称KFS）** 的DBA与运维工程师，讨论源端（多种主流关系型数据库、开源数据库）到目标端（如KingbaseES）平滑过渡时的测试与校验方法。KFS基于物理日志解析，支持实时增量同步、断点续传以及独立的一致性校验修复。下面给出最小复现环境的准备步骤、部署配置，以及一套可复核的数据一致性测试用例。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/27f31270-71a8-4c05-a80a-d7e974c81c71.png)

## 改造前准备：兼容性与最小复现环境

### 源端与目标端兼容性核对

启动同步任务前，先确认源端、目标端版本与日志模式。Oracle 源端要开启归档模式；MySQL 源端 Binlog 需为 Row 模式。目标端核对 [KingbaseES](https://docs.kingbase.com.cn/cn/KES-V9R1C10/question/performance) 版本，并预留接收同步数据的磁盘空间。KFS 可接入多种主流关系型数据库、开源数据库及云数据库，无需限定具体厂商名称；源端需开启归档日志或 Redo Log，并创建只读权限的同步专用账号。

### 网络端口与资源基线

KFS 组件间通信依赖特定端口：默认 RMI 端口为 11000，[KUFL](https://bbs.kingbase.com.cn/knowledge/kes/%E6%95%B0%E6%8D%AE%E8%BF%81%E7%A7%BB/%E6%95%B0%E6%8D%AE%E5%90%8C%E6%AD%A5%E4%BA%A7%E5%93%81KFS/%E9%87%91%E4%BB%93KFS%E9%83%A8%E7%BD%B2%E5%AE%9E%E6%88%98%EF%BC%9A%E4%BB%8E%E7%8E%AF%E5%A2%83%E5%87%86%E5%A4%87%E5%88%B0%E8%BF%81%E7%A7%BB%E4%B8%8A%E7%BA%BF%E7%9A%84%E5%85%B3%E9%94%AE%E6%AD%A5%E9%AA%A4%E4%B8%8E%E9%97%AE%E9%A2%98%E8%A7%A3%E7%AD%94) 端口为 3112；管控平台默认 HTTP 端口为 8089，服务中心为 8090，比对服务为 8091。防火墙需放行这些端口，尤其要确保源端数据库监听端口与目标端数据库监听端口互通。

资源方面，KFS 同步进程对源系统 CPU 占用率通常控制在 5% 以内，但需结合数据量调整线程数。最小化部署建议单节点，内存不低于 2G，并使用高性能 SSD 应对高 I/O 场景。

## KFS部署与存量同步链路配置

KFS 在逻辑上包含采集（Extractor）、跟踪文件（KUFL）和应用（Applier）三个模块。部署时需遵循标准命令行流程，保证配置一致。

### 提取器与投递器基础部署

1. 将 KFS 安装包解压至安装目录。
2. 在安装用户 `$HOME` 目录下创建 `flysync.ini` 文件。
3. 执行 `fspm validate` 命令，整行不带参数，校验 `flysync.ini` 语法。
4. 执行 `fspm install` 命令安装服务。
5. 将 `license.dat` 复制到 `install-directory` 目录。
6. 执行 `replicator start` 启动同步进程。
7. 使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看状态，预期结果为 `state: ONLINE`。

⚠️ **警告**：严禁使用 `start.sh` 或 `<安装包解压目录>/tools` 等非标路径启动，必须通过 `fspm` 工具管理。同时，不要导出 `KFS_HOME`、`RMI_PORT` 等环境变量；KFS 配置已写入 `flysync.ini` 的 `[defaults]` 段，由 `fspm install` 自动更新 profile-script。

### 同步范围与断点续传参数

在 `flysync.ini` 中需明确源端与目标端的连接信息。以 MySQL 源端迁移至 KingbaseES 目标端为例：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# HA集群配置示例，需根据实际IP修改
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=10.10.3.72:8081::100
repl_ha_local_cluster_node_id=10.10.3.72:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=10.10.3.71:8081::100

[mysql_master]
role=master
master=10.10.3.71
members=10.10.3.71
kufl-port=3112
replication-host=192.168.1.100
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
# 同步范围配置：仅同步 flysync 模式下的对象
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s

[kes_slave]
role=slave
master=10.10.3.71
master-kufl-port=3112
members=10.10.3.72
kufl-port=3113
replication-host=192.168.1.200
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
```

**关键配置说明**：

- `property=replicator.filter.replicate.do=flysync.*`：控制同步范围，此处仅同步 `flysync` 模式下的对象。`dbselector.db` 只用于指定解析哪个逻辑库；同步范围由 `property=replicator.filter.replicate.do` 控制。
- `repl_auto_recovery_*`：恢复参数默认值为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。手册中的其他数值仅为示例，需按实际生产环境调整。

## 存量改造可复核测试用例集

存量改造的核心是验证数据一致性。KFS 提供独立的 Compare 模块，支持图形化界面、命令行、精简模式、MD5 模式、全量及抽样校验。以下用例用于最小化复现并验证结果。

| 用例编号 | 测试场景 | 前置条件 | 操作步骤 | 判据/预期结果 | 适用限制/备注 |
| --- | --- | --- | --- | --- | --- |
| **TC-01** | **全量数据快照比对** | 全量同步任务已完成；源端与目标端数据静止，无写入 | 启动 Compare 模块全量校验；选择 MD5 模式；生成校验报告 | 校验报告显示源端与目标端 MD5 值完全一致；`failure_record_file.log` 无新增错误记录 | 适用于初始迁移后的基线验证 |
| **TC-02** | **实时增量同步延迟验证** | 增量同步链路已建立；源端具备写入权限 | 在源端执行 INSERT/UPDATE/DELETE；监控 KFS 同步延迟；检查目标端数据更新情况 | 同步延迟保持在 50ms 以内（企业版指标）；目标端数据与源端实时一致；`appliedLatency` 在合理范围内 | 需确保网络带宽充足，避免网络抖动影响延迟指标 |
| **TC-03** | **断点续传与一致性修复** | 同步任务运行中；具备模拟故障权限 | 模拟网络中断或重启 KFS 服务；恢复网络或服务；观察自动重连与续传；执行一致性校验 | KFS 自动重连并从断点继续同步；无数据重复或丢失；校验通过，无差异记录 | 适用于主备切换、软件故障或网络抖动场景 |
| **TC-04** | **抽样校验性能验证** | 数据量较大（千万级）；业务处于运行状态 | 启动 Compare 模块抽样校验模式；监控校验耗时与资源占用；可对比抽样结果与全量结果 | 校验速度快，对业务性能影响小；抽样数据一致性良好 | 适用于生产环境定期巡检，平衡速度与准确性 |

### 用例一：全量数据快照比对

**目标**：验证初始全量同步后，源端与目标端数据完全一致。

**步骤**：

1. 在 KFS 管控平台或命令行启动全量同步任务。
2. 全量同步完成后，执行一致性校验。
3. 使用 MD5 模式进行全量校验，生成校验报告。

**预期结果**：校验报告显示源端与目标端 MD5 值完全一致，无差异记录。

**验证方法**：执行校验命令后检查 `failure_record_file.log`，应无新增错误记录。若存在差异，Compare 模块会生成修复建议，修复时不产生数据冲突。

### 用例二：实时增量同步延迟与完整性验证

**目标**：验证增量同步的实时性和数据完整性。

**步骤**：

1. 在源端执行一系列 DML 操作（INSERT/UPDATE/DELETE）。
2. 监控 KFS 同步延迟；企业版支持最小数据同步延迟 50ms。
3. 检查目标端数据是否实时更新。

**预期结果**：同步延迟保持在 50ms 以内，目标端数据与源端实时一致。

**验证方法**：使用 `fsrepctl` 命令查看 `appliedLastSeqno` 是否持续增长、`appliedLatency` 是否在合理范围内；同时检查 `replicator-user.log` 确认无报错。

### 用例三：异常场景下的断点续传与一致性修复

**目标**：验证网络中断或主备切换后，KFS 能否断点续传并保证数据不丢失。

**步骤**：

1. 在同步过程中模拟网络中断或重启 KFS 服务。
2. 恢复网络或服务后，观察 KFS 是否自动重连并续传。
3. 再次执行一致性校验。

**预期结果**：KFS 自动重连，从断点处继续同步，无数据重复或丢失，校验通过。

**验证方法**：检查 `fsrepsvc.log` 确认有重连日志；执行全量或抽样校验，确认数据一致性。

### 用例四：生产环境抽样校验

在千万级数据量且业务运行的情况下，可启动 Compare 模块的抽样校验模式，观察校验耗时与资源占用，并按需与全量结果对比。该用例适用于生产环境定期巡检，用于平衡校验速度与准确性。

## 常见问题与最佳实践

### 同步中断后的快速恢复

同步链路因网络抖动中断时，KFS 的断点续传机制会自动尝试重连。若自动重连失败，可手动执行 `fsrepctl wait -state ONLINE -limit <秒>` 等待服务恢复。

💡 **建议**：生产环境建议配置 HA 集群，至少 2 台机器加 1 个虚拟节点，以提高可用性。虚拟节点只参与仲裁，不承载同步；未达到半数节点在线时 HA 不会选主，需确保集群节点数量满足要求。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

### 生产环境性能调优

1. **线程数调整**：根据数据量调整 Extractor 和 Applier 的线程数，避免 CPU 占用过高。单个数据源日增归档量极限≤5TB，但实际性能需根据硬件配置评估。
2. **网络优化**：确保源端与目标端之间网络带宽充足、延迟低。
3. **定期校验**：建议定期执行抽样校验，及时发现数据不一致问题。

## FAQ

### Q：KFS 在异构数据同步中，如何确保源端 Oracle/MySQL 与目标端 KingbaseES 之间的数据类型映射正确？

A：KFS 通过物理日志解析技术，自动识别源端数据结构并映射到目标端。对于复杂类型，建议在 `flysync.ini` 中配置映射规则；具体兼容性建议联系厂商确认。

### Q：存量数据全量同步后，如何快速验证千万级数据表的一致性而不影响业务性能？

A：推荐使用抽样校验模式。该模式仅校验部分数据块，速度快且对业务影响小。若抽样校验通过，可认为整体一致性良好。

### Q：同步链路因网络抖动中断后，KFS 的断点续传机制如何确保不重复同步或数据丢失？

A：KFS 基于 LSN（日志序列号）进行断点续传。中断后，KFS 从最后一个成功提交的 LSN 处继续同步，确保数据不重复、不丢失。

### Q：KFS 的 Compare 校验模块支持哪些校验模式？数据量极大时推荐哪种模式以平衡速度与准确性？

A：支持图形化界面、命令行、精简模式、MD5 模式、全量及抽样校验。数据量极大时，推荐使用抽样校验模式，以平衡速度与准确性。

### Q：存量改造期间，如果目标端出现数据冲突，KFS 的修复机制是否会覆盖源端的最新变更？

A：KFS 的修复机制基于数据库快照比对，修复时不产生数据冲突。它会根据源端数据修正目标端数据，确保最终一致性。

---

**💡 更多资源推荐**

如需进一步了解金仓数据库（KingbaseES）及其行业应用实践，可参考以下官方资源，快速上手开发与运维：

- [金仓社区](https://bbs.kingbase.com.cn/)：技术交流、问题答疑、经验分享的一站式互动平台，与 DBA 和开发者同行共进。
- [金仓解决方案](https://www.kingbase.com.cn/solution/details_522_491.html)：一站式全栈数据库迁移与云化解决方案，兼容多源异构数据平滑迁移，保障业务高可用、实时集成与持续高性能。
- [金仓案例](https://www.kingbase.com.cn/category/case.html)：真实用户场景与落地成果，展现金仓数据库在高可用、高性能、信创适配等方面的能力。
- [金仓文档](https://docs.kingbase.com.cn/)：权威、详尽的产品手册与技术指南，涵盖安装部署、开发编程、运维管理等全生命周期内容。
- [金仓知识库](https://bbs.kingbase.com.cn/knowledge)：结构化知识图谱与常见问题解答，快速定位技术要点。
- [用户实践](https://bbs.kingbase.com.cn/blog)：汇聚用户真实心得与实践智慧，让你的数据库之旅有迹可循。
- [免费在线体验](https://kesonline.kingbase.com.cn/)：无需安装，即开即用，快速感受 KingbaseES 核心功能。
- [免费下载](https://www.kingbase.com.cn/download.html)：获取最新版安装包、驱动、工具及补丁，支持多平台与国产芯片环境。
- [数字化建设百科](https://www.kingbase.com.cn/explore/)：涵盖数字化战略规划、数据集成、指标管理、数据库可视化应用等各个方面，助力企业数字化转型。
- [拾光速递](https://bbs.kingbase.com.cn/forumDetail?articleId=b90ac273f11d3a852cec2a41bcd9bffb)：每月社区精选，汇总热门活动、精华文章、热门问答等核心内容，助你一键掌握最新动态与技术热点。
- [KingbaseFlySync实践探索](https://www.kingbase.com.cn/KingbaseFlySync/)：异构数据源之间的大规模数据流转与实时同步。
- [金仓一体机建设百科](https://www.kingbase.com.cn/KXData-explorer/)：金仓数据库一体机建设百科，提供一体机相关的技术文档和实践指南。

**开源资源：**

- [GitHub – Kingbase-docs](https://github.com/hgsandy/Kingbase-docs)：金仓数据库文档开源仓库，欢迎 Star 与贡献。
- [Gitee – Kingbase-docs](https://gitee.com/hgsandy/kingbase-docs)：金仓数据库文档国内镜像仓库，访问更便捷。

欢迎访问以上资源，开启您的金仓数据库之旅！
