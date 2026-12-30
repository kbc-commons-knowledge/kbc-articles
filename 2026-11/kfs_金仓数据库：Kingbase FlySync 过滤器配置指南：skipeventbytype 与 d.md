# 金仓数据库：Kingbase FlySync 过滤器配置指南：skipeventbytype 与 dropcolumn 实操

金仓数据库在实际业务中如何落地？本文结合具体场景，整理了关键逻辑、实施步骤与参考建议。

![文章示意图](http://192.168.0.139:8001/images/1edf52404e74.png)


本文旨在指导运维工程师在电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）中配置核心过滤器。通过配置 `skipeventbytype` 实现同步类型过滤，以及 `dropcolumn` 实现列级过滤，您可以有效优化同步链路性能并满足特定业务合规需求。本文聚焦于源端与目标端的差异化配置策略，确保在减少网络传输的同时保障数据一致性。

## 1. 操作目标

### 1.1 本文目的
KFS 支持多种过滤器配置，包括同步类型过滤、延迟同步、列过滤及大小写转换等。本文重点演示如何配置 `skipeventbytype`（按事件类型过滤）和 `dropcolumn`（按列过滤），以解决同步性能瓶颈和特定数据清洗需求。

### 1.2 适用场景与版本
本指南适用于已部署 KFS 的 DBA 和运维工程师。适用于多种主流关系型数据库、开源数据库、云数据库及消息队列之间的异构数据同步场景。

## 2. 环境准备

### 2.1 系统与环境要求
在配置过滤器之前，需确保基础连接参数配置正确。关键参数包括：
- `replication-host` / `replication-port`：源端/目标端数据库的 IP 和端口。
- `replication-user` / `replication-password`：数据库同步账号及密码。
- `datasource-type`：数据源类型标识。
- `members`：当前 KFS 服务所在服务器的 IP 地址。
- `profile-script`：环境变量文件路径，用于加载 KFS 运行环境。

### 2.2 前置检查清单
- 确认源端与目标端网络连通性。
- 确认 `kufl-port`（默认 3112）和 `rmi-port`（默认 11000）已开放。
- 若涉及多源同步，确保 `property=replicator.extractor.dbms.serverId` 全局唯一，避免冲突。

## 3. 安装部署

### 3.1 安装步骤与预期结果
1. 解压安装包。
2. 在安装用户 $HOME 下编写 `flysync.ini`。
3. 执行 `fspm validate` 校验配置。
4. 执行 `fspm install` 安装服务。
5. 复制 `license.dat` 至安装目录。
6. 执行 `replicator start` 启动服务。
7. 使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 检查状态。
   - **预期结果**：服务状态显示 `state: ONLINE`。

### 3.2 关键端口与参数定义
- `kufl-port`：KFS 服务 KUFL 端口，默认 3112。
- `rmi-port`：KFS 实例 RMI 端口，默认 11000。
- `master-kufl-port`：源端 KFS 服务的 KUFL 端口，需与源端配置保持一致。
- `enable-heterogeneous-master`：在异构同步（如 MySQL 源）时设为 `true`，避免字符串解析乱码。

## 4. 配置步骤

### 4.1 源端过滤器配置：`skipeventbytype` 与 `dropcolumn`
源端配置的核心目标是**减少存储开销和网络传输量**。建议在 `flysync.ini` 的源端服务段（如 `[mysql_master]`）中配置以下过滤器：

1. **同步类型过滤 (`skipeventbytype`)**：
   - 配置仅允许特定操作（如仅 INSERT 或 INSERT+UPDATE）进行同步，忽略 DELETE 或其他操作。
   - 这能显著降低源端日志解析压力。

2. **列过滤 (`dropcolumn`)**：
   - 配置忽略特定列（如日志字段、大文本字段）。
   - **建议**：在源端配置 `dropcolumn` 可在数据发出前即丢弃无用数据，提升传输效率。

3. **其他源端建议配置**：
   - `dropstatementdata`：进一步清理非必要数据。
   - `replicate`：启用同步复制。

### 4.2 目标端过滤器配置：`dropcolumn` 与 `delay`
目标端配置侧重于数据清洗、可追溯性及误操作补救。建议在目标端服务段（如 `[kes_slave]`）中配置：

1. **延迟同步 (`delay`)**：
   - 允许源端和目标端保持时间差。
   - **场景**：用于误操作后的数据找回（补救），或便于自动化数据比对。

2. **列过滤 (`dropcolumn`)**：
   - 确保目标表结构一致性，过滤掉源端未过滤但目标端不需要的列。

3. **大小写转换 (`casetransform`)**：
   - 通过 `property=replicator.filter.casetransform.to_upper_case=true/false` 配置。
   - 实现 DML 语句的大小写转换，满足目标库格式要求。

4. **其他目标端建议配置**：
   - `rename`：用于字段重命名适配。
   - `replicate`：启用同步复制。

### 4.3 配置注意事项与最佳实践
- **配置位置**：`skipeventbytype` 和 `dropcolumn` 在源端和目标端均可配置，但**源端配置性能收益更大**。
- **参数一致性**：确保 `master-kufl-port` 与源端实际配置一致。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

## 5. 验证测试

### 5.1 基础连通性验证
1. 执行 `fsrepctl wait -state ONLINE -limit 60`。
   - **预期结果**：命令在 60 秒内返回成功，服务状态为 `ONLINE`。
2. 检查日志文件 `fsrepsvc.log`、`failure_record_file.log`、`replicator-user.log`。
   - **预期结果**：无报错信息，同步链路正常建立。

### 5.2 过滤器功能验证
1. **验证 `skipeventbytype`**：
   - 在源端执行非允许类型的操作（如 DELETE）。
   - **预期结果**：目标端无对应数据变更，日志中显示事件被过滤。
2. **验证 `dropcolumn`**：
   - 在源端执行 INSERT 操作，包含被过滤的列。
   - **预期结果**：目标端数据成功插入，但被过滤的列值为空或默认值，且未占用网络带宽。
3. **验证错误排查**：
   - 设置 `repl_auto_recovery_max_attempts=0` 关闭重连重试。
   - **预期结果**：同步出错时，状态中直接显示具体错误信息，便于快速定位。

## 6. 常见问题

### Q：KFS 中 `skipeventbytype` 过滤器具体支持哪些操作类型过滤？
A：支持针对不同表设置仅允许特定的操作，例如仅允许 INSERT 同步，或仅允许 INSERT+UPDATE 同步，忽略其他类型操作。

### Q：为什么建议在源端配置 `dropcolumn` 和 `skipeventbytype`？
A：在源端配置这些过滤器可以显著减少源端的存储压力和网络传输量，从而提升整体同步性能。

### Q：`delay` 过滤器通常在什么场景下使用？
A：`delay` 过滤器主要用于目标端，允许源端和目标端保持时间差，适用于误操作后的数据找回（补救）场景，也便于自动化数据比对。

### Q：配置 KFS 同步时，MySQL 源的 `serverId` 需要注意什么？
A：`property=replicator.extractor.dbms.serverId` 表示源端 MySQL 与 MySQL 数据库节点的 serverId 不能重复，必须保证全局唯一，否则会导致同步冲突或错误。

### Q：如何排查 KFS 同步过程中的错误信息？
A：可以通过设置 `repl_auto_recovery_max_attempts=0` 来关闭重连重试功能，这样可以从状态中直接看到相关的错误信息，便于快速定位问题。

## 7. 最佳实践

### 7.1 性能优化建议
- **源端优先过滤**：优先配置 `dropstatementdata`、`skipeventbytype`、`dropcolumn`，从源头减少数据量，降低网络 I/O 和存储开销。
- **目标端清洗**：利用 `casetransform` 进行数据清洗，利用 `delay` 进行数据找回，确保目标数据质量。

### 7.2 运维监控建议
- **状态监控**：定期检查 `state: ONLINE / OFFLINE / ERROR`，配合 `appliedLastSeqno` 增长与 `appliedLatency` 监控同步延迟。
- **日志审计**：定期分析 `fsrepsvc.log` 和 `replicator-user.log`，及时发现过滤规则冲突或配置错误。
- **版本兼容性**：具体版本兼容性建议向厂商确认，确保过滤器功能在目标版本中可用。
