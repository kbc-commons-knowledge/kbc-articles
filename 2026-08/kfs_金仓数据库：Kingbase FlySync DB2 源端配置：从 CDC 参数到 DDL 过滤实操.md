# 金仓数据库：Kingbase FlySync DB2 源端配置：从 CDC 参数到 DDL 过滤实操指南

围绕金仓数据库在实际项目中的应用，本文梳理了相关技术要点与实施经验，供技术团队参考。

![Kingbase FlySync DB2 源端配置架构图](http://192.168.0.139:8001/images/ebaedab22297.png)

本文档旨在指导 DBA 和运维工程师完成**电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）**连接 DB2 源端的配置工作。通过本指南，您将掌握 CDC 参数配置框架、DDL 变更过滤策略及故障排查方法，快速构建稳定的 DB2 至 KES V9 或 PolarDB 的实时同步链路。

**适用环境**：
- 源端：IBM DB2 数据库。
- 目标端：KingbaseES (KES) V9/V8 或 PolarDB 等异构数据库。
- 操作系统：Linux / Windows（需满足 KFS 运行环境要求）。

## 1. 环境准备与前置检查

在启动 KFS 之前，必须确保源端 DB2 环境满足 CDC（Change Data Capture）捕获条件。

### 1.1 开启日志循环记录
DB2 必须开启循环日志或归档模式，否则 KFS 无法持续读取增量日志。
**预期结果**：DB2 实例状态显示日志模式为循环或归档。

```bash
# 在 DB2 实例中执行（示例）
db2 get dbcfg for <数据库名> | grep -i "log"
```

### 1.2 网络与权限准备
确保 KFS 服务器能通过网络访问 DB2 的监听端口（默认 50000）。
DB2 作为 CDC 源端通常需要高权限账号。请提前联系 DB2 管理员准备具备 `SYSADM`、`SYSCTRL` 或 `SYSMAINT` 权限的账号，具体权限清单请严格参照官方技术资料执行。

### 1.3 确认 KFS 版本
确保安装的 KFS 版本为 V2R2 或更高，以支持最新的 DB2 解析特性。

## 2. KFS 源端配置实操

KFS 的配置文件通常位于 `$HOME/flysync.ini` 或独立的工作流配置目录中。配置核心在于定义源端连接信息及 CDC 捕获策略。

### 2.1 定位配置文件
找到 KFS 安装目录下的 `flysync.ini` 或工作流配置文件（如 `workflow.xml`）。

**预期结果**：成功定位到配置文件，且文件可读。

### 2.2 配置 CDC 连接参数
在配置文件的源端定义部分（Source Definition），填写 DB2 连接信息。CDC 参数（如 `ASNCDC` 相关项）需根据 DB2 版本和 KFS 版本进行微调。

```ini
# 示例配置框架
[source]
type = db2
host = <DB2_IP>
port = 50000
database = <DB_NAME>
username = <CDC_USER>
password = <CDC_PASSWORD>

# CDC 模式配置
cdc_mode = incremental
# 注意：具体的 CDC 捕获参数（如日志路径、缓冲区大小）需根据 DB2 环境调整
```

**验证方法**：
执行 KFS 配置检查命令或重启服务前的预检，确保无语法错误且能解析连接串。

### 2.3 配置 DDL 过滤策略（关键步骤）
为防止源端表结构变更（DDL）导致 KFS 解析报错（如列不匹配），必须启用过滤器机制。KFS 提供 `dropstatement` 等过滤器，可拦截特定 DDL 语句。

```ini
# 过滤器配置示例
[filters]
enabled = true
# 过滤掉 DROP 和 ALTER 语句，防止同步到目标端导致结构不一致
filter_type = dropstatement
# 具体规则可根据业务需求扩展，例如只同步特定表的 DDL
```

启用 DDL 过滤后，源端的表结构变更将不会自动同步到目标端。若业务强依赖结构同步，请务必在变更源端表结构前，先暂停 KFS 同步链路，完成结构变更后恢复同步。

**预期结果**：配置加载成功，KFS 日志中显示过滤器已激活。

## 3. 验证测试与链路连通性

配置完成后，需验证 KFS 源端工作流是否按预期运行。KFS 的源端处理分为两个核心阶段：**解析（binlog-to-q）**和**存储（q-to-kufl）**。

### 3.1 启动源端工作流
启动 KFS 服务，观察日志输出。

```bash
# 启动命令示例
./kfs start --config flysync.ini
```

**预期结果**：
1.  日志中出现 `Extractor` 模块启动信息。
2.  看到 `解析阶段 (binlog-to-q)` 和 `存储阶段 (q-to-kufl)` 均显示 `SUCCESS` 或 `Running` 状态。
3.  无 `SqlException` 报错。

### 3.2 功能验证
在 DB2 源端执行一条插入测试数据。

```sql
-- 在 DB2 中执行
INSERT INTO <测试表名> (col1, col2) VALUES ('test', 123);
```

**验证方法**：
1.  检查 KFS 内部内存队列（Memory Queue）是否有 `DBMSEvent` 生成。
2.  检查目标端（KES V9 或 PolarDB）是否同步接收到该条数据。
3.  确认数据内容一致。

## 4. 常见问题与故障排查（FAQ）

### Q1: 为什么报错 `com.ibm.db2.jcc.am.SqlException[jcc][t4][1065][12306]`？
**A**: 此错误由**表结构 DDL 变更导致列不匹配**引起。当 DB2 源端发生 `ALTER TABLE`（如增加/删除列）时，KFS 解析器缓存的元数据与源端日志中的实际列结构不一致，触发异常。
**解决**：
1.  立即暂停同步链路。
2.  检查源端 DDL 变更历史。
3.  若需同步结构变更，需先暂停同步，修改源端结构，再恢复同步。
4.  若不需同步结构，请在配置中启用 `dropstatement` 过滤器拦截此类 DDL。

### Q2: KFS 解析 DB2 增量数据的工作流程是怎样的？
**A**: 分为两阶段：
1.  **解析阶段 (binlog-to-q)**：`Extractor` 模块从 DB2 日志抽取数据，解析并封装为 `DBMSEvent` 存入内存队列。
2.  **存储阶段 (q-to-kufl)**：将内存队列中的事件封装为 `KUFL` 格式并持久化，准备传输。
任一阶段中断都会导致同步停止，需检查对应日志。

### Q3: 如何配置 KFS 过滤掉 DB2 的 DDL 语句？
**A**: 使用 KFS 的**过滤器机制**。在配置文件中启用 `dropstatement` 过滤器，可拦截 `DROP TABLE`、`ALTER TABLE` 等语句。配置前请评估业务影响，避免误过滤关键结构变更。

### Q4: 配置 DB2 源端时，需要哪些特定的数据库权限？
**A**: 需具备读取事务日志和系统目录的权限。通常包括 `SYSADM`、`SYSCTRL` 或 `SYSMAINT` 等。具体 `GRANT` 语句请参照官方技术资料，不同 DB2 版本权限要求可能略有差异。

### Q5: KFS 配置文件默认在哪里？如何确认配置生效？
**A**: 默认路径为 `($HOME/flysync.ini)`。启动服务后，检查日志文件，确认无报错且能看到“解析阶段”和“存储阶段”启动成功的日志信息。

## 5. 最佳实践建议

建立规范的 DDL 变更流程。在 DB2 源端进行任何表结构变更（DDL）前，**必须先暂停 KFS 同步链路**。变更完成后，确认目标端结构状态，再恢复同步。这是避免 `1065/12306` 列不匹配错误最稳妥的方法。

定期备份 `flysync.ini` 及工作流配置文件，以便在配置错误时快速回滚。

针对 `binlog-to-q` 和 `q-to-kufl` 两个阶段的队列长度设置监控告警，及时发现解析延迟或处理瓶颈。

---
*本文档基于 KFS V2R2 及以上版本编写。具体 DB2 版本兼容性矩阵及详细参数说明，请查阅电科金仓官方最新发布的白皮书。*
