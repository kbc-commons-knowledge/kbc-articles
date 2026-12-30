# 电科金仓数据库异构数据同步软件 Kingbase FlySync 高级参数配置指南

金仓数据库在实际业务中如何落地？本文结合具体场景，整理了关键逻辑、实施步骤与参考建议。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


本文旨在指导已完成**电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）**基础安装的用户，进行高级运行时参数的配置。适用场景涵盖源端/目标端连接配置、KFS实例端口调整、高可用（HA）集群部署以及数据同步范围过滤。

## 1. 环境准备

在修改任何配置之前，请确保KFS服务已安装完毕，且当前操作账户具备修改配置文件的权限。**网络准备**方面，需确保源端/目标端数据库与KFS节点间网络互通，防火墙已开放所需端口（如RMI、KUFL、HA通信端口）。**备份要求**方面，配置变更前务必备份 `profile-script` 及现有的 `flysync.ini` 配置文件，以便在配置错误时快速回滚。

## 2. 安装部署与基础参数配置

KFS的高级参数主要通过修改 `flysync.ini` 配置文件实现。配置文件位于安装目录，需根据实际环境调整。

### 2.1 环境变量配置

KFS依赖环境变量文件来识别运行环境。在 `flysync.ini` 的 `[defaults]` 部分，需指定环境变量文件路径及运行用户。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
RUN_AS_USER=安装用户
```

**预期结果**：KFS服务启动时能正确加载环境变量，并以指定用户身份运行。

**验证方法**：执行 `fspm validate` 检查配置语法，无报错即表示基础环境配置正确。

### 2.2 源端/目标端连接信息配置

以源端MySQL服务 `[mysql_master]` 为例，需明确指定数据库连接核心参数。`members` 为当前服务器IP，`replication-host` 为数据库IP，`replication-port` 为数据库端口，`replication-user` 和 `replication-password` 为认证信息。`datasource-type` 指定数据库类型，`datasource-mysql-conf` 指向MySQL配置文件路径。

```ini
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
```

**预期结果**：KFS能成功连接源端数据库并读取元数据。

**验证方法**：启动服务后，检查 `fsrepsvc.log` 日志，确认无连接拒绝错误。

### 2.3 端口与角色配置

KFS实例使用RMI端口进行服务间通信，默认端口为11000；KUFL端口用于日志捕获，默认端口为3112。`rmi-port` 和 `kufl-port` 可根据实际网络情况修改，但需确保端口未被占用。服务角色通过 `role` 参数定义，源端为 `master`，目标端为 `slave`。

```ini
[defaults]
rmi-port=11000

[mysql_master]
# ... 其他配置
kufl-port=3112
```

**预期结果**：KFS服务监听在指定端口，且角色标识正确。

**验证方法**：使用 `fsrepctl services` 查看服务状态，确认端口监听正常。

## 3. 高可用（HA）集群配置

KFS支持高可用集群部署，通过 `repl_ha_cluster_mode` 开启。HA配置涉及集群组ID、节点ID及服务器列表，**配置错误可能导致集群脑裂或无法选主**。

### 3.1 开启HA模式

在 `[defaults]` 中设置 `repl_ha_cluster_mode=true` 以启用HA功能。

```ini
[defaults]
repl_ha_cluster_mode=true
```

**预期结果**：KFS实例进入HA集群管理状态。

### 3.2 集群身份与组配置

HA集群需区分源端集群和目标端集群。`repl_ha_local_cluster_group_id` 配置目标端集群名称，`repl_ha_master_cluster_group_id` 配置源端集群名称。**集群组ID在多集群环境中必须唯一**，避免节点误连。

```ini
[defaults]
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_master_cluster_group_id=kfsha_source
```

**预期结果**：集群节点能正确识别所属集群组。

### 3.3 节点列表与优先级配置

`repl_ha_local_cluster_server_lists` 配置目标端KFS集群所有机器的nodeId，格式为 `IP:PORT::PRIORITY`。`repl_ha_master_cluster_server_lists` 配置源端KFS集群所有机器的nodeId。优先级数字越大，权重越高。`repl_ha_local_cluster_node_id` 配置当前机器的nodeId。

⚠️ **警告**：`repl_ha_local_cluster_server_lists` 与 `config.properties` 中的 `nodeLists` 必须列出同一集群的全部节点，成员集合完全一致，不得一处1台、另一处2台。

```ini
[defaults]
repl_ha_local_cluster_server_lists=10.10.3.72:8081::100
repl_ha_local_cluster_node_id=10.10.3.72:8081::100
repl_ha_master_cluster_server_lists=10.10.3.71:8081::100
```

**预期结果**：HA集群能正常选举主节点，并在主节点故障时切换。

**验证方法**：模拟主节点宕机，观察日志中是否有切换记录，并使用 `fsrepctl -service <服务名> status` 检查新主节点状态是否为 `ONLINE`。

## 4. 同步过滤与异构优化

KFS提供灵活的同步过滤机制和异构同步优化参数，确保数据同步的精确性和兼容性。

### 4.1 同步范围过滤

通过 `property=replicator.filter.replicate.do` 指定同步的范围，如 `flysync.*` 表示同步flysync库下面的所有表的DML。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

```ini
[mysql_master]
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

**预期结果**：KFS仅同步指定库表的数据。

**验证方法**：在源端插入测试数据，检查目标端是否按过滤规则同步。

### 4.2 异构同步特殊参数

异构同步（如MySQL到KES）时，不同数据库对字符串解析机制不同，可能导致乱码。需开启 `enable-heterogeneous-master=true` 来避免此问题。同时，`property=replicator.extractor.dbms.serverId` 需确保源端唯一性，避免冲突。

```ini
[mysql_master]
enable-heterogeneous-master=true
property=replicator.extractor.dbms.serverId=1001
```

**预期结果**：异构同步数据无乱码，serverId无冲突。

**验证方法**：同步包含特殊字符的数据，检查目标端显示是否正常。

### 4.3 重试与容错机制

KFS提供自动恢复机制，通过 `repl_auto_recovery_max_attempts` 设置重连尝试次数。默认值为30，设为0表示关闭重连重试功能，关闭后能从状态中看到相关的错误信息。`repl_auto_recovery_delay_interval` 和 `repl_auto_recovery_reset_interval` 配置重试间隔。

```ini
[mysql_master]
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

**预期结果**：网络波动时KFS能自动重连，或按配置快速报错。

**验证方法**：断开源端网络，观察日志中是否有错误记录及重连行为。

## 5. 验证测试

完成配置后，需进行全面的验证测试。

**连接验证**：使用 `fsrepctl services` 查看服务状态，确认连接正常。

**HA验证**：模拟节点宕机，观察集群切换及日志中的错误信息（若关闭重试）。

**同步验证**：在源端插入测试数据，检查目标端是否按过滤规则同步。

**常见问题**

### Q：HA集群无法建立连接？
A：检查 `repl_ha_local_cluster_server_lists` 格式及端口防火墙，确保所有节点网络互通。

### Q：异构同步出现乱码？
A：检查是否开启 `enable-heterogeneous-master=true` 参数。

### Q：如何关闭自动重连以快速报错？
A：设置 `repl_auto_recovery_max_attempts=0`，关闭自动重连功能，便于在日志中排查。

### Q：同步了不该同步的表？
A：检查 `replicator.filter.replicate.do` 规则配置，确保范围精确。

### Q：端口冲突如何解决？
A：修改 `rmi-port` 或 `kufl-port` 为非默认值，并重启服务生效。

## 6. 最佳实践

💡 **建议**：将 `profile-script` 纳入版本控制，确保配置变更可追溯。生产环境建议开启HA并重试机制，开发环境可关闭重试以便调试。过滤规则应尽量精确，避免同步全表大事务数据，以减少网络开销和目标端负载。
