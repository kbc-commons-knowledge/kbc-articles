# 金仓数据库：从零配置KFS PostgreSQL源端：解析xlog实现增量同步实操指南

本文以金仓数据库为背景，围绕常见业务场景梳理技术思路、实施路径与注意事项。

![KFS PostgreSQL 源端增量同步配置架构图](http://192.168.0.139:8001/images/147e4fb25900.png)

本文档旨在指导已采购**电科金仓异构数据同步软件Kingbase FlySync（简称KFS）**的DBA和运维工程师，完成将 **PostgreSQL** 单机作为源端进行实时数据同步的部署与配置。通过本指南，您将掌握基于 **xlog**（WAL日志）解析的增量同步链路搭建方法，包括数据库参数调优、KFS 组件安装、核心配置及验证步骤。

**适用环境**：
- 源端：PostgreSQL 单机数据库。
- 同步工具：电科金仓异构数据同步软件Kingbase FlySync（KFS）。
- 目标端：支持 KFS 同步的数据库（如 KES V8/V9 或其他兼容数据库）。
- 操作系统：CentOS 7/8, Ubuntu 20.04+ 等主流 Linux 发行版。

## 1. 操作目标与环境准备

### 1.1 前置检查
在开始配置前，请确保网络环境满足 KFS 运行所需的端口要求。KFS 组件涉及远程管理、监控及数据传输，需确保以下端口在源端、管控端及目标端之间互通：
- **11000, 11001**：FlySync 远程管理与监控端口。
- **3112**：KUFL 数据传输接口端口。
- **8089, 8090, 8091**：管控平台访问接口端口。

> 💡 建议：在部署前，使用 `telnet` 或 `nc` 命令测试各节点间端口连通性，避免因防火墙策略导致同步链路无法建立。

### 1.2 版本兼容性确认
KFS 支持基于 PostgreSQL 作为源端的数据同步，通过解析 PostgreSQL 的 xlog 实现增量数据同步。具体支持的 PostgreSQL 版本号及 KFS 版本对应关系，请查阅官方技术资料中的兼容性列表。不同版本的 KFS 对 PG 版本的支持可能存在差异，请务必以实际采购版本对应的官方文档为准。

## 2. PostgreSQL 源端数据库配置

KFS 解析 xlog 需要 PostgreSQL 数据库开启逻辑复制模式。此步骤是增量同步能否成功的关键。

### 2.1 修改 `postgresql.conf` 参数
登录 PostgreSQL 源端数据库，修改配置文件以开启逻辑复制支持。

```bash
# 1. 进入数据目录
cd $PGDATA

# 2. 编辑配置文件
vim postgresql.conf

# 3. 修改或添加以下关键参数
# 必须设置为 logical 以支持 xlog 解析
wal_level = logical

# 调整最大复制连接数和槽位，根据同步并发量调整
max_wal_senders = 10
max_replication_slots = 10

# 4. 保存退出
:wq
```

**预期结果**：配置文件修改完成。

**验证方法**：
重启 PostgreSQL 服务后，执行以下 SQL 命令确认参数生效：
```sql
SHOW wal_level;
```
**输出应显示**：`logical`。

> 💡 建议：修改 `wal_level` 参数通常要求重启数据库服务，建议在业务低峰期操作。

### 2.2 配置 `pg_hba.conf` 与创建用户
KFS 采集组件需要连接 PostgreSQL 源端读取日志，需创建专用用户并配置访问权限。

**安全提示**：源端同步用户仅需授予 `REPLICATION` 权限，符合最小权限原则，可有效降低安全风险。

```sql
-- 1. 登录 PostgreSQL 源端
psql -U postgres -d postgres

-- 2. 创建同步专用用户（替换为实际密码）
CREATE USER flysync_user WITH REPLICATION LOGIN PASSWORD 'StrongPassword123!';

-- 3. 配置 pg_hba.conf 允许 KFS 采集节点 IP 连接
-- 编辑文件：$PGDATA/pg_hba.conf
-- 添加如下规则（假设 KFS 采集节点 IP 为 192.168.0.100）
# TYPE  DATABASE        USER            ADDRESS                 METHOD
host    replication     flysync_user    192.168.0.100/32        md5

-- 4. 重载配置生效
SELECT pg_reload_conf();
```

**预期结果**：用户创建成功，且 `pg_hba.conf` 中已添加对应 IP 的复制连接规则。

**验证方法**：
在 KFS 采集节点上尝试连接源端：
```bash
psql -h <源端IP> -U flysync_user -d postgres -c "SELECT 1;"
```
若连接成功，说明网络及认证配置无误。

## 3. KFS 源端组件安装与部署

KFS 提供两种部署方式：命令行手动部署和 GUI 向导部署。对于快速验证或标准场景，强烈推荐使用向导部署。

### 3.1 安装模式选择
- **向导部署（推荐）**：通过图形化界面引导，将复杂的拓扑部署规范为线性操作路径，可将部署时间显著缩短，减少人为配置错误。
- **命令行部署**：适合无图形界面环境或需要集成到自动化脚本的场景。

### 3.2 安装步骤与验证
以命令行部署为例（向导部署逻辑类似，由界面引导）：

```bash
# 1. 解压安装包
tar -zxvf KFS_Linux.tar.gz -C /opt/kfs

# 2. 进入安装目录
cd /opt/kfs

# 3. 执行安装脚本（具体脚本名请参考官方安装手册）
./install.sh

# 4. 按照提示输入安装路径、数据库连接信息及端口配置
# 注意：此处需填写源端 PostgreSQL 的连接信息
```

**预期结果**：安装脚本执行完毕，KFS 源端采集组件安装成功。

**验证方法**：
1. **检查进程**：
   ```bash
   ps -ef | grep flysync
   ```
   应看到多个 `flysync` 相关进程运行。
2. **检查端口监听**：
   ```bash
   netstat -tlnp | grep -E '11000|11001|3112'
   ```
   应看到对应端口处于 `LISTEN` 状态。
3. **检查日志**：
   ```bash
   tail -f /opt/kfs/log/flysync.log
   ```
   观察日志输出，预期无 `Connection refused` 或 `Authentication failed` 等严重错误。
   > 注：若日志中出现 `WARN>> flysync_2>>ntpd is not running.`，此为低风险提示，表示 NTP 服务未运行，不影响同步功能，可忽略或后续安装时间同步服务消除。

## 4. 核心配置文件详解 (flysync.ini)

KFS 源端的核心配置存储在 `flysync.ini` 文件中。修改此文件需严格遵循官方文档规范。

### 4.1 配置文件位置与关键参数
配置文件通常位于 `$KFS_HOME/conf/flysync.ini`。

```ini
# 示例配置结构（具体参数名请以实际版本手册为准）
[source]
source_type = postgresql
host = <源端PostgreSQL_IP>
port = 5432
database = <需要同步的数据库名>
user = flysync_user
password = <用户密码>
# xlog_path 通常自动探测，无需手动指定，除非环境特殊

[monitor]
# 监控端口配置
```

**重要提示**：修改配置文件后，**必须**重启 KFS 服务才能使配置生效。

### 4.2 版本适配性
不同版本的 KFS 可能在配置参数名称或默认值上存在差异。请务必核对您实际采购的 KFS 版本对应的配置手册，确保参数准确无误。

## 5. 验证测试与链路监控

配置完成后，需通过管控台和工具验证同步链路是否健康。

### 5.1 基础安装验证
登录 KFS 管控平台（通常通过浏览器访问 `
- 在“源端节点”列表中，确认 PostgreSQL 源端状态显示为“正常”或“在线”。
- 检查日志模块，确认无连接拒绝或认证失败的报错。

### 5.2 同步链路验证
1. **数据写入测试**：
   在 PostgreSQL 源端数据库执行插入或更新操作：
   ```sql
   INSERT INTO test_table (id, name) VALUES (1, 'test_data');
   ```
2. **目标端检查**：
   在目标端数据库查询 `test_table`，确认数据已实时同步。
3. **数据一致性比对**：
   若需进行全量数据一致性校验，可使用 KFS 提供的命令行比对工具。

   **操作路径**：
   - 命令路径：`/console/bin/cmdcompare`
   - 配置文件路径：`/console/conf/table.properties`

   **使用场景**：
   - 该工具适用于静态数据比对阶段或无增量数据同步的场景。
   - 推荐在初始化阶段或定期维护时进行数据一致性校验。

   **预期结果**：比对工具执行后，输出显示“数据一致”或“无差异表”。

## 6. 常见问题与解决方案 (FAQ)

**Q1: KFS 解析 PostgreSQL xlog 时，源端数据库的 `wal_level` 必须配置为什么值？**
A: 必须配置为 `logical`。若为 `replica` 或 `minimal`，KFS 将无法解析逻辑变更日志，导致同步失败。

**Q2: 在 PostgreSQL 源端创建 KFS 同步用户时，需要赋予 `SUPERUSER` 权限吗？**
A: 不需要。源端用户仅需 `REPLICATION` 权限。赋予 `SUPERUSER` 权限不符合安全最佳实践，且非必需。

**Q3: KFS 源端组件安装后，需要开放哪些关键端口给管控平台或目标端？**
A: 需开放 11000、11001（管理与监控）、3112（KUFL 传输）以及管控平台访问端口（8089-8091）。

**Q4: 使用 `cmdcompare` 进行数据比对时，有哪些主要的限制条件需要注意？**
A: 该工具适用于静态数据比对场景，建议在无增量数据同步的阶段使用，以确保比对结果的准确性。

**Q5: 如果 KFS 日志中频繁出现 `ntpd is not running` 警告，是否会影响数据同步功能？**
A: 不会。这是低风险提示，仅表示时间同步服务未运行。建议安装 `chrony` 或 `ntpdate` 服务以消除警告，但即使不安装，数据同步功能依然正常。

## 7. 最佳实践建议

- **安全加固**：源端同步用户仅授予 `REPLICATION` 权限，严禁随意授予 `SUPERUSER` 权限。
- **性能优化**：若源端 PostgreSQL 负载较高，建议适当调整 `max_wal_senders` 和 `max_replication_slots`，避免资源争抢，并定期监控 WAL 磁盘空间使用率。
- **运维规范**：建议定期使用 `cmdcompare` 进行数据一致性校验，确保同步链路长期稳定。
- **版本管理**：严格记录 KFS 与 PostgreSQL 的版本组合，在进行任何升级操作前，务必查阅官方技术资料中的兼容性列表。

通过以上步骤，您已成功完成 PostgreSQL 源端到 KFS 的增量同步配置。后续可继续配置目标端及同步任务，实现全链路数据流转。若在实际操作中遇到**金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答**中提到的复杂场景，可参考相关案例进行排查。此外，若发现同步链路出现卡顿，可参考**KFS 同步卡顿故障分析：长事务导致 oldestLsn 过旧问题全解**进行深度诊断。
