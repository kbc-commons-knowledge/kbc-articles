# 金仓数据库事务冻结freeze年龄设置教程

结合金仓数据库的落地实践，本文对核心概念、操作步骤与验证方法进行了系统整理。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


在处理高并发、高事务量的 KingbaseES 数据库时，事务 ID（XID）的单调递增特性决定了其存在一个巨大的数值上限。当活跃事务 ID 接近 20 亿时，数据库为了防止事务 ID 回卷导致的数据一致性灾难，会强制进入“冻结”保护机制。若不及时进行事务冻结（VACUUM FREEZE）操作，数据库将拒绝所有读写操作，直至冻结完成。这种现象在业内被称为“冻结炸弹”，是数据库运维中必须预防的严重风险。

本教程旨在帮助 DBA 和运维人员掌握电科金仓（原人大金仓）KingbaseES 数据库中事务冻结年龄的监控、调整及手动执行策略。通过合理设置 `autovacuum_freeze_max_age` 参数，并配合手动 `VACUUM FREEZE` 操作，你可以有效避免事务 ID 耗尽导致的数据库宕机。完成本教程后，你将能够识别事务年龄告警，安全地执行冻结操作，并恢复数据库的正常服务。

## 前置条件

在执行任何涉及事务冻结的操作之前，请确保你的环境满足以下条件：

1.  **环境准备**：
    *   已安装并运行 KingbaseES 数据库实例。
    *   服务器具备足够的 I/O 吞吐能力和 CPU 资源，因为 `VACUUM FREEZE` 是全表扫描操作，会产生巨大的 IO 和 CPU 消耗。
    *   确认数据库处于正常运行状态，但可能存在事务年龄告警。

2.  **权限要求**：
    *   你需要拥有数据库的超级用户权限（如 `system` 或具有 `SUPERUSER` 属性的用户），因为修改全局配置参数和强制对系统表或大表执行 `VACUUM FREEZE` 需要最高权限。

3.  **准备工作**：
    *   备份 `kingbase.conf` 配置文件。
    *   准备好用于监控事务年龄的 SQL 脚本。
    *   **注意**：在业务低峰期进行操作，以避免对生产业务造成显著影响。

## 操作步骤

### 第一步：检查当前事务年龄与告警

首先，你需要确认数据库当前的事务年龄是否接近危险阈值。

1.  使用超级用户登录数据库：
    ```bash
    ksql -U system -d your_database_name
    ```

2.  执行以下 SQL 查询，查看数据库中所有表的最大事务年龄：
    ```sql
    SELECT 
        nspname AS schema_name,
        relname AS table_name,
        age(relfrozenxid) AS table_age,
        max_age(relfrozenxid) AS max_age
    FROM pg_class c
    JOIN pg_namespace n ON c.relnamespace = n.oid
    WHERE nspname NOT IN ('pg_catalog', 'information_schema')
      AND c.relkind = 'r'
    ORDER BY table_age DESC;
    ```

3.  **预期结果**：
    *   你将看到一张表列表及其事务年龄。
    *   如果最大年龄接近 2,000,000,000（20 亿），系统通常会发出严重告警。
    *   如果数据库已经拒绝写入，说明年龄已超过安全线，需立即介入。

### 第二步：调整自动冻结参数（可选但推荐）

KingbaseES 默认会自动执行 VACUUM 来清理死元组并推进冻结线，但自动冻结的阈值由 `autovacuum_freeze_max_age` 控制。默认值通常为 2 亿，这在高事务量场景下可能过于保守，导致频繁的自动冻结影响性能；或者在某些极端高并发场景下，自动冻结跟不上事务增长。

1.  编辑 `kingbase.conf` 配置文件：
    ```bash
    vi $KES_DATA_DIR/kingbase.conf
    ```

2.  找到或添加以下参数。根据官方文档或业务需求设置合理值，以确保在达到危险阈值前有足够的缓冲空间进行冻结，同时减少频率：
    ```ini
    autovacuum_freeze_max_age = <合理值>
    ```
    *注：此参数控制当表的最大事务年龄达到此值时，自动 VACUUM 会强制执行 FREEZE 操作。*

3.  重启数据库实例以应用配置更改（若支持热加载可尝试重载，但参数更改建议重启以确保稳定）：
    ```bash
    sys_ctl restart -D $KES_DATA_DIR
    ```

4.  **预期结果**：
    *   数据库重启成功。
    *   后续自动 VACUUM 任务将遵循新的阈值进行冻结操作。

### 第三步：手动执行 VACUUM FREEZE

即使调整了参数，对于已经出现高龄表的数据库，必须手动执行 `VACUUM FREEZE` 来立即降低年龄。

1.  **针对最大年龄的表进行冻结**：
    根据第一步查询出的年龄最大的表名（假设表名为 `big_table`），执行：
    ```sql
    VACUUM (VERBOSE, FREEZE) big_table;
    ```
    *   `VERBOSE`：输出详细过程，让你知道进度。
    *   `FREEZE`：强制将元组的事务 ID 标记为冻结，重置年龄。

2.  **预期结果**：
    *   控制台会输出大量的日志信息，显示处理的块数和元组数。
    *   **关键点**：操作过程中数据库依然可以响应查询（SELECT），但写入（INSERT/UPDATE/DELETE）可能会变慢或阻塞，因为 VACUUM 需要获取排他锁或共享锁，且消耗大量资源。
    *   一旦最大表的年龄降下来，数据库的“冻结炸弹”危机即刻解除，业务可以恢复正常登录和操作。

3.  **针对其他表和数据库进行冻结**：
    当最大表处理完毕后，你可以继续对其他高年龄的表执行相同操作：
    ```sql
    VACUUM (VERBOSE, FREEZE) other_high_age_table;
    ```
    或者对整个数据库执行（注意：这会扫描所有表，耗时极长，建议在业务极闲时执行）：
    ```sql
    VACUUM (VERBOSE, FREEZE) your_database_name; -- 注意：ksql 中通常对表操作，若需对整个库，需遍历所有表或等待自动 vacuum
    ```
    *更推荐的做法是：登录数据库后，针对剩余的高龄表逐一执行 VACUUM FREEZE。*

### 第四步：验证事务年龄

1.  再次执行第一步中的查询 SQL。

2.  **预期结果**：
    *   之前年龄较高的表，其 `table_age` 应显著下降，接近当前最新的事务 ID。
    *   数据库级别的年龄（通过 `pg_database` 视图的 `datfrozenxid` 计算）也应随之降低。
    *   告警信息消失。

## 验证方法

为了确认操作完全成功，请执行以下检查：

1.  **检查表年龄**：
    ```sql
    SELECT relname, age(relfrozenxid) FROM pg_class WHERE relname = 'big_table';
    ```
    返回的年龄值应远小于 2,000,000,000。

2.  **检查数据库年龄**：
    ```sql
    SELECT age(datfrozenxid) FROM pg_database WHERE datname = 'your_database_name';
    ```
    数据库级别的年龄也应处于安全范围内。

3.  **业务验证**：
    *   尝试执行一个简单的写入操作，确认数据库不再拒绝连接或写入。
    *   监控数据库日志，确认没有新的关于事务年龄的严重错误。

## 注意事项

> **⚠️ 关键警告：IO 与 CPU 消耗**
> `VACUUM FREEZE` 需要扫描表中的所有行，重置冻结标记。这是一个重 IO 和重 CPU 的操作。
> *   **不要**在业务高峰期对大表执行此操作，否则可能导致数据库响应超时，甚至因资源耗尽而崩溃。
> *   如果表非常大（如数十亿行），建议分批次处理或安排在凌晨低峰期。

> **⚠️ 锁机制影响**
> `VACUUM` 会获取 `ACCESS EXCLUSIVE` 锁以外的锁，通常不会阻塞普通的 `SELECT`，但可能会阻塞 `UPDATE/DELETE/INSERT`。在高并发写入场景下，请评估锁等待时间。

> **⚠️ 参数设置建议**
> `autovacuum_freeze_max_age` 并非越小越好。设置过小会导致自动 VACUUM 过于频繁，增加系统开销；设置过大则增加“冻结炸弹”的风险。建议根据业务事务增长率，设置为合理值区间，并监控自动 VACUUM 的执行频率。

> **⚠️ 数据库级别年龄**
> 除了表年龄，数据库级别的 `datfrozenxid` 也需要关注。如果单个数据库中有大量表，确保所有表都被处理，数据库年龄才会下降。有时需要专门对数据库执行 `VACUUM` 来推进数据库级别的冻结线。

## 结语

事务冻结是 KingbaseES 数据库中维护数据一致性的核心机制，理解并管理好事务年龄是 DBA 的基本功。通过本教程，你已经学会了如何监控、调整参数以及手动执行 `VACUUM FREEZE` 来避免灾难性的服务中断。

**下一步建议**：
1.  **建立监控**：在 KES OPS 或 KEMCC 监控平台中，添加对 `pg_class` 和 `pg_database` 中年龄字段的监控告警，设定阈值进行提前预警。
2.  **定期巡检**：每周执行一次年龄检查脚本，及时发现并处理“高龄”表。
3.  **容量规划**：对于事务量极大的核心业务表，评估是否需要进行表分区，以减少单表数据量和 VACUUM 的扫描范围。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准
