# 电科金仓数据库异构数据同步软件Kingbase FlySync部署实操：配置异构数据同步

本文以金仓数据库为背景，围绕常见业务场景梳理技术思路、实施路径与注意事项。

![文章示意图](http://192.168.0.139:8001/images/52a8c1f10228.png)


本文旨在指导 DBA 和运维工程师完成[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）在异构环境下的部署、配置与基础验证。适用场景包括异地容灾、数据集中共享以及云迁移等。通过本指南，读者将掌握从环境准备、服务安装、参数配置到链路验证的全流程操作，确保 MySQL 到 KingbaseES 的数据同步链路稳定运行。

## 1. 环境准备

在开始部署前，必须确保底层基础设施满足 KFS 的运行要求。**源端数据库需开启 Binlog 日志，这是 KFS 通过物理日志解析技术实现数据按需流转的前提条件。**

*   **操作系统**：建议使用 CentOS/RHEL 7+ 或麒麟 V10 等主流 Linux 发行版。
*   **网络连通性**：部署 KFS 的服务器必须能够同时访问源端 MySQL 和目标端 KingbaseES 的数据库端口。
*   **端口规划**：确保以下默认端口未被占用，若需修改请在配置文件中同步调整：
    *   `rmi-port`：默认 11000
    *   `kufl-port`：默认 3112

## 2. 安装部署

KFS 的核心组件是 `replicator`。部署过程相对标准化，重点在于版本一致性和依赖文件的完整性。

### 步骤 1：解压安装
将下载好的 `replicator` 压缩文件上传至服务器指定目录并解压。**源端和目标端部署的 KFS 版本必须保持一致，建议统一使用 C4 版本，以避免协议兼容性问题。**

```bash
# 示例操作：解压 replicator 安装包
tar -zxvf replicator-c4.tar.gz -C /opt/flysync/
```

**预期结果**：解压后 `/opt/flysync/` 目录下应包含完整的 `bin`、`conf`、`lib` 等子目录。

### 步骤 2：配置 JDBC 驱动
KFS 需要 JDBC 驱动来连接源端和目标端数据库。请将对应的驱动 JAR 包拷贝至 KFS 的驱动目录。

```bash
# 示例操作：拷贝 KingbaseES 驱动
cp kingbase8-8.6.0.jar /opt/flysync/lib/

# 示例操作：拷贝 MySQL 驱动
cp mysql-connector-java.jar /opt/flysync/lib/
```

**预期结果**：驱动文件存在于 `lib` 目录下，且无权限报错。

### 步骤 3：上传 License
上传合法的 License 文件至 KFS 指定的 License 目录。

**预期结果**：启动服务时，日志中无 License 缺失或无效的错误提示。

## 3. 配置步骤

配置是 KFS 部署的核心，主要涉及数据源连接、MySQL 特定优化、同步范围过滤及高可用设置。

### 关键配置 1：数据源连接配置
编辑数据源配置文件（如 `datasource-mysql-conf` 或 KES 对应配置），填写连接信息。

```properties
# 源端 MySQL 配置示例
replication-host=192.168.1.100
replication-port=3306
replication-user=sync_user
replication-password=your_password

# 目标端 KingbaseES 配置示例
kingbase-dbname=target_db
datasource-version=V9
```

**预期结果**：配置文件语法正确，IP、端口、用户名密码无误。

### 关键配置 2：MySQL 特定优化
针对 MySQL 源端，需处理节点 ID 冲突和字符集问题。

```properties
# 解决源端 MySQL 节点 serverId 冲突
property=replicator.extractor.dbms.serverId=1001

# 避免 MySQL 解析字符串乱码
enable-heterogeneous-master=true
```

**预期结果**：同步服务启动后，不再报 serverId 冲突错误，且中文字符传输正常。

### 关键配置 3：同步范围过滤
通过配置项指定需要同步的数据库和表，避免全量同步带来的性能开销。

```properties
# 同步 flysync 库下的所有表 DML
property=replicator.filter.replicate.do=flysync.*

# 指定创建的数据库名字（若目标端不存在）
property=replicator.filter.dbselector.db=flysync
```

**预期结果**：仅配置中指定的库表会被同步，其他表变更将被忽略。

### 关键配置 4：高可用与重连
配置服务中断后的自动恢复行为。

```properties
# 设置为 0 表示关闭重连重试功能
repl_auto_recovery_max_attempts=0
```

**预期结果**：服务在连接失败时遵循设定的重试策略，避免无限重试占用资源。

## 4. 验证测试

部署完成后，需通过以下步骤验证同步链路是否连通及数据是否流转。

### 服务状态检查
启动同步服务并检查其状态。

```bash
# 启动服务
./start.sh

# 检查状态
./status.sh
```

**预期结果**：命令输出中 `state` 字段显示为 `online`。若显示 `offline` 或 `error`，请检查日志文件定位原因。

### 链路连通性验证
在源端 MySQL 执行 DML 操作，观察目标端 KingbaseES 是否同步更新。

1.  在源端 MySQL 的 `flysync` 库中插入一条测试数据。
2.  等待片刻（通常秒级），查询目标端 KingbaseES 的对应表。

**预期结果**：目标端表中出现与源端一致的数据记录，证明初始搬迁及增量同步链路畅通。

## 5. 常见问题

### Q: 启动时报错 License 无效或未找到？
A: 检查 License 文件路径及权限，确保已上传至指定目录，且文件格式正确。

### Q: MySQL 源端数据出现乱码？
A: 检查配置 `enable-heterogeneous-master=true` 是否生效，该参数用于避免 MySQL 解析字符串乱码。

### Q: 同步服务无法连接数据库？
A: 检查 `replication-host/port/user/password` 配置，确认网络连通性及 JDBC 驱动是否匹配。

### Q: 如何限制只同步特定表？
A: 修改 `property=replicator.filter.replicate.do` 参数，精确指定库表名，如 `db_name.table_name`。

### Q: 服务中断后自动恢复失败？
A: 检查 `repl_auto_recovery_max_attempts` 配置，适当调整重试次数或检查网络稳定性。

## 6. 最佳实践

💡 **建议保持版本一致性**：源端和目标端部署的 KFS 版本必须一致，避免协议兼容性问题导致同步异常。

💡 **建议遵循权限最小化原则**：数据库同步账号仅需赋予 SELECT（源端）和 INSERT/UPDATE/DELETE（目标端）权限，以及 Binlog 读取权限，降低安全风险。

💡 **建议严格管理端口**：默认 11000 和 3112 端口需确保防火墙放行，避免网络策略拦截导致同步中断。
