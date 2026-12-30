# 金仓数据库：Kingbase FlySync高可用故障自动切换实操指南

结合金仓数据库的落地实践，本文对核心概念、操作步骤与验证方法进行了系统整理。

![文章示意图](http://192.168.0.139:8001/images/01fc2ad86e85.png)

本指南面向已部署电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师。操作目标是验证并配置KFS在企业版环境下的**高可用故障自动切换与断点续传能力**。适用环境为KFS企业版，需确认License包含HA特性。预期结果是当底层数据库主备集群发生自动切换，或KFS节点出现网络/进程故障时，KFS能够自动感知并恢复同步链路，利用断点记录实现数据续传，无需人工重置同步位置，确保数据连续性。

## 1. 环境准备与前置检查

在配置自动切换前，必须确保底层基础设施满足高可用要求。KFS本身不承载业务数据存储，而是作为同步工具与KingbaseES等数据库互补运行。

1.  **数据库主备就绪**：源端和目标端的数据库集群必须已部署主备架构，并具备自动切换能力（如通过Keepalived或数据库原生高可用组件）。
2.  **网络连通性**：KFS节点与数据库之间、KFS集群节点之间必须保持网络互通。需排除防火墙策略（如iptables）导致的假性故障。
3.  **HA部署基础**：KFS服务进程需部署在具备高可用能力的操作系统环境中，建议配合外部HA软件管理KFS进程的生命周期。

**验证方法**：在源端和目标端分别执行数据库主备切换测试，确认数据库服务能在故障发生后自动漂移至备节点，且IP或连接地址保持稳定。

## 2. 安装部署（HA基础）

KFS的安装需遵循标准链路，确保服务进程在源端和目标端均正确注册。

1.  **解压与初始化**：在安装用户 `$HOME` 目录下解压安装包，并编写 `flysync.ini` 配置文件。
2.  **校验配置**：执行 `fspm validate` 命令（整行不带参数），校验 `flysync.ini` 语法及HA集群配置。
3.  **安装服务**：执行 `fspm install` 安装KFS服务。
4.  **License部署**：将 `license.dat` 复制到安装目录，确保企业版HA特性生效。
5.  **启动服务**：执行 `replicator start` 启动同步服务。

**预期结果**：服务进程启动成功，无报错日志。

**验证方法**：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出中包含 `state: ONLINE`。

⚠️ **警告**：`fspm validate` 仅校验配置文件，不检查数据库连通性；若配置错误导致同步中断，请在维护窗口操作。

## 3. 关键配置步骤

KFS的高可用能力依赖于 `flysync.ini` 中的HA集群配置及断点续传参数。以下配置基于企业版标准模板，需根据实际IP调整。

### 3.1 HA集群参数配置

在 `flysync.ini` 中，需明确区分源端集群（Master）和目标端集群（Local）。

```ini
[defaults]
# 基础路径与端口
install-directory=/opt/kfs/install
rmi-port=11000
# HA集群模式开启
repl_ha_cluster_mode=true

# 目标端集群配置（Local Cluster）
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=10.10.3.72:8081::100
repl_ha_local_cluster_node_id=10.10.3.72:8081::100

# 源端集群配置（Master Cluster）
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=10.10.3.71:8081::100
```

**关键信息**：`repl_ha_local_cluster_server_lists` 和 `repl_ha_master_cluster_server_lists` 必须列出各自集群的全部节点，**成员集合必须完全一致**，不得混列源端和目标端机器。

### 3.2 数据源与断点续传配置

在数据源段（如 `[mysql_master]` 或 `[kes_slave]`）中，确保启用异构主库支持及自动恢复参数。

```ini
[mysql_master]
role=master
master=10.10.3.71
# 断点续传相关参数（默认值参考，可根据需求调整）
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
# 启用异构主库支持
enable-heterogeneous-master=true
```

**验证方法**：修改配置后，需重新执行 `fspm validate` 并通过 `fsrepctl wait -state ONLINE -limit 60` 等待服务恢复在线状态。

## 4. 验证测试：故障模拟与自动切换

验证自动切换功能的核心在于模拟故障并观察KFS的自愈行为。

1.  **正常同步基线**：确认KFS状态为 `state: ONLINE`，且 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在合理范围。
2.  **模拟数据库主备切换**：
    *   操作：在源端数据库触发主备切换。
    *   观察：KFS日志（`fsrepsvc.log`）中应记录连接断开及重新连接的过程。
    *   **关键验证**：切换完成后，检查KFS是否自动定位到断点位置并继续同步，而非从头开始或报错停止。
3.  **模拟网络故障**：
    *   操作：通过 `iptables` 模拟KFS节点与数据库间的短暂网络中断。
    *   恢复：网络恢复后，观察KFS是否自动重连并续传。

**预期结果**：故障恢复后，KFS状态自动回归 `state: ONLINE`，数据无丢失、无重复。

⚠️ **警告**：HA集群中，若未达到半数节点在线，系统将不会选主，切换不会发生。测试前需核对节点数量与在线状态。

## 5. 常见问题

### Q：切换后KFS状态为STOPPED，如何自动恢复？
A：首先检查 `fsrepctl services` 确认进程状态。若为STOPPED，执行 `replicator start` 重启服务。KFS企业版支持故障自动恢复，重启后应自动读取断点记录继续同步。若仍无法恢复，检查 `failure_record_file.log` 排查底层连接错误。

### Q：如何确认KFS是否记录了断点位置？
A：KFS的断点信息通常记录在同步元数据中。在恢复后，通过监控 `appliedLastSeqno` 的增长情况判断。若Seqno连续增长，说明续传成功；若出现跳变或停滞，需检查 `replicator-user.log`。

### Q：网络闪断导致KFS频繁切换，如何调整超时参数？
A：调整 `repl_auto_recovery_max_attempts`（最大尝试次数）和 `repl_auto_recovery_delay_interval`（重试间隔）。适当增加重试间隔可避免网络抖动引发的频繁切换，但会增加故障检测时间。具体参数需结合版本确认。

### Q：主备切换后，目标端数据是否一致？
A：KFS支持数据库主备切换后的断点续传。只要切换过程中KFS未发生数据损坏，恢复后目标端数据应与源端保持一致。建议定期执行数据一致性比对。

### Q：如何查看KFS的断点续传日志？
A：主要查看 `fsrepsvc.log` 和 `replicator-user.log`。关注关键字“recovery”、“checkpoint”或“seqno”相关的日志条目，确认断点记录点。

## 6. 最佳实践

💡 **建议**：建立对KFS进程状态及数据库主备切换事件的监控告警。

1.  **监控指标**：重点监控 `state: ONLINE/OFFLINE/ERROR` 状态变化及 `appliedLatency`。延迟突增往往预示同步链路异常。
2.  **定期演练**：定期执行主备切换演练，验证KFS断点续传能力。这是验证高可用架构有效性的唯一可靠方式。
3.  **日志归档**：妥善保存 `fsrepsvc.log`、`failure_record_file.log` 等日志文件，以便故障回溯。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

**关键信息**：KFS的故障自动恢复依赖于底层数据库的高可用能力及KFS自身的断点记录机制。**双机热备高可用自动切换**功能需配合稳定的网络环境和正确的HA配置才能生效。
