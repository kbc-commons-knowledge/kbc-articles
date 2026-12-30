# 金仓数据库 maintenance_work_mem 配置指南：生产环境调优实战

金仓数据库在实际业务中如何落地？本文结合具体场景，整理了关键逻辑、实施步骤与参考建议。

![文章示意图](http://192.168.0.139:8001/images/31fa5df13920.png)


在生产环境中，数据库的维护性操作（如 VACUUM、CREATE INDEX、ALTER TABLE ADD FOREIGN KEY 等）对系统资源的消耗往往被低估。`maintenance_work_mem` 是电科金仓（原人大金仓）KingbaseES 中控制这些后台维护任务内存使用的关键参数。若配置过低，维护任务执行缓慢，可能导致表锁竞争加剧或 WAL 日志激增；若配置过高，虽然单次任务执行更快，但可能占用过多内存，挤压前台业务查询（如 `work_mem`）的资源，甚至引发 OOM（内存溢出）。

本指南旨在帮助 DBA 和运维人员精准定位 `maintenance_work_mem` 的最佳实践值。你将了解如何根据服务器物理内存、业务类型（OLTP 或 OLAP）以及并发维护场景，计算出合理的配置值，并通过实际命令验证调优效果，确保数据库在长时间运行后依然保持高性能和稳定性。

## 前置条件

在开始配置之前，请确保你的环境满足以下要求：

1.  **环境准备**：
    *   运行 KingbaseES V8 或 V9 版本的数据库实例。
    *   服务器具备足够的物理内存（建议至少 16GB 以上，以便观察不同配置下的差异）。
    *   已安装并启动 KingbaseES 服务。
2.  **权限要求**：
    *   你需要拥有 `sysdba` 或具有 `SYS_SUPERUSER` 角色的账号权限，因为修改全局配置参数需要高权限。
    *   拥有对 `kingbase.conf` 文件的写权限（若通过文件修改）。
3.  **数据备份**：
    *   在生产环境操作前，务必备份当前的 `kingbase.conf` 配置文件及重要业务数据，以防配置错误导致服务不可用。
4.  **监控工具**：
    *   建议开启 `sys_log_min_duration_statement` 以记录慢查询和维护操作耗时。
    *   准备 `pg_stat_activity` 和 `pg_stat_progress_create_index` 等视图用于监控维护进度。

## 操作步骤

### 第一步：评估当前内存资源与业务负载

在调整参数前，必须明确服务器的总内存大小和业务类型。不同类型的业务对内存的敏感度不同。

1.  登录数据库，查询当前系统内存总量。在操作系统层面，可以使用 `free -h` 命令查看。
2.  登录数据库，查询当前的 `maintenance_work_mem` 设置值。

```sql
-- 查看当前 maintenance_work_mem 的值
SHOW maintenance_work_mem;
```

**预期结果**：
默认值通常为 `64MB`。如果你的服务器内存较大（如 64GB+），默认值显然偏低。

### 第二步：根据业务模型计算建议值

电科金仓 KingbaseES 建议值参考如下（基于物理内存 `mem`）：

| 业务模型 | 建议值 | 说明 |
| :--- | :--- | :--- |
| OLTP | `mem / 16` | 在线交易处理，并发高，需预留内存给前台查询 |
| OLAP | `mem / 8` | 在线分析处理，查询复杂，维护操作频繁 |
| Mixed | `mem / 16` | 混合负载，保守配置 |
| Desktop | `mem / 16` | 桌面级应用 |

**计算公式**：
假设服务器物理内存为 64GB，若为 OLTP 业务，建议值 = 64GB / 16 = 4GB。若为 OLAP 业务，建议值 = 64GB / 8 = 8GB。

> **注意**：`maintenance_work_mem` 控制的是单个维护操作的最大内存。由于在同一时刻，一个数据库会话中通常只有一个维护操作在执行（如同时只能建一个索引），因此可以设置得比 `work_mem` 大很多。但是，如果启用了自动清理（Autovacuum），且 `autovacuum_max_workers` 大于 1，则多个 vacuum 进程可能并发执行，此时需小心不要耗尽内存。

### 第三步：修改 kingbase.conf 配置文件

1.  找到 KingbaseES 的配置文件 `kingbase.conf`，通常位于数据目录 `data/` 下。
2.  使用文本编辑器（如 `vi` 或 `vim`）打开文件。
3.  搜索 `maintenance_work_mem`，将其修改为计算出的建议值。

```ini
# 修改示例：假设物理内存为 64GB，OLTP 业务
# 单位可以是 MB, GB, kB 等
maintenance_work_mem = '4GB'
```

**预期结果**：
配置文件已保存，但数据库尚未重新加载该配置。

### 第四步：动态加载配置

无需重启数据库服务即可生效（除非涉及共享内存段的重分配，但 `maintenance_work_mem` 属于运行时参数）。

```sql
-- 方法一：使用 SQL 命令动态加载（推荐，无需重启）
SELECT pg_reload_conf();
```

或者在命令行中使用 `sys_ctl` 工具：

```bash
# 在操作系统命令行执行
sys_ctl reload -D /path/to/data_directory
```

**预期结果**：
配置立即生效。你可以再次执行 `SHOW maintenance_work_mem;` 确认值已变更。

### 第五步：针对 Autovacuum 的特殊优化

如果 `autovacuum_max_workers` 设置为较高值（如 4 或更高），多个 vacuum 进程会并发抢占 `maintenance_work_mem` 的资源。为了防止内存压力过大，建议单独设置 `autovacuum_work_mem`。

```sql
-- 查看自动清理工作进程数
SHOW autovacuum_max_workers;

-- 如果 autovacuum_max_workers > 1，建议单独设置 autovacuum_work_mem
-- 例如，如果 maintenance_work_mem 是 4GB，有 4 个 worker，
-- 建议将 autovacuum_work_mem 设置为 512MB - 1GB，确保总内存可控
SET autovacuum_work_mem = '1GB';
```

**预期结果**：
自动清理进程将使用独立的内存限制，避免与其他维护操作或前台业务争抢内存。

## 验证方法

配置完成后，你需要验证调优是否带来了性能提升，且未引发内存问题。

### 1. 验证参数生效

```sql
-- 确认当前会话及全局设置
SHOW maintenance_work_mem;
SHOW autovacuum_work_mem;
```

### 2. 监控维护操作性能

创建一个测试表，并插入大量数据，然后观察建索引或清理表的耗时。

```sql
-- 创建测试表
CREATE TABLE test_maintenance (id int, data text);

-- 插入百万级数据
INSERT INTO test_maintenance 
SELECT generate_series(1, 1000000), md5(random()::text);

-- 记录建索引时间
BEGIN;
CREATE INDEX idx_test_maintenance_id ON test_maintenance(id);
COMMIT;
```

**验证指标**：
*   对比调优前后的建索引耗时。在 `maintenance_work_mem` 较低时，建索引可能需要多次读取磁盘并合并，耗时较长；调优后，内存中缓存更多页面，合并速度加快，耗时应显著降低。
*   通过 `pg_stat_progress_create_index` 视图监控进度。

### 3. 监控内存使用

使用操作系统工具（如 `top` 或 `htop`）观察 KingbaseES 进程（`kingbase` 或 `ksmwd` 等）的内存占用。

**预期结果**：
*   在执行维护操作期间，进程内存占用会上升，但不应超过物理内存的合理比例（通常建议数据库总内存占用不超过物理内存的 70%-80%）。
*   没有频繁的 Swap 交换现象。

## 注意事项

1.  **并发维护风险**：
    *   `maintenance_work_mem` 是每个维护操作的内存上限。如果同时执行多个维护操作（如并行建索引，虽 KingbaseES 默认不支持并行建索引，但 VACUUM 和 ANALYZE 可能并发），总内存消耗 = 操作数 × `maintenance_work_mem`。
    *   **坑点**：不要盲目将 `maintenance_work_mem` 设置为接近物理内存的值，这会导致前台查询因缺乏 `work_mem` 而使用磁盘临时文件，性能反而下降。

2.  **Autovacuum 的内存隔离**：
    *   如果 `autovacuum_max_workers` 大于 1，务必设置 `autovacuum_work_mem`。否则，所有 vacuum 进程都会尝试使用 `maintenance_work_mem` 指定的内存，极易导致 OOM。
    *   建议 `autovacuum_work_mem` 设置为 `maintenance_work_mem` 的 1/4 到 1/2，具体取决于 worker 数量。

3.  **重启生效场景**：
    *   虽然 `maintenance_work_mem` 是运行时参数，但如果修改了 `shared_buffers` 等影响共享内存段大小的参数，则需要重启数据库。`maintenance_work_mem` 本身不需要重启，但建议在生产环境变更时，选择业务低峰期进行。

4.  **单位规范**：
    *   在 `kingbase.conf` 中，可以使用 `MB`、`GB`、`kB` 等单位。建议统一使用 `MB` 或 `GB`，避免混淆。例如 `4096MB` 等同于 `4GB`。

5.  **监控告警**：
    *   建议配置监控系统，当数据库进程内存使用率超过阈值（如 85%）时发出告警，以便及时调整 `maintenance_work_mem` 或 `work_mem`。

## 结语

配置 `maintenance_work_mem` 是 KingbaseES 生产环境调优中投入产出比极高的操作之一。通过合理的内存分配，你可以显著加速 VACUUM、索引重建等维护操作，减少表膨胀，提升整体数据库性能。

操作完成后，建议你：
1.  观察接下来一周的数据库性能指标，特别是维护操作的耗时。
2.  结合 `pg_stat_activity` 监控是否有因内存不足导致的临时文件使用激增。
3.  如果业务负载发生显著变化（如从 OLTP 转为 OLAP），请重新评估并调整该参数。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准
