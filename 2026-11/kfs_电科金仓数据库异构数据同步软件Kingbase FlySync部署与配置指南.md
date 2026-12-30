# 电科金仓数据库异构数据同步软件Kingbase FlySync部署与配置指南

围绕金仓数据库在实际项目中的应用，本文梳理了相关技术要点与实施经验，供技术团队参考。

![文章示意图](http://192.168.0.139:8001/images/8c36738a6471.png)


本文档旨在指导数据库管理员（DBA）和运维工程师快速完成**电科金仓异构数据同步软件Kingbase FlySync（简称KFS）**的部署与配置。KFS是一款面向异构数据平台间实现实时、增量数据同步的产品，基于物理日志解析技术，支持丰富的异构数据源、多种同步拓扑结构及数据一致性保障。通过本指南，用户可掌握从环境准备、服务启动到链路验证的全流程操作，确保数据在源端与目标端之间安全、高效流转。

## 1. 操作目标与环境准备

### 1.1 操作目标：构建异构数据实时同步链路
本次部署的核心目标是建立一条稳定的数据同步链路。KFS支持实时增量同步、断点续传及多种拓扑结构（如一对一、一对多、级联等）。**请确保源数据库和目标数据库的网络互通，且防火墙已放行KFS所需的通信端口。** 同步链路建立后，可实现数据不丢失、状态可监控、流转数据量可统计，并支持DDL操作及数据一致性比对修复。

### 1.2 环境准备：系统要求与前置检查清单
在开始安装前，请完成以下前置检查。通用Linux/Windows环境需满足以下基础条件：
1.  **操作系统**：支持主流Linux发行版（如CentOS、Ubuntu等）及Windows Server。
2.  **Java环境**：确保已安装JDK，并配置好`JAVA_HOME`环境变量。
3.  **端口规划**：
    *   **管控平台默认HTTP端口8089**，默认HTTPS端口8088。
    *   **Manager默认HTTP端口8090**。
    *   **KFS实例RMI端口**：默认为11000。
    *   **KFS服务KUFL端口**：默认3112。
    *   ⚠️ **注意**：请确保上述端口未被其他服务占用。若需自定义端口，请在配置文件中明确指定。
4.  **数据库权限**：源端和目标端数据库用户需具备读取日志、创建同步相关对象及执行DDL的权限。

## 2. 安装部署实操

### 2.1 Linux/Windows 安装包获取与解压
从官方渠道获取KFS安装包后，将其上传至目标服务器。以下以Linux环境为例进行解压操作：

```bash
# 假设安装包名为 kingbase_flysync.tar.gz
tar -zxvf kingbase_flysync.tar.gz -C /opt/kfs/
cd /opt/kfs/
```

对于Windows环境，可直接解压至指定目录，如`C:\Program Files\Kingbase\FlySync`。**请确保安装路径不包含中文字符或特殊空格，以避免路径解析错误。**

### 2.2 启动 KFS 服务与端口验证
解压完成后，进入KFS的`bin`目录启动服务。启动前需确认配置文件`kfs.conf`（或类似名称）已根据实际需求修改。

```bash
# Linux 环境下启动服务
./start.sh

# 验证服务是否启动成功
ps -ef | grep kfs
```

执行后应看到KFS相关的Java进程。同时，检查端口监听状态：

```bash
netstat -tlnp | grep -E '11000|3112|8089|8090'
```

**预期结果**：应看到RMI端口（默认11000）、KUFL端口（默认3112）以及管控平台端口处于LISTEN状态。若端口未监听，请检查日志文件（通常在`logs/`目录下）以排查启动错误。

## 3. 关键配置步骤

KFS的配置核心在于源端（Master）和目标端（Slave）的角色定义及数据库连接参数。配置文件通常位于`conf/`目录下。

### 3.1 源端 (Master) 核心配置详解
源端负责解析数据库日志并推送数据。关键配置如下：

```properties
# 角色定义：源端必须设置为 master
role=master

# RMI 和 KUFL 端口配置
rmi-port=11000
kufl-port=3112

# 数据库连接信息
replication-host=192.168.1.100
replication-port=54321
replication-user=kfs_user
replication-password=your_password

# 数据源类型：如 mysql, oracle, kingbase 等
datasource-type=mysql

# 数据库名称
kingbase-dbname=target_db_name

# 数据源版本
datasource-version=V9
```

**预期结果**：源端服务启动后，应能成功连接至源数据库并解析初始日志位点。

### 3.2 目标端 (Slave) 核心配置详解
目标端负责接收并应用数据。关键配置如下：

```properties
# 角色定义：目标端必须设置为 slave
role=slave

# 源端 Master 的 IP 地址
master=192.168.1.200

# 数据库连接信息（目标端数据库）
replication-host=192.168.1.200
replication-port=54321
replication-user=kfs_user
replication-password=your_password

# 数据源类型
datasource-type=kingbase
```

**预期结果**：目标端服务启动后，应能连接至目标数据库并等待来自源端的数据推送。

### 3.3 异构同步特有参数说明
针对异构同步（如MySQL到KingbaseES），需特别注意以下参数以避免数据异常：

```properties
# 避免 MySQL 解析字符串出现乱码
enable-heterogeneous-master=true

# 源端 MySQL 与 MySQL 数据库节点 serverId 必须唯一
property=replicator.extractor.dbms.serverId=1

# 指定同步的数据库范围，如 flysync.* 表示同步 flysync 库下的所有表
property=replicator.filter.dbselector.db=flysync

# 指定同步的表范围，如 flysync.* 表示同步 flysync 库下的所有表的 DML
property=replicator.filter.replicate.do=flysync.*

# 重连重试次数：设置为 0 表示关闭重连重试功能
repl_auto_recovery_max_attempts=0
```

**关键信息**：`datasource-mysql-conf`参数可用于指定MySQL的my.conf配置文件路径，以读取额外的连接配置。若需调整同步粒度，请修改`replicator.filter.replicate.do`参数。

## 4. 验证测试与监控

### 4.1 服务状态验证
通过查看KFS的日志文件确认服务状态。

```bash
tail -f logs/kfs.log
```

**预期结果**：日志中应出现“Service started successfully”或类似成功启动的提示，且无ERROR级别的报错。

### 4.2 同步链路连通性测试
在源端数据库中插入一条测试数据，观察目标端是否同步。

```sql
-- 源端执行
INSERT INTO test_table (id, name) VALUES (1, 'test_sync');
COMMIT;
```

**预期结果**：在目标端数据库中查询`test_table`，应能立即或极短时间内（亚秒级）看到该条记录。**KFS支持实时数据复制能力，大数据量场景下应保持低延迟。**

### 4.3 可视化监控看板验证
登录KFS的可视化管控平台（默认HTTP端口8089）。

1.  浏览器访问 `http://<KFS-Server-IP>:8089`。
2.  使用默认管理员账号登录。
3.  进入“同步监控”页面，查看同步任务的状态、吞吐量及延迟。

**预期结果**：监控看板应显示同步任务为“运行中”，且数据流转量随源端操作实时增加。若数据不一致，可通过平台提供的“数据一致性比对”功能进行修复。

## 5. 常见问题排查 (FAQ)

### Q：KFS 支持哪些具体的异构数据库源？
A：KFS支持丰富的异构数据源，具体支持列表请参考官方支持矩阵或联系厂商确认。典型场景包括MySQL、Oracle、SQL Server、PostgreSQL及KingbaseES等之间的双向或单向同步。

### Q：安装 KFS 前必须满足哪些系统依赖（如 JDK 版本）？
A：KFS依赖Java运行环境。具体JDK版本要求请参照安装包内的`README`或部署指南。通常建议安装JDK 1.8或更高版本，并确保`JAVA_HOME`环境变量配置正确。

### Q：源端和目的端的 rmi-port 和 kufl-port 冲突如何处理？
A：若默认端口（RMI 11000, KUFL 3112）被占用，请在配置文件中修改`rmi-port`和`kufl-port`为其他可用端口，并确保防火墙放行新端口。修改后需重启KFS服务。

### Q：异构同步时 MySQL 字符串乱码如何解决？
A：在源端（Master）配置文件中添加参数`enable-heterogeneous-master=true`，该参数专门用于避免MySQL解析字符串时出现乱码问题。

### Q：如何确认 KFS 服务已成功启动并监听端口？
A：执行`netstat -tlnp | grep <端口号>`命令。若看到对应端口（如11000、3112、8089）处于LISTEN状态，且日志中无报错，则表明服务已成功启动。

## 6. 最佳实践建议

💡 **建议**：在生产环境中，建议开启数据一致性比对功能，并合理设置`repl_auto_recovery_max_attempts`参数以平衡故障恢复与性能。**KFS支持断点续传，网络中断后无需重新全量同步，但建议定期监控同步延迟，确保数据实时性满足业务需求。** 此外，对于高并发场景，建议单独部署KFS实例，避免与数据库实例争抢资源。
