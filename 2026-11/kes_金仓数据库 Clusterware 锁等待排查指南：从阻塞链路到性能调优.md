# 金仓数据库 Clusterware 锁等待排查指南：从阻塞链路到性能调优

在信创与数据库国产化替代持续推进的背景下，金仓数据库在核心系统中的应用日益广泛，本文对此展开说明。

![文章示意图](http://192.168.0.139:8001/images/42bc3423212a.png)


你是否遇到过这样的场景：业务高峰期，应用日志里突然刷出一片“Transaction timeout”或“Lock wait timeout exceeded”的报错，而业务人员反馈页面卡顿甚至无法操作？作为 DBA，你登录服务器，打开监控大屏，发现 CPU 和 IO 指标看似正常，但数据库的活跃会话数却在缓慢攀升。

你试图重启某个应用实例来缓解压力，但几分钟后，同样的错误再次出现。你开始怀疑是不是代码逻辑有问题，还是数据库本身出现了故障？其实，这种看似偶发的“卡顿”，背后往往隐藏着数据库内核中复杂的锁等待机制。在高并发场景下，锁竞争是必然的，但如何快速定位“谁在等谁”、“为什么等”，才是解决性能瓶颈的关键。

本文将带你深入金仓 Clusterware 环境下的锁等待排查体系，从现象到原理，从工具到实践，为你梳理一套可落地的排查与调优方案。

## 一、 当 lock_manager 等待激增：识别并发阻塞的源头

在数据库的日常运维中，锁等待（Lock Wait）是最常见的性能问题之一。当多个事务同时尝试访问同一数据资源，而资源已被某个事务独占时，其他事务就必须进入等待状态。如果等待时间过长，就会表现为业务超时或系统假死。

在金仓数据库集群或单机环境中，排查的第一步是确认“谁堵住了路口”。你可以通过查询系统视图来识别被阻塞的会话。例如，使用以下 SQL 语句可以清晰地看到当前处于等待状态的会话：

```sql
SELECT pid, usename, state, wait_event_type, wait_event, query
FROM pg_stat_activity
WHERE wait_event_type = 'Lock';
```

这段代码会列出所有当前正在等待锁的进程（PID）、用户、状态以及具体的等待事件类型。如果 `wait_event` 显示为 `Lock` 或 `transactionid`，则明确指示了锁等待的存在。这是排查的起点，它告诉你“有问题”，但还没告诉你“是谁造成的”。

## 二、 透视阻塞链路：从 pg_locks 到 pg_stat_activity

知道了有会话在等待，下一步就是找到“阻塞者”。在金仓数据库中，锁的状态和会话的活动信息分别存储在 `pg_locks` 和 `pg_stat_activity` 两个核心视图中。

`pg_locks` 视图就像是交通监控摄像头，记录了每一辆车的“停车位置”和“停车原因”（锁类型、锁模式、是否已授权）。而 `pg_stat_activity` 则是司机的行车记录仪，记录了司机的身份、正在执行的指令（SQL 语句）以及等待了多久。

要串联起这两者，我们需要使用一种“关联查询”的思路。在金仓数据库中，你可以利用 `pg_locks` 中的 `granted` 字段来区分持有锁和等待锁的状态：

1.  **查找未授权的锁**：`SELECT * FROM pg_locks WHERE NOT granted;` 这能直接定位到正在“排队”的请求。
2.  **关联会话详情**：将上述结果与 `pg_stat_activity` 关联，就能知道是谁在排队，以及排队的具体 SQL 是什么。

更进一步的，金仓提供了更强大的视图 `pg_locks` 结合 `pg_stat_activity` 的联合查询能力。一个经典的排查 SQL 如下：

```sql
SELECT
    blocked.pid AS blocked_pid,
    blocked.usename AS blocked_user,
    now() - blocked.query_start AS blocked_duration,
    left(blocked.query, 100) AS blocked_query,
    blocking.pid AS blocking_pid,
    blocking.usename AS blocking_user,
    left(blocking.query, 100) AS blocking_query
FROM pg_stat_activity blocked
JOIN pg_stat_activity blocking
ON blocked.waiting = true
AND blocking.pid = (
    SELECT pid FROM pg_locks
    WHERE NOT granted
    AND pid = blocked.pid
    LIMIT 1
)
WHERE blocked.datname = 'your_db_name';
```

这段代码的逻辑非常清晰：它首先找到 `waiting = true` 的会话（被阻塞者），然后通过子查询找到那个 `NOT granted`（未授权，即持有锁但未释放）的 PID，最后关联出持有锁的会话信息。

通过这个查询，你不仅能看到阻塞链（Who is blocking Whom），还能看到阻塞持续的时间（`blocked_duration`）。如果某个会话阻塞了超过 30 秒甚至更久，这通常是一个危险信号，需要立即干预。

## 三、 深入内核原理：锁模式冲突与事务隔离

为什么会出现锁等待？这涉及到数据库内核中锁管理器（Lock Manager）的工作机制。金仓数据库遵循 SQL 标准，并兼容 PostgreSQL 的锁机制，其核心在于**锁模式（Lock Mode）**与**事务隔离级别（Isolation Level）**的相互作用。

常见的锁模式包括：
*   **Row Exclusive Lock**：用于 UPDATE、DELETE、INSERT。它允许其他事务读取数据，但禁止其他事务修改同一行。
*   **Access Exclusive Lock**：用于 DROP TABLE、TRUNCATE、ALTER TABLE。这是最严格的锁，它会阻塞几乎所有其他操作，包括 SELECT。

**一个典型的“意外”锁等待场景**：
假设会话 A 执行了一个 `DROP TABLE t01` 操作。在获取排他锁（Access Exclusive Lock）的过程中，如果此时会话 B 正在对 `t01` 表执行 `SELECT` 或 `UPDATE`，会话 B 就会因为无法获取共享锁或行级锁而进入等待状态。

在金仓数据库中，你可以通过分析 `pg_locks` 视图中的 `mode` 字段来识别锁类型：
*   `RowExclusiveLock`：行级排他锁。
*   `AccessExclusiveLock`：表级排他锁。
*   `ShareLock`：共享锁。

**深入分析建议**：
1.  **检查锁超时设置**：金仓数据库默认可能有锁超时机制（如 `lock_timeout` 参数）。如果等待时间超过设定值，会话会被自动终止并报错。检查 `kingbase.conf` 中的相关配置，确认超时时间是否合理。
2.  **分析长事务**：许多锁等待的根本原因是“长事务”。如果一个事务开启后，执行了耗时极长的操作（如复杂的报表查询、外部 HTTP 请求、或者仅仅是忘记提交），它会长时间持有锁，导致后续事务排队。
3.  **WAL 日志分析**：在极端情况下，如果怀疑是系统级操作（如 VACUUM、CHECKPOINT）导致的锁冲突，可以结合 `pg_waldump` 工具分析 WAL 日志，查看是否有后台进程在获取排他锁。

## 四、 实践应用：金仓集群环境下的排查与调优

在金仓高可用集群环境（如 KES RAC 或主备集群）中，锁等待的排查逻辑与单机类似，但由于涉及多节点共享存储或数据同步，情况可能更复杂。例如，在共享存储集群中，锁可能跨越节点，需要更全局的视角。

### 1. 快速止血：终止阻塞会话

当锁等待导致业务严重超时，且确认为恶意或错误事务时，DBA 需要果断干预。金仓提供了 `pg_terminate_backend(pid)` 函数，可以强制终止指定的后端进程，释放其持有的锁。

**操作建议**：
*   在执行 `SELECT pg_terminate_backend(pid)` 之前，务必确认该 PID 确实是阻塞源。
*   可以通过 `pg_stat_activity` 查看该 PID 对应的 `query` 和 `state`，确保不会误杀关键业务会话。

### 2. 系统性优化：减少锁等待的策略

排查只是第一步，解决和预防才是关键。在金仓数据库的生产实践中，我们建议从以下四个维度进行系统性优化：

*   **优化事务设计**：
    *   **原则**：事务尽量短小。不要在事务中执行耗时操作（如文件 I/O、网络请求）。
    *   **金仓实践**：建议应用层使用连接池，并确保每次数据库操作后尽快 `COMMIT` 或 `ROLLBACK`。避免“长事务”持有行锁不放。

*   **调整隔离级别**：
    *   **原则**：根据业务需求选择合适的隔离级别。如果业务允许，尽量使用 `READ COMMITTED` 而非 `REPEATABLE READ` 或 `SERIALIZABLE`。
    *   **金仓实践**：在高并发写入场景下，`READ COMMITTED` 能显著减少行锁冲突。金仓数据库支持动态调整会话级的隔离级别，你可以通过 `SET TRANSACTION ISOLATION LEVEL READ COMMITTED;` 进行针对性优化。

*   **利用 NOWAIT 机制**：
    *   **原则**：对于关键业务，如果获取不到锁，应立即失败而不是无限等待。
    *   **金仓实践**：在 SQL 语句中使用 `SELECT ... FOR UPDATE NOWAIT` 或设置 `lock_timeout`。这样，当锁竞争发生时，事务会立即返回错误，避免阻塞其他会话，让应用层可以捕获异常并进行重试或降级处理。

*   **监控与告警体系**：
    *   **原则**：建立实时的锁等待监控。
    *   **金仓实践**：金仓数据库提供了丰富的监控视图。你可以结合 KES OPS 或自定义脚本，定期查询 `pg_stat_activity` 中 `waiting = true` 的记录。设置阈值（如等待超过 10 秒），触发告警通知 DBA 介入。

### 3. 特定场景：维护操作与业务高峰的冲突

在金仓集群中，后台维护操作（如自动 VACUUM）有时会获取排他锁，导致业务会话等待。

**解决方案**：
*   **调整 autovacuum 参数**：在 `kingbase.conf` 中，合理设置 `autovacuum_vacuum_scale_factor` 和 `autovacuum_vacuum_threshold`，避免过于频繁的自动清理。
*   **维护窗口隔离**：将大型维护操作（如索引重建、数据迁移）安排在业务低峰期执行。
*   **使用 `pg_stat_statements`**：配合金仓的性能监控工具，分析高频锁操作的 SQL，进行索引优化或 SQL 改写。

## 结语

锁等待排查的核心，在于建立“视图关联”的思维，通过 `pg_stat_activity` 和 `pg_locks` 的组合拳，快速定位阻塞链路，并从事务设计、隔离级别、监控告警三个层面进行系统性优化。在金仓数据库中，这些工具和能力已经深度集成，只需你善加利用，即可从容应对高并发下的性能挑战。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。
