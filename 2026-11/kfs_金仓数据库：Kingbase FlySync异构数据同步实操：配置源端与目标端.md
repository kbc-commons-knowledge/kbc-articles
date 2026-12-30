# 金仓数据库：Kingbase FlySync异构数据同步实操：配置源端与目标端

在信创与数据库国产化替代持续推进的背景下，金仓数据库在核心系统中的应用日益广泛，本文对此展开说明。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


本文旨在指导已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师，快速完成异构数据源之间的CDC（Change Data Capture）链路配置。通过正确填写连接参数、指定数据源类型及同步范围，实现Oracle、MySQL、KingbaseES等异构数据库间的实时增量同步。**核心目标是建立稳定、低延迟的数据同步通道，确保源端变更能实时捕获并传输至目标端。**

## 1. 操作目标

### 1.1 本文目标
完成KFS源端与目标端的数据库连接配置，建立CDC同步链路。重点解决异构环境下的连接认证、协议适配及同步范围控制问题。

### 1.2 适用环境
- **KFS版本**：V9及以上版本（基于通用配置框架，后续简称KFS）。
- **支持异构源**：Oracle (10g/11g/12c/19c)、MySQL (5.5.48/5.7/8.0)、PostgreSQL (11.5/12/13/15/16)、KingbaseES (V7/V8/V9)、SQL Server (2008-2022)、DB2、以及部分大数据组件（如RocketMQ、RabbitMQ等）。
- **角色**：DBA / 运维工程师。

## 2. 环境准备

在启动配置前，必须确保底层网络和数据库状态满足CDC捕获条件。

### 2.1 网络与端口前置检查
确认KFS Manager/Console管理端口可达，并放行源端与目标端的数据库业务端口。**需特别注意，KFS通过RMI端口（默认11000）和KUF端口（默认3112）进行内部通信，确保防火墙未拦截这些关键端口。** 同时，确认源端数据库已开启归档或Binlog模式：
- Oracle：需处于 `ARCHIVELOG` 模式。
- MySQL：需开启 `BINLOG` 且 `binlog_format` 为 `ROW`。
- PostgreSQL：需设置 `wal_level = replica` 或 `logical`。

### 2.2 权限准备
源端和目标端需创建专用的同步账号。严禁使用 `sys`、`root` 或具有高危权限的超级管理员账号。**最佳实践是创建最小权限的 `replication-user`，仅赋予读取归档日志、Binlog或逻辑解码所需的权限。** 例如，Oracle需具备 `SELECT ANY DICTIONARY` 权限，MySQL需具备 `REPLICATION SLAVE` 权限。

## 3. 安装部署（配置阶段）

登录KFS Manager控制台，进入“数据源管理”或“同步任务配置”模块。

### 3.1 配置源端（Source）连接参数
在源端配置界面，填写以下核心参数以建立连接：
- `replication-host`：源端数据库IP地址。
- `replication-port`：源端数据库监听端口（如Oracle 1521, MySQL 3306）。
- `replication-user`：步骤2.2中创建的专用同步账号。
- `replication-password`：对应账号密码。

**关键步骤**：必须设置 `datasource-type` 以适配不同数据库协议。例如，若源端为Oracle，则填 `ORACLE`；若为MySQL，则填 `MYSQL`。

```properties
# KFS V9 源端配置示例
replication-host=192.168.1.100
replication-port=1521
replication-user=kfs_sync_user
replication-password=SecurePass123
datasource-type=ORACLE
```

### 3.2 配置目标端（Target）连接参数
目标端配置逻辑与源端类似，需填写目标数据库的连接信息，并指定对应的 `datasource-type`。若目标端为KES，则 `datasource-type` 应设为 `KES` 或 `POSTGRESQL`（视具体版本兼容定义而定）。

```properties
# KFS V9 目标端配置示例
replication-host=192.168.1.200
replication-port=54321
replication-user=kfs_target_user
replication-password=SecurePass456
datasource-type=KES
```

## 4. 配置步骤（同步范围与高级参数）

为避免全量同步导致性能瓶颈，需精确控制同步范围。

### 4.1 配置同步范围（Filter）
使用 `property=replicator.filter.replicate.do` 参数指定同步对象。**此参数支持Schema级或Table级过滤，格式通常为 `schema.table` 或 `schema.*`。** 例如，仅同步 `flysync` schema下的所有表：

```properties
# 仅同步 flysync schema 下的所有表
property=replicator.filter.replicate.do=flysync.*
```

若需同步特定表，可写为 `flysync.user_info`。未配置此参数时，默认可能同步所有对象，生产环境务必谨慎配置。

### 4.2 配置拓扑结构
根据业务需求选择拓扑结构。KFS支持一对一、一对多、多对一及级联等任意组合延伸。**对于简单的数据迁移场景，选择“一对一”拓扑即可；若需将多个源数据汇聚至一个目标库，则选择“多对一”。**

### 4.3 保存并应用配置
验证配置语法无误后保存。KFS具备断点续传功能，配置保存后，系统会校验参数合法性。

## 5. 验证测试

配置完成后，需通过以下步骤验证链路连通性及数据同步状态。

### 5.1 连接性验证
在KFS界面点击“测试连接”按钮。**预期结果**：显示“连接成功”或无报错，表明网络及认证无误。

### 5.2 同步链路状态验证
启动同步任务。**预期结果**：任务状态变为“Running”或“Active”，且日志中无 `Connect Error` 或 `Auth Failed` 错误。KFS以事务为单位保证一致性，启动后应能捕获源端变更。

### 5.3 数据一致性验证（可选）
在源端插入一条测试数据。**预期结果**：在目标端亚秒级内看到该数据出现。KFS具备数据校验功能，可定期比对源端与目标端数据一致性，确保同步准确。

## 6. 常见问题

### Q：KFS配置源端时，`datasource-type` 应该填什么？
A：需根据实际数据源填写，如Oracle填 `ORACLE`，MySQL填 `MYSQL`，KingbaseES填 `KES` 或 `POSTGRESQL`（视具体版本兼容定义而定，请参考支持矩阵）。

### Q：如何配置只同步特定的表？
A：在同步任务的高级参数中，设置 `property=replicator.filter.replicate.do=源库名.表名` 或 `schema.table`。

### Q：`replication-user` 需要具备哪些权限？
A：需要具备读取源端变更数据（如Oracle的归档日志、MySQL的Binlog）的权限，通常包括 `SELECT` 相关系统视图或 `REPLICATION` 角色。

### Q：配置完连接后，如何测试是否成功？
A：在KFS Manager控制台点击“测试连接”按钮，若返回“成功”则网络及认证无误；随后启动任务观察状态是否为“运行中”。

### Q：KFS支持哪些异构数据源？
A：支持Oracle, MySQL, PostgreSQL, KingbaseES, SQL Server, DB2, 以及多种大数据组件（如RocketMQ, RabbitMQ, PolarDB, OceanBase等，部分为POC状态）。

## 7. 最佳实践

### 7.1 使用专用同步账号
严禁使用 `sys`/`root`，创建最小权限的 `replication-user`。这符合安全合规要求，并降低因账号泄露导致的数据风险。

### 7.2 精确控制同步粒度
初期部署建议先配置单表同步验证，再扩展至Schema。**这有助于快速定位配置错误，并避免全量同步对源端数据库造成的性能冲击。**

### 7.3 监控断点续传与校验
利用KFS内置的数据校验功能，定期比对源端与目标端数据一致性。**KFS具备断点续传能力，在网络中断恢复后能自动从断点继续同步，确保数据不丢失。**
