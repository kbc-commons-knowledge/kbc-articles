# 电科金仓数据库异构数据同步软件 Kingbase FlySync 双轨并行容灾方案指南

围绕金仓数据库在实际项目中的应用，本文梳理了相关技术要点与实施经验，供技术团队参考。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


## 1. 方案概述

本指南旨在指导运维工程师基于**[电科金仓异构数据同步软件 Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称 KFS）**构建“双轨并行”容灾架构。该方案主要应用于同城或异地数据中心场景，通过建立两条独立且冗余的数据同步链路，实现关键业务数据的实时同步与高可用保障。

**核心价值**：
- **高可用性**：确保在单点故障或数据中心级灾难发生时，业务能够快速切换至备用链路。
- **数据一致性**：满足 RPO（恢复点目标）接近零和 RTO（恢复时间目标）极短的业务连续性要求。
- **异构支持**：支持多种主流数据库及数据源之间的数据同步，适应复杂的异构环境。

**适用环境**：
- 操作系统：Linux（如 CentOS 7/8, Ubuntu 20.04 等）
- 数据库：KingbaseES 或其他主流关系型数据库
- 网络：低延迟、高带宽的网络环境

## 2. 环境准备

在部署 KFS 之前，需确保基础设施满足硬性要求，以避免因资源瓶颈导致同步延迟。

**服务器资源建议**：
- CPU：4核及以上
- 内存：8GB及以上
- 磁盘：IOPS 需满足峰值写入需求

**前置检查清单**：
1.  **日志配置**：确认源端数据库已开启归档日志（Archive Log）及最小附加日志（Supplemental Logging），这是 CDC（变更数据捕获）功能的基础。
2.  **目标端准备**：确认目标端数据库已创建同步所需的表空间和用户，并预执行源端 DDL 以保持结构一致。
3.  **网络连通性**：确认源端与目标端之间网络通畅，防火墙已开放 KFS 所需端口。

> **注意**：修改数据库归档模式或日志级别可能导致数据库重启或性能波动，请务必在维护窗口进行操作。

## 3. 安装部署

KFS 的安装遵循标准命令行流程，确保环境一致性与服务可控性。

**步骤 1：解压与校验**
将安装包解压至指定目录，并使用 `fspm validate` 校验配置文件。

```bash
# 解压安装包
tar -zxvf kfs-xxx.tar.gz -C /opt/
cd /opt/kfs/install

# 校验配置
./fspm validate
```

**预期结果**：校验通过，无报错输出。

**步骤 2：安装服务**
执行安装命令，初始化 KFS 元数据及基础服务。

```bash
# 执行安装
./fspm install
```

**预期结果**：KFS 服务进程启动，日志显示安装成功。

**步骤 3：启动服务**
复制 `license.dat` 到安装目录，并启动 Replicator 服务。

```bash
# 复制 License
cp license.dat /opt/kfs/install/

# 启动 Replicator
./replicator start

# 验证状态
./fsrepctl services
```

**预期结果**：执行 `fsrepctl services` 后，看到 `state: ONLINE`，表明服务正常运行。

## 4. 配置步骤

“双轨并行”方案的核心在于构建两条独立且冗余的数据同步链路，分别指向同城和异地数据中心。配置需在 `flysync.ini` 中完成，确保源端捕获与目标端应用逻辑清晰分离。

**步骤 1：配置源端捕获（Master）**
在 `flysync.ini` 的 `[mysql_master]` 段中，配置源端数据库连接及捕获参数。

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
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

**预期结果**：捕获进程能够读取源端日志，无权限或连接错误。

**步骤 2：配置目标端应用（Slave）**
在 `[kes_slave]` 段中，配置目标端 KingbaseES 的连接信息及同步参数。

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

**预期结果**：应用进程启动，目标端数据随源端变化而更新。

**步骤 3：配置 HA 集群与双轨冗余**
为实现双轨并行的高可用，需配置 HA 集群。在 `config.properties` 中定义集群节点，确保主备链路冗余。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=10.10.3.72:8081::100
nodeLists=10.10.3.72:8081::100,10.10.3.73:8081::90
```

同时，在 `flysync.ini` 的 `[defaults]` 段中配置 HA 集群列表，区分源端集群与目标端集群。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=10.10.3.72:8081::100
repl_ha_local_cluster_node_id=10.10.3.72:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=10.10.3.71:8081::100
```

**预期结果**：HA 集群状态稳定，当主节点故障时，备节点能自动接管。

## 5. 验证测试

**功能验证**：
在源端插入/更新/删除数据，检查目标端是否在秒级内同步。
**验证方法**：对比源端与目标端的 `COUNT(*)` 及最新一条记录的 `timestamp`，确保数据一致。

**容灾验证**：
模拟网络中断或目标端数据库宕机，检查 KFS 是否具备断点续传能力。
**验证方法**：恢复网络/数据库后，检查 KFS 日志显示 `Recovery completed`，且数据无丢失。使用 `fsrepctl wait -state ONLINE -limit 60` 等待服务恢复。

**性能验证**：
使用压力测试工具模拟高并发写入，监控 KFS 的捕获延迟（Capture Latency）和应用延迟（Apply Latency）。
**预期结果**：延迟应保持在可接受范围内（如 <1 秒，具体视业务要求而定）。

## 6. 常见问题

### Q：同步延迟突然增大如何处理？
A：检查源端数据库负载（CPU/IO）、网络带宽是否饱和，以及目标端是否有长事务阻塞。

### Q：目标端数据与源端不一致？
A：检查是否发生网络分区导致数据丢失，使用 KFS 的校验功能比对数据块，必要时执行全量重同步。

### Q：捕获进程启动失败，报错类似数据库错误？
A：检查源端数据库是否开启归档及附加日志，确认 KFS 用户权限是否正确。

### Q：如何监控 KFS 同步状态？
A：使用 KFS 提供的 Web 控制台或 CLI 命令 `fsrepctl services`，集成 Prometheus+Grafana 进行可视化监控。

### Q：“双轨并行”方案中，如何确保两端数据最终一致性？
A：配置 KFS 的冲突检测与解决策略，并在业务层增加版本号或时间戳校验机制。

## 7. 最佳实践

- **配置分离**：将 KFS 的配置与业务代码分离，便于版本管理和故障隔离。
- **定期备份**：定期备份源端和目标端数据库，以防逻辑错误。
- **监控告警**：设置同步延迟、队列长度、进程状态的告警阈值，确保问题早发现早处理。
- **平滑切换**：在切换容灾链路时，先同步少量数据进行验证，再逐步全量切换。
