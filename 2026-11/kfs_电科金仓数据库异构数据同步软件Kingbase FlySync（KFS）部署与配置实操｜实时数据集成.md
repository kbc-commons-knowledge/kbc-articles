# 电科金仓数据库异构数据同步软件Kingbase FlySync（KFS）部署与配置实操｜实时数据集成

本文以金仓数据库为背景，围绕常见业务场景梳理技术思路、实施路径与注意事项。

![文章示意图](http://192.168.0.139:8001/images/b4cf7c09e2e7.png)


本文档旨在指导运维工程师完成电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）的部署与配置。KFS 基于增量/物理日志解析技术，支持多种主流数据库及数据源之间的实时数据集成。通过本指南，您可以快速搭建一对一、一对多或级联等同步拓扑，实现异构数据源之间的大规模增量数据流转，并具备断点续传与数据一致性修复能力。

## 1. 操作目标与适用环境

本实操指南适用于已采购 KFS 的 DBA 和运维工程师。核心目标是实现异构数据源之间的实时数据集成，满足同城/异地灾备、数据集中共享等场景需求。

**适用环境前提：**
- 源端数据库需开启 binlog 或相应增量日志。
- 目标端数据库需具备接收同步数据的权限。
- 网络需确保 KFS 节点与源/目标库之间端口互通。

## 2. 环境准备与安装部署

### 2.1 安装包解压与初始化

首先，获取 KFS 安装包并解压至目标服务器。在安装用户 `$HOME` 目录下创建配置文件 `flysync.ini`。

**预期结果：** 安装目录结构完整，配置文件模板就绪。

### 2.2 配置文件编写

在 `flysync.ini` 中配置服务参数。需特别注意端口配置，避免与现有服务冲突。

**关键配置项说明：**
- `rmi-port`：默认 11000，用于 RMI/JMX 通信。
- `kufl-port`：默认 3112，用于 KUFL 协议通信。
- 管控平台默认端口为 8089，服务中心默认端口为 8090，比对服务默认端口为 8091。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 其他 HA 相关配置见后续章节
```

**验证方法：** 执行 `fspm validate` 命令校验配置语法。

**预期结果：** 终端输出 `Validate OK` 或类似成功提示，无语法错误。

### 2.3 服务安装与启动

使用 `fspm install` 安装服务，随后复制 `license.dat` 至安装目录，并启动同步服务。

```bash
# 安装服务
fspm install

# 复制 License
cp license.dat /opt/kfs/install/

# 启动同步服务
replicator start
```

**验证方法：** 使用 `fsrepctl services` 查看服务状态。

**预期结果：** 服务状态显示 `state: ONLINE`，表明同步引擎已就绪。

## 3. 异构数据源配置详解

KFS 支持丰富的异构数据源。以下以 MySQL 作为源端，Kingbase 作为目标端为例，展示关键参数配置。

### 3.1 源端 MySQL 配置

在 `flysync.ini` 的 `[mysql_master]` 段中配置源端连接信息。

**关键参数：**
- `datasource-type=mysql`：指定源端类型。
- `datasource-mysql-conf`：指向 MySQL 的 `my.cnf` 路径，用于解析日志格式。
- `property=replicator.extractor.dbms.serverId`：设置源端 MySQL 的 serverId，需确保与 MySQL 实例及 KFS 节点不重复。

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
enable-heterogeneous-master=true
```

**⚠️ 警告：** `enable-heterogeneous-master=true` 必须开启，以避免 MySQL 解析字符串时出现乱码问题。

### 3.2 目标端 Kingbase 配置

在 `[kes_slave]` 段中配置目标端信息。

```ini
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

**预期结果：** 配置保存后，KFS 能够识别源端日志位置并连接目标端数据库。

## 4. 同步范围与高级参数配置

### 4.1 指定同步范围

通过 `property=replicator.filter.replicate.do` 控制同步对象范围。

**示例：**
```ini
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```
**预期结果：** 仅同步 `flysync` 库下的所有表的 DML 操作。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 4.2 断点续传与恢复机制

KFS 支持高容错能力，包括断点续传和数据一致性比对修复。

**恢复参数配置（示例值）：**
- `repl_auto_recovery_max_attempts=30`：最大重试次数。
- `repl_auto_recovery_delay_interval=60s`：重试延迟间隔。
- `repl_auto_recovery_reset_interval=300s`：重置间隔。

**注意：** 上述参数值为示例，实际生产环境请根据业务容忍度调整。若需关闭重连重试功能，可将 `repl_auto_recovery_max_attempts` 设置为 0。

## 5. 高可用（HA）拓扑配置

KFS 支持一对一、一对多、多对一及级联等多种拓扑结构。在 HA 场景下，需配置 `config.properties` 和 `flysync.ini` 中的 HA 参数。

### 5.1 config.properties 配置

位于 HA 包 `conf` 目录，仅包含四个关键键。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=10.10.3.72:8081::100
nodeLists=10.10.3.72:8081::100,10.10.3.73:8081::90
```

**硬约束：**
- `nodeId` / `nodeLists` / `groupId` / `dataPath` 仅出现在此文件。
- HA 至少需 2 台机器 + 1 个虚拟节点。虚拟节点端口写 `-1`（如 `10.10.0.108:-1::0`），仅参与仲裁，不承载同步。
- 未达到半数节点在线时，HA 不会进行主节点切换。

### 5.2 flysync.ini HA 参数

```ini
[defaults]
repl_ha_local_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=10.10.3.72:8081::100
repl_ha_local_cluster_node_id=10.10.3.72:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=10.10.3.71:8081::100
```

**验证方法：** 确保 `repl_ha_local_cluster_server_lists`（目标端集群）与 `repl_ha_master_cluster_server_lists`（源端集群）成员集合正确，且不与 `config.properties` 中的 `nodeLists` 混淆。

## 6. 验证测试

### 6.1 服务状态验证

执行以下命令检查同步状态。

```bash
fsrepctl services
```

**预期结果：** 看到 `state: ONLINE`。同时观察 `appliedLastSeqno` 是否增长，`appliedLatency` 是否在合理范围。

### 6.2 断点续传验证

模拟网络中断后恢复，观察同步是否从断点继续，而非重新全量同步。

**预期结果：** 中断后恢复，同步位点未回退，`appliedLastSeqno` 连续增长。

### 6.3 数据一致性比对

利用 KFS 内置的数据一致性比对和修复功能，验证源端与目标端数据是否一致。

**预期结果：** 比对服务（默认端口 8091）返回一致，或自动修复差异数据。

## 7. 常见问题

### Q: MySQL 源端字符串解析乱码如何解决？
A: 在 `flysync.ini` 的源端配置段中，设置 `enable-heterogeneous-master=true`。

### Q: 如何关闭同步中断后的自动重连重试？
A: 设置 `repl_auto_recovery_max_attempts=0`。

### Q: 端口冲突如何解决？
A: KFS 默认 RMI 端口为 11000，KUFL 端口为 3112。可在 `flysync.ini` 中自定义 `rmi-port` 和 `kufl-port`，并确保防火墙放行。

### Q: 过滤规则未生效怎么办？
A: 检查 `property=replicator.filter.replicate.do` 格式是否正确。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### Q: KFS 支持哪些异构数据源？
A: KFS 支持丰富的异构数据源，包括多种主流关系型数据库、开源数据库、云数据库及消息队列。具体兼容性建议联系厂商确认。

## 8. 最佳实践

💡 **建议：** 在生产环境中，建议采用 HA 拓扑结构，至少部署 2 个同步节点加 1 个虚拟仲裁节点，以确保高可用性。同时，定期监控 `appliedLatency`，若延迟过高，需检查网络带宽或源端日志解析压力。对于全量搬迁场景，对外口径性能指标为 文档给出的全量搬迁口径，但具体表现受硬件配置影响，请勿线性外推。
