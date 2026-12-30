# 金仓数据库：Kingbase FlySync目标端配置：过滤器与同步范围实操

在信创与数据库国产化替代持续推进的背景下，金仓数据库在核心系统中的应用日益广泛，本文对此展开说明。

![文章示意图](http://192.168.0.139:8001/images/c7372197a6f6.png)

本文旨在指导运维工程师在电科金仓异构数据同步软件Kingbase FlySync（简称KFS）环境中，精准配置目标端（Replicator）的同步范围与数据过滤器。通过合理配置，您可以实现**只同步特定库下的所有表**，或**排除特定表/模式**，从而满足复杂的业务隔离需求。本文适用于目标端为多种主流数据库及数据源的异构同步场景。

## 1. 操作目标与适用环境

本指南的核心目标是掌握KFS目标端配置的关键参数，确保数据同步的准确性与安全性。
**适用环境**：KFS Extract/Mgr已部署并正常运行，目标端数据库服务（如多种主流关系型数据库、开源数据库、云数据库等）已就绪，且KFS Manager与目标端网络互通。

在开始配置前，请确认目标端数据库用户具备必要的DML权限。若涉及异构DDL同步，目标端用户还需具备DDL权限。

## 2. 前置检查与环境准备

在修改配置前，请执行以下基础检查，避免因环境因素导致配置失败。

1.  **检查目标端状态**：确保目标端数据库服务正常运行，端口可达。
2.  **检查网络连通性**：从KFS Replicator所在服务器Ping通目标端IP，确保端口未被防火墙拦截。
3.  **确认权限**：登录目标端数据库，验证同步用户是否具有对应库表的读写权限。

💡 **建议**：不同数据库版本的兼容性可能存在差异。具体版本兼容性建议参考官方技术资料，确保目标端数据库版本在KFS支持范围内。

## 3. 目标端基础连接配置

在KFS的 `flysync.ini` 配置文件中，针对目标端（Replicator）需配置连接信息。不同数据库类型的配置略有差异，以下是通用配置逻辑及特殊场景说明。

### 3.1 通用配置示例

在 `flysync.ini` 的对应目标端服务段（如 `[kes_slave]` 或 `[mysql_slave]`）中，配置以下关键参数：

```ini
[my_target_db]
role=slave
master=192.168.1.100
members=192.168.1.200
kufl-port=3113
replication-host=192.168.1.200
replication-port=54321
replication-user=sync_user
replication-password=<您的密码>
datasource-type=kingbase
```

**预期结果**：Replicator能够识别目标端数据库类型，并建立基础连接通道。

### 3.2 Oracle DG/RAC 特殊配置

若目标端为Oracle DG或RAC，需特别注意连接地址的选择：

*   **Oracle DG**：`replication-host` **必须配置为DG主机IP**，而非VIP或SCAN IP，以确保同步链路的稳定性。
*   **Oracle RAC**：需在配置中体现集群相关参数。具体集群参数需参考官方KB文档（如KB2-PRD-KFS-00616），确保RAC节点信息正确映射。

⚠️ **警告**：错误的连接地址可能导致同步链路频繁断开或数据不一致。请务必在业务低峰期进行网络测试。

## 4. 配置同步范围与过滤器

KFS默认解析所有表对象的DML语句。为了实现精细化控制，必须通过 `property` 参数显式指定同步范围或排除列表。

### 4.1 配置同步范围（Do Filter）

**场景**：您只想同步 `flysync` 库下的所有表，忽略其他库的数据。

在 `flysync.ini` 的目标端服务段中添加以下配置：

```ini
[my_target_db]
# ... 其他基础配置 ...
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

**预期结果**：Replicator启动后，仅解析并应用 `flysync` 库下的DML操作。源端其他库的变更将被忽略。

### 4.2 配置排除过滤器（Ignore Filter）

**场景**：您需要同步大部分数据，但希望排除特定的表或模式（如测试表、日志表）。

在 `flysync.ini` 的目标端服务段中添加以下配置：

```ini
[my_target_db]
# ... 其他基础配置 ...
property=replicator.filter.replicate.ignore=test1.table2,test2.*
```

**预期结果**：目标端数据库不会入库 `test1.table2` 的Insert操作，也不会同步 `test2` 库下任何表的数据。

💡 **建议**：`do` 和 `ignore` 参数可组合使用。若同时配置，通常 `ignore` 优先级更高或根据具体版本逻辑生效，建议**优先使用 `do` 明确指定白名单**，以避免遗漏重要数据。

## 5. 异构DDL同步配置（高风险操作）

**关键限制**：KFS暂不支持异构数据库间的DDL同步。若源端和目标端数据库类型不同，执行DDL语句时可能会因语法差异导致目标端异常。

### 5.1 启用异构DDL支持

若业务强依赖DDL同步，需配置 `ddlSupport` 过滤器。请在 `flysync.ini` 中添加：

```ini
[my_target_db]
# ... 其他配置 ...
svc-remote-filters=replicate
# 注意：具体开启异构DDL支持的参数名需参考最新KB文档，通常涉及ddlSupport相关配置
```

⚠️ **警告**：开启异构DDL同步可能导致目标端出现语法错误。请务必在**业务低峰期**操作，并在业务处理完成后**立即关闭**此功能。

### 5.2 异常处理与序列号跳过

若同步过程中因DDL语法不兼容导致目标端异常，请按以下步骤处理：

1.  **手动执行转换后语法**：在目标端数据库手动执行转换后的DDL语句，确保目标端结构正确。
2.  **跳过错误序列号**：使用以下命令跳过出错的 `seqno`：

    ```bash
    fsrepctl online -skip-seqno <错误序列号>
    ```

3.  **恢复同步**：确认目标端状态正常后，同步进程将继续执行。

## 6. 验证测试

配置完成后，必须通过实际数据验证配置是否生效。

### 6.1 验证同步范围

1.  在源端 `flysync` 库插入一条测试数据。
2.  在源端其他库（如 `other_db`）插入一条测试数据。
3.  检查目标端：
    *   `flysync` 库中应存在测试数据。
    *   `other_db` 库中应**不存在**测试数据。

### 6.2 验证排除过滤器

1.  在源端配置排除的表（如 `test1.table2`）插入数据。
2.  检查目标端：`test1.table2` 表中**不应**有新增数据。

### 6.3 验证同步状态

执行以下命令检查Replicator服务状态：

```bash
fsrepctl status
```

**预期结果**：状态应显示为 `RUNNING` 或 `state: ONLINE`，且 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在合理范围。

## 7. 常见问题

### Q1: 配置了 `replicate.do` 后，其他库的数据也同步了怎么办？
**A**: 检查 `flysync.ini` 中 `property=replicator.filter.replicate.do` 是否配置正确。确保未误配通配符或路径错误。默认情况下KFS解析所有表对象的DML，必须显式配置此参数来限制范围。

### Q2: 目标端是Oracle DG，连接失败或同步异常？
**A**: 确认 `flysync.ini` 中配置的连接IP是否为DG主机IP。DG环境对网络节点有特定要求，普通VIP或SCAN IP可能不适用。

### Q3: 异构DDL同步时报错，如何跳过？
**A**: 1. 在目标端手动执行转换后的DDL语句。 2. 使用 `fsrepctl online -skip-seqno <seqno>` 跳过当前错误的序列号。 3. 确认业务无误后，关闭异构DDL同步功能。

### Q4: 如何排除某个库下的所有表？
**A**: 使用 `property=replicator.filter.replicate.ignore=库名.*`。例如 `property=replicator.filter.replicate.ignore=logs.*` 将排除 `logs` 库下所有表。

### Q5: KFS支持哪些数据库作为目标端？
**A**: 支持KingbaseES、PostgreSQL、Oracle（单机/DG/RAC）、MySQL、MariaDB。具体版本兼容性请参考对应KB文档。
