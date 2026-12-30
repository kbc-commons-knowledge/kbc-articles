# 金仓数据库异构数据同步软件 Kingbase FlySync（KFS）大表分片全量迁移部署实操指南

结合金仓数据库的落地实践，本文对核心概念、操作步骤与验证方法进行了系统整理。

![文章示意图](http://192.168.0.139:8001/images/27eb21559468.png)

电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）是一款强大的异构数据同步软件，支持实时/增量同步及数据初始搬迁（全量迁移）。针对 DBA 和运维工程师在异构环境（如多种主流数据库及数据源迁移到金仓数据库/KingbaseES）中面临的大表迁移、海量数据搬迁痛点，本指南提供标准化的实操路径。核心目标是通过合理的工具选型（自带工具 vs Kingbase Flysync Loader）和分片策略，实现**生产环境不停机下的平滑迁移**，并利用断点续传与一致性比对确保数据完整。

## 1. 操作目标

### 1.1 场景定义
本方案适用于以下核心场景：
- **异构数据同步**：源端与目标端数据库类型不同（如多种主流关系型数据库、开源数据库迁移到金仓数据库/KingbaseES），且表结构可能需要名称映射或列过滤。
- **大表/海量数据全量迁移**：处理超过常规阈值的海量数据，需通过分片或分批策略降低对源端业务的影响。
- **存量数据搬迁**：在异构迁移中，为保障生产不停机，需获取源端日志偏移量，先搬迁存量数据，再衔接增量同步。

### 1.2 适用环境
- **源端**：多种主流数据库及数据源（关系型数据库、开源数据库、云数据库等）。
- **目标端**：金仓数据库/KingbaseES。
- **网络**：源端与目标端网络互通，建议低延迟环境以发挥亚秒级同步优势。

## 2. 环境准备

### 2.1 系统与环境要求
- 确保源端和目标端服务器操作系统兼容 KFS 运行环境（通常为 Linux）。
- 确保源端数据库开启归档日志（如 Oracle Archive Log、MySQL Binlog 等），这是实现增量同步和获取日志偏移量的基础。

### 2.2 前置检查清单
1. **网络连通性**：测试源端、目标端及 KFS 服务器之间的端口连通性。
2. **权限准备**：
   - 源端：需具备读取日志权限及同步用户权限。
   - 目标端：需具备建表、插入数据及创建同步用户权限。
3. **工具准备**：确认 KFS 安装包已下载，License 文件有效。

### 2.3 关键依赖确认
- **日志偏移量获取**：确认源端数据库支持获取当前日志位点（SCN/LSN/GTID），这是后续增量衔接的关键。
- **表结构兼容性**：检查大表是否包含 KFS 自带迁移工具不支持的对象（如 PLSQL、外键），如有需提前制定手动处理方案。

## 3. 安装部署

### 3.1 KFS 基础组件部署
1. **解压安装包**：
   ```bash
   tar -xzf kfs-installer.tar.gz
   ```
2. **初始化配置**：在安装用户 $HOME 下创建 `flysync.ini`，填写基础连接信息。
3. **校验配置**：
   ```bash
   fspm validate
   ```
   **预期结果**：无报错输出，提示配置校验通过。
4. **安装服务**：
   ```bash
   fspm install
   ```
5. **部署 License**：将 `license.dat` 复制到安装目录。
6. **启动服务**：
   ```bash
   replicator start
   ```

### 3.2 验证安装状态
执行以下命令检查服务状态：
```bash
fsrepctl services
```
**预期结果**：关键服务（如 Extractor、Replicator）状态显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，需检查日志 `fsrepsvc.log` 排查。

## 4. 配置与迁移策略

### 4.1 异构同步链路配置
在 `flysync.ini` 中配置源端（Master）和目标端（Slave）信息。以 MySQL 源到金仓数据库/KingbaseES 目标为例：

```ini
[mysql_master]
role=master
master=192.168.1.100
members=192.168.1.100
replication-host=192.168.1.100
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
# 配置过滤规则，如只同步 flysync 库下的表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate

[kes_slave]
role=slave
master=192.168.1.100
members=192.168.1.200
replication-host=192.168.1.200
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
```

### 4.2 大表分片与分批策略配置
针对大表迁移，KFS 支持**少量多次**策略。建议将表分组，**每组最多 50 个表**，避免单次任务过大导致源端压力过高或内存溢出。
- **分片逻辑**：对于超大单表，若不支持物理分片，可通过业务逻辑拆分为多个小表，或利用 Loader 的并发读取能力。
- **并发控制**：在 `flysync.ini` 中调整 Extractor 和 Replicator 的并发线程数，平衡迁移速度与资源占用。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。
- **断点续传**：KFS 默认支持断点续传，任务中断后可从断点继续，无需全量重跑。

## 5. 全量迁移实操

### 5.1 方案一：使用 KFS 自带迁移工具（<200GB）
适用于数据量小于 200GB 且表结构相对简单的场景。

#### 5.1.1 表结构迁移
使用 KFS 自带的表结构迁移工具，支持异构表名映射和列过滤。
```bash
# 示例命令，具体参数参考工具文档
kfs-migrate-schema -source <source_config> -target <target_config> -mapping <mapping_file>
```
**注意**：该工具**不支持** PLSQL 对象及外键信息迁移，需手动处理。

#### 5.1.2 表数据迁移
执行表数据迁移，支持目标端存在数据时的迁移（可配置覆盖或追加策略）。
```bash
kfs-migrate-data -source <source_config> -target <target_config> -tables <table_list>
```
**预期结果**：迁移日志显示 `Success`，并记录迁移行数。

### 5.2 方案二：使用 Kingbase Flysync Loader（复杂异构/大表）
当源端无高效导出工具，或数据转换规则复杂时，使用集成在 KFS 中的 **Kingbase Flysync Loader**。

#### 5.2.1 Loader 任务配置
通过中间库实现数据读取、转换和导入。配置 Loader 任务文件，定义源端连接、目标端连接及转换规则。
```properties
# Loader 配置示例片段
source.type=mysql
source.url=jdbc:mysql://192.168.1.100:3306/flysync
target.type=kingbase
target.url=jdbc:kingbase://192.168.1.200:54321/flysync
# 定义转换规则
transform.rule=column_mapping
```

#### 5.2.2 执行与监控
启动 Loader 任务，并监控执行进度。
```bash
# 启动 Loader 任务
kfs-loader start -task <task_name>
```
**预期结果**：监控界面或日志显示数据读取速率和写入速率，确保无报错。

### 5.3 日志偏移量记录与增量衔接
**关键步骤**：在全量迁移开始前，必须记录源端的**日志偏移量**（如 Oracle 的 SCN，MySQL 的 Binlog Position）。
1. 查询源端当前日志位点。
2. 在 KFS 同步配置中，指定从该偏移量开始增量同步。
3. 全量迁移完成后，增量任务自动从该位点开始捕获变更，实现无缝衔接。

## 6. 验证测试

### 6.1 迁移后数据一致性校验
使用 KFS 提供的数据一致性比对功能，验证迁移后的数据行数及关键业务字段一致性。
- **比对方法**：运行一致性比对任务，对比源端和目标端的记录数及哈希值。
- **修复**：若发现不一致，可使用 KFS 的一致性修复功能进行自动或手动修复。

### 6.2 同步链路连通性验证
检查同步链路状态，确保增量同步正常运行。
```bash
fsrepctl status
```
**预期结果**：显示 `state: ONLINE`，且 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在合理范围（亚秒级）。

## 7. 常见问题

### Q: KFS 自带迁移工具不支持外键和 PLSQL，迁移后如何保证数据完整性？
A: KFS 自带迁移工具仅针对表结构和表数据。建议在迁移前手动导出外键定义和 PLSQL 对象，在目标端单独创建或执行。迁移完成后，可通过 KFS 的一致性比对功能验证数据行数及关键业务字段一致性。

### Q: 我的源库是多种主流数据库，目标库是金仓数据库/KingbaseES，表名大小写不一致，如何配置？
A: 使用 KFS 自带的表结构迁移工具时，配置文件中支持“表名称映射”参数。您可以在配置中指定源表名到目标表名的映射关系（如 `SOURCE_TABLE = TARGET_TABLE`），以解决异构环境下的命名差异问题。

### Q: 单表数据超过 200GB，是否还能使用 KFS 自带工具？
A: 官方建议存量数据小于 200GB 时使用 KFS 自带工具。对于超过 200GB 的大表，建议采用 **Kingbase Flysync Loader** 进行迁移，或者将大表按业务逻辑拆分为多个小表/分区进行“少量多次”迁移（每组不超过 50 个表），以降低对源端数据库的压力并提高成功率。

### Q: 迁移过程中如果网络中断，数据会重复或丢失吗？
A: KFS 支持**断点续传**和**数据一致性比对**。在使用自带工具或 Loader 时，建议记录迁移任务的状态。若使用同步链路进行后续增量同步，需确保在迁移开始前记录了源端的**日志偏移量**，以便增量任务从正确的偏移量开始，避免数据冲突或遗漏。

### Q: Kingbase Flysync Loader 和 KFS 自带迁移工具有什么区别？如何选择？
A: **KFS 自带工具**轻量、快速，适合异构但结构相对简单、数据量 <200GB 的场景，支持表级映射。**Loader** 是集成在 KFS 中的 ETL 工具，功能更强，支持通过中间库进行复杂的数据转换和读取，适合源端缺乏高效导出工具、数据转换规则复杂或数据量极大的场景。

## 8. 最佳实践

### 8.1 大表迁移分批建议
- **分组限制**：严格遵循“少量多次”原则，每组表数量不超过 50 个。
- **错峰执行**：避免在业务高峰期执行大规模全量迁移，选择业务低峰期进行。
- **监控资源**：实时监控源端和 KFS 服务器的 CPU、内存及 IO 使用率，必要时调整并发线程数。

### 8.2 异构映射规范
- **命名规范**：在迁移前统一源端和目标端的命名规范，减少映射配置复杂度。
- **类型转换**：提前确认异构数据类型映射关系（如 Oracle 的 CLOB 到金仓数据库/KingbaseES 的 TEXT），避免迁移后数据截断或乱码。

### 8.3 监控与告警配置
- **关键指标**：监控 `appliedLastSeqno`（应用序列号）和 `appliedLatency`（延迟时间）。
- **告警阈值**：设置延迟告警阈值（如超过 10 秒），及时发现同步瓶颈。
- **日志审计**：定期审计 `fsrepsvc.log` 和 `failure_record_file.log`，排查潜在错误。
