# 金仓数据库：KingbaseES Vacuum 机制实战案例：生产环境表膨胀排查与自动清理调优指南

在信创与数据库国产化替代持续推进的背景下，金仓数据库在核心系统中的应用日益广泛，本文对此展开说明。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


在生产环境中，DBA 经常遇到表空间异常增长、查询性能随时间逐渐下降的现象。这通常是由 KingbaseES 的 MVCC（多版本并发控制）机制导致的“表膨胀”问题。由于 MVCC 特性，更新和删除操作并不会立即物理删除数据，而是标记为“死元组”（Dead Tuple）。如果 Vacuum 进程未能及时清理这些死元组，不仅会浪费磁盘空间，还会导致索引膨胀，进而影响查询优化器的成本估算和执行效率。

通过本文的实战操作，你将掌握从识别表膨胀现象、定位膨胀根源到调整 Autovacuum 参数的完整排查与调优流程。你需要具备 KingbaseES V9 数据库的基本运维权限，并了解基础的 SQL 查询能力。完成本指南后，你将能够建立一套自动化的表健康监控与清理机制，确保数据库在长期运行后依然保持高效的查询性能和合理的存储占用。

## 第一部分：前置条件

在执行表膨胀排查与调优之前，请确保你的环境满足以下条件：

1.  **环境准备**：
    *   部署了 **KingbaseES V9** 实例，且 `autovacuum` 参数已开启（默认通常为开启状态）。
    *   拥有目标数据库具备相应系统视图访问及维护权限的用户账号。
    *   服务器操作系统为 Linux，并具备查看系统资源（如磁盘 IO、CPU）的权限以进行辅助分析，但这部分主要用于辅助分析，核心操作在数据库内部完成。

2.  **权限要求**：
    *   你需要能够执行 `VACUUM` 相关命令。
    *   你需要能够修改 `kingbase.conf` 配置文件并重启服务（针对全局参数调优），或者在会话级别修改参数（针对临时调优）。

3.  **准备工作**：
    *   确保已安装金仓数据库客户端工具（如 KStudio 或 psql），以便执行 SQL 命令。
    *   准备一张存在高频更新或删除操作的大表作为测试对象，或者直接从生产环境中选取一张疑似膨胀的表。

## 第二部分：操作步骤

### 步骤 1：识别膨胀表

首先，我们需要通过系统视图找到膨胀最严重的表。KingbaseES 提供了 `sys_tables` 和 `sys_stat_user_tables` 视图来存储表的统计信息。

执行以下 SQL 查询，查看表中死元组（dead tuples）数量最多的前 10 张表：

```sql
SELECT
    schemaname,
    relname AS table_name,
    n_live_tup AS live_tuples,
    n_dead_tup AS dead_tuples,
    last_vacuum,
    last_autovacuum,
    vacuum_count,
    autovacuum_count
FROM sys_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 10;
```

**预期结果**：
你将得到一个列表，其中 `n_dead_tup` 字段数值巨大的表即为潜在的膨胀表。如果 `n_dead_tup` 远大于 `n_live_tup`，或者 `last_autovacuum` 时间久远，说明自动清理进程未能及时工作。

### 步骤 2：分析膨胀原因

找到膨胀表后，需要分析为什么 Autovacuum 没有及时清理。常见原因包括：
1.  **负载过高**：Autovacuum 进程被高优先级业务查询阻塞。
2.  **阈值设置不当**：默认的 `autovacuum_vacuum_threshold` 和 `autovacuum_vacuum_scale_factor` 对于高频更新的小表可能不够灵敏。
3.  **长时间运行的事务**：未提交的事务会阻止 Vacuum 清理死元组，因为旧版本数据可能对未提交事务可见。

检查是否存在长时间运行的事务：

```sql
SELECT pid, now() - xact_start AS duration, query
FROM sys_stat_activity
WHERE state != 'idle'
AND xact_start < now() - interval '10 minutes'
ORDER BY duration DESC;
```

**预期结果**：
如果查询返回了长时间运行的 `query`，这些事务就是导致 Vacuum 滞后的主要原因。你需要记录这些 `pid`，以便后续处理。

### 步骤 3：手动触发 Vacuum 清理

对于已经明显膨胀且影响性能的表，建议先手动执行一次 Vacuum 以释放空间并更新统计信息。

针对特定表执行：

```sql
-- 仅清理死元组，不冻结事务ID，速度较快
VACUUM VERBOSE public.your_large_table;

-- 如果需要彻底回收空间并冻结事务ID（耗时较长，建议低峰期执行）
VACUUM FULL VERBOSE public.your_large_table;
```

**预期结果**：
执行 `VACUUM` 后，再次运行步骤 1 的查询，`n_dead_tup` 应显著减少。`VACUUM FULL` 会重建表文件，显著减少磁盘占用，但会持有排他锁，期间表不可写入。

### 步骤 4：调整 Autovacuum 参数

为了预防未来再次发生严重膨胀，你需要根据表的负载情况调整 Autovacuum 参数。

1.  **查看当前参数**：
    ```sql
    SHOW autovacuum_vacuum_threshold;
    SHOW autovacuum_vacuum_scale_factor;
    ```

2.  **全局调优（可选）**：
    如果普遍存在膨胀，可修改 `kingbase.conf` 中的 `autovacuum_vacuum_scale_factor` 为更小值（如 0.05），并增加 `autovacuum_max_workers` 以并行处理更多表。

**预期结果**：
参数调整后，Autovacuum 进程会更积极地监控该表。下次自动清理周期到来时，死元组会在达到新阈值时被及时清理。

## 第三部分：验证方法

操作完成后，通过以下方法验证调优效果：

1.  **监控死元组趋势**：
    在接下来的一周或几天内，定期（如每天）执行步骤 1 中的查询，绘制 `n_dead_tup` 的变化曲线。理想情况下，死元组数量应维持在较低水平，不会呈现持续线性增长。

2.  **检查 Autovacuum 日志**：
    查看 KingbaseES 的数据日志文件（通常在 `data/log` 目录下），搜索 `autovacuum` 关键字。确认针对目标表的 Vacuum 任务是否按计划执行，以及执行耗时是否合理。

    ```bash
    # 查看数据库日志目录下的日志文件，搜索 autovacuum 相关记录
    grep -i "autovacuum" $KINGBASE_DATA/log/*.log | grep your_large_table
    ```

3.  **性能回归测试**：
    如果之前存在因索引膨胀导致的查询慢问题，重新执行之前的慢查询，观察执行计划（使用 `EXPLAIN ANALYZE`）和响应时间是否恢复正常。

## 第四部分：注意事项

> **⚠️ 关键注意事项：**
>
> 1.  **VACUUM FULL 的风险**：`VACUUM FULL` 会重建整个表并获取 `AccessExclusiveLock`，在此期间表完全不可写入。在生产环境中，除非维护窗口允许，否则尽量避免使用 `VACUUM FULL`，优先使用普通 `VACUUM` 或 `pg_repack` 工具（如有授权）来在线重组表。
> 2.  **长事务阻塞**：在执行 `VACUUM` 之前，务必排查并终止长时间运行的未提交事务。否则，Vacuum 进程会因为无法确定哪些死元组对长事务可见而停滞不前，导致 Vacuum 失败或无效。
> 3.  **统计信息同步**：Vacuum 后，建议手动执行 `ANALYZE` 以确保优化器获取最新的表统计信息，从而生成更优的执行计划。KingbaseES 的 Autovacuum 通常会自动触发 Analyze，但在手动 Vacuum 后，建议显式执行一次以加速优化器适应。
> 4.  **资源竞争**：在低配服务器上，过多的 Autovacuum 进程可能会占用大量 CPU 和 IO。请合理设置 `autovacuum_max_workers` 和 `autovacuum_work_mem`，避免与业务查询争抢资源。

## 结语

表膨胀是 KingbaseES 等基于 MVCC 机制数据库的常见运维挑战。通过定期监控死元组数量、及时手动干预严重膨胀的表，以及根据业务负载精细化调整 Autovacuum 参数，你可以有效维持数据库的健康状态。

操作完成后，建议你将上述排查步骤脚本化，集成到日常的监控告警系统中。当 `n_dead_tup` 超过设定阈值时自动触发告警，实现从“被动救火”到“主动预防”的转变。后续，你可以进一步探索 KingbaseES 的高可用集群搭建、复杂查询性能调优及故障自动处理等内容，全面提升数据库运维水平。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准
