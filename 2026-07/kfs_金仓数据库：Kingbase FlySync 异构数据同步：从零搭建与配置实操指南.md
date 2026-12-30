# 金仓数据库：Kingbase FlySync 异构数据同步：从零搭建与配置实操指南

结合金仓数据库的落地实践，本文对核心概念、操作步骤与验证方法进行了系统整理。

![金仓 KFS 异构数据实时同步软件架构图，展示源端数据库、KFS 同步服务与目标端数据库之间的实时数据流向](http://192.168.0.139:8001/images/2f4be45ba784.png)

本文旨在指导 DBA 与运维工程师从零搭建基于**电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）**的实时数据同步链路。KFS 是一款基于物理日志解析技术的异构数据同步工具，核心对标业界主流实时同步方案，支持 Oracle、MySQL、KingbaseES 之间的实时增量同步与不停机迁移。

**适用环境**：
- 源端/目标端数据库：KingbaseES V8/V9、Oracle 11g/19c、MySQL 5.7/8.0
- 操作系统：主流 Linux 发行版（CentOS 7/8, Ubuntu 20.04+）
- 网络：源库与 KFS 服务端、KFS 服务端与目标库之间网络互通

---

## 1. 环境准备与前置检查

在部署 KFS 之前，必须确保源端数据库满足日志捕获条件。KFS 通过解析数据库物理日志实现增量捕获，数据库配置是同步成功的基础。

### 1.1 KingbaseES 数据库配置（V8/V9）
**操作目标**：开启归档日志与 LogMiner 功能，确保 KFS 能解析日志。
**预期结果**：数据库处于归档模式，LogMiner 功能已启用。

```sql
-- 1. 设置归档路径 (请根据实际磁盘规划修改路径)
ALTER SYSTEM SET log_archive_dest = '/data/kfs_archive';

-- 2. 开启归档模式 (需重启数据库生效，建议维护窗口操作)
ALTER SYSTEM SET log_archive_start = on;

-- 3. 开启 LogMiner 支持 (KFS 解析日志的关键)
ALTER SYSTEM SET enable_llogminer = on;

-- 4. 设置归档保留策略 (防止磁盘爆满)
ALTER SYSTEM SET log_archive_keep = 24; -- 保留24小时

-- 5. 重启数据库使配置生效
-- 注意：生产环境请评估重启影响
```

**验证方法**：
执行 `SELECT * FROM sys_archivelog_status;` 查看归档状态是否为 `ON`，并检查 `/data/kfs_archive` 目录是否有归档日志生成。

### 1.2 Oracle 与 MySQL 配置
- **Oracle**：开启归档模式 (`archive_log_dest`) 并开启补充日志 (`supplemental_log`)。
- **MySQL**：开启 Binlog 并设置 `binlog_format=ROW`，确保 `server_id` 唯一。

### 1.3 系统资源检查
确保 KFS 部署服务器具备足够的 CPU 和内存资源。建议 KFS 服务端与数据库分离部署，避免资源争抢。

---

## 2. KFS 安装部署实操

KFS 支持两种部署模式：集中部署（KFS 与数据库同机）和分离部署（KFS 独立部署）。**生产环境强烈建议采用分离部署**，以保证同步服务的独立性与高可用。

### 2.1 解压与初始化
**操作目标**：完成 KFS 软件安装与环境初始化。
**预期结果**：目录结构完整，服务可启动。

```bash
# 1. 创建安装目录
mkdir -p /opt/kfs
cd /opt/kfs

# 2. 解压安装包 (假设文件名为 kfs_v2r2_linux.tar.gz)
tar -zxvf kfs_v2r2_linux.tar.gz

# 3. 初始化配置目录
./kfs_init.sh --init

# 4. 启动 KFS 服务
./kfs_start.sh
```

**验证方法**：
执行 `ps -ef | grep kfs`，应看到 `kfs_server` 和 `kfs_agent` 等相关进程。执行 `./kfs_status.sh` 应显示服务状态为 `RUNNING`。

💡 **建议**：在分离部署模式下，确保 KFS 服务端与源/目标数据库之间的网络延迟低于 10ms，以保证同步实时性。

---

## 3. 同步链路配置指南

KFS 通过配置文件定义源端、目标端及同步规则。配置过程需严格区分 KFS 自身配置与数据库端配置。

### 3.1 定义源端与目标端
在 KFS 管理界面或配置文件中，分别添加源库和目标库的连接信息。

```xml
<!-- 示例：配置源端 KingbaseES -->
<Source id="src_kes_v9" type="kingbase">
    <host>192.168.1.100</host>
    <port>54321</port>
    <database>TESTDB</database>
    <user>sync_user</user>
    <password>***</password>
    <log_type>physical</log_type>
</Source>

<!-- 示例：配置目标端 Oracle -->
<Target id="tgt_oracle" type="oracle">
    <host>192.168.1.200</host>
    <port>1521</port>
    <database>ORCL</database>
    <user>sync_user</user>
    <password>***</password>
</Target>
```

### 3.2 配置同步规则
定义需要同步的表及同步策略（全量 + 增量）。

```xml
<SyncTask id="task_001" source="src_kes_v9" target="tgt_oracle">
    <!-- 全量同步策略 -->
    <FullSync>
        <tables>*</tables>
        <parallel>4</parallel> <!-- 并行度 -->
    </FullSync>

    <!-- 增量同步策略 -->
    <Incremental>
        <tables>
            <table name="T_USER">
                <columns>*</columns>
            </table>
        </tables>
        <start_time>2023-10-27 10:00:00</start_time>
    </Incremental>
</SyncTask>
```

### 3.3 特殊类型处理：KESGIS 几何数据
若涉及 KESGIS 几何类型（point, line, lseg, box, path, polygon, circle）的同步，KFS 已内置支持。
**操作**：在目标端数据库确保已安装对应的 GIS 扩展（如 `postgis` 或 KES 内置 GIS 模块），并在同步规则中显式指定包含 GIS 字段的表。

```xml
<!-- 确保 GIS 类型字段被包含 -->
<table name="T_GEO_DATA">
    <columns>*</columns> <!-- * 号会自动包含 GIS 类型 -->
</table>
```

**验证方法**：在源端插入一条包含几何类型的记录，观察 KFS 日志中是否有 `GIS_TYPE_CONVERT` 相关提示，并检查目标端数据是否完整。

### 3.4 启动同步任务
```bash
# 提交配置并启动任务
./kfs_admin.sh --submit task_001
./kfs_admin.sh --start task_001
```

---

## 4. 验证测试与监控

配置完成后，需进行严格的数据一致性验证。

### 4.1 数据一致性验证
**操作步骤**：
1. 在源端执行 `INSERT INTO T_USER VALUES (1, 'test');`
2. 等待 5-10 秒（视网络与负载而定）。
3. 在目标端执行 `SELECT * FROM T_USER WHERE id = 1;`

**预期结果**：目标端应实时出现新插入的记录，且字段值完全一致。

### 4.2 延迟监控
通过 KFS 管理界面查看 `Lag Time`（延迟时间）。
- **正常范围**：通常应小于 1 秒。
- **异常处理**：若延迟超过 30 秒，需检查源端日志解析是否受阻或网络拥塞。

### 4.3 故障注入测试
模拟网络中断或数据库重启，验证 KFS 的断点续传能力。
**操作**：重启源端数据库或切断 KFS 与源库的网络连接 1 分钟后恢复。
**预期结果**：KFS 自动重连，并从断点位置继续同步，无数据丢失。

---

## 5. 常见问题与快速排查

**Q1: KFS 与 Oracle GoldenGate (OGG) 在功能上最大的区别是什么？**
A: KFS 同样基于物理日志解析，支持异构同步。主要区别在于 KFS 针对 KingbaseES 数据库进行了深度优化，在 KES 与 KES、KES 与 Oracle/MySQL 的异构场景下具有更好的兼容性与配置简便性。具体功能细节建议参考官方技术资料。

**Q2: 配置 KES V8/V9 时，开启归档和 LogMiner 报错怎么办？**
A: 请确认参数名是否适配当前版本。V8/V9 版本已全面优化日志解析机制，请查阅 KES V8/V9 官方文档中的参数列表，确保配置与当前版本完全匹配。同时检查数据库是否已处于归档模式。

**Q3: 同步过程中遇到 KESGIS 几何类型报错怎么办？**
A: 检查目标端数据库是否已安装并启用了 GIS 扩展。若源端为 MySQL 目标端为 KES，需确认 KES 端是否支持 MySQL 的几何类型映射。KFS 支持 KESGIS V8R6 的几何类型同步，请确保两端类型定义一致。

**Q4: 全量同步阶段进度条卡住不动，如何排查？**
A: 1. 检查源端是否有大事务未提交；2. 检查目标端是否有锁表或主键冲突；3. 查看 KFS 日志文件（通常位于 `/opt/kfs/logs`），搜索 `ERROR` 或 `WARNING` 关键字；4. 确认网络带宽是否充足。

**Q5: KFS 支持哪些数据库版本组合？**
A: KFS 支持 Oracle、MySQL、KingbaseES 之间的多种组合。具体版本兼容性矩阵（如 Oracle 11g/19c 对应关系）需查阅最新版官方支持文档。建议在实际部署前，参考官方兼容性列表进行确认。

---

## 6. 最佳实践与运维建议

💡 **建议**：
1.  **高可用架构**：生产环境建议部署双机热备的 KFS 集群，避免单点故障导致同步中断。
2.  **监控告警**：将 KFS 的延迟、错误率指标接入统一监控平台（如 Prometheus+Grafana），设置阈值告警。
3.  **定期备份**：KFS 配置文件与日志是运维关键资产，建议定期备份 `/opt/kfs` 目录。
4.  **权限最小化**：为 KFS 同步账号仅授予必要的 `SELECT` 和 `ARCHIVELOG` 权限，避免使用 `SYSDBA` 等超级管理员账号。

通过遵循上述步骤，您可以快速搭建稳定可靠的异构数据同步链路，实现业务系统的平滑迁移与实时数据共享。如需了解更详细的部署流程，可参考 **金仓 KFS 部署实战：从环境准备到迁移上线的关键步骤与问题解答**。
