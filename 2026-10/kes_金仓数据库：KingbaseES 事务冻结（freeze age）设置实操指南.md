# 金仓数据库：KingbaseES 事务冻结（freeze age）设置实操指南

本文以金仓数据库为背景，围绕常见业务场景梳理技术思路、实施路径与注意事项。

![文章示意图](http://192.168.0.139:8001/images/331dd5686743.png)


在处理高并发、大数据量的 KingbaseES 数据库时，DBA 经常面临一个隐形的“定时炸弹”——事务ID回卷问题。当数据库中的事务ID（XID）计数器接近最大值时，如果未及时进行处理，数据库将拒绝所有写操作，甚至导致服务不可用。这种现象在业内被称为“冻结炸弹”。其核心机制在于，数据库需要通过 `VACUUM FREEZE` 操作将旧事务的状态标记为“冻结”，从而重置事务ID的可见性判断逻辑。然而，`VACUUM FREEZE` 是一个资源密集型操作，它会遍历表中的每一行数据，消耗大量的 I/O 和 CPU 资源。如果操作不当，不仅无法解决问题，反而可能引发性能抖动。因此，合理设置事务冻结年龄（freeze age）参数，并在适当时机执行冻结操作，是保障金仓数据库长期稳定运行的关键技能。

本指南旨在帮助 DBA 和运维人员掌握电科金仓 KingbaseES 中事务冻结年龄的设置与实操方法。通过本文，你将明确在进行事务冻结操作前需要准备的环境与权限，学习如何监控当前的事务年龄，以及如何分步骤安全地执行冻结操作以降低数据库告警风险。操作完成后，你将能够有效地管理事务ID的增长，避免数据库因事务回卷而陷入停滞，确保业务系统在长时间运行后依然保持高性能和高可用性。

## 一、 前置条件：环境准备与权限确认

在执行任何涉及底层事务ID管理的高级运维操作之前，必须确保你的操作环境符合要求，并具备足够的系统权限。错误的操作环境或权限不足可能导致配置失效，甚至引发数据不一致风险。

1.  **KingbaseES 版本确认**
    请确认你正在管理的数据库版本为 KingbaseES V8 或 V9。虽然 V8 版本支持事务冻结机制，但 V9 版本在参数管理和性能优化上有所增强。你可以通过以下命令检查当前数据库版本：
    ```sql
    SELECT version();
    ```
    确保输出中包含 "KingbaseES" 字样。

2.  **必要的系统权限**
    修改全局配置参数 `default_transaction_read_only` 以外的冻结相关参数（如 `vacuum_freeze_min_age` 和 `vacuum_freeze_table_age`），通常需要超级用户（Superuser）或具备 `SYS_ADMIN` 角色的权限。此外，执行 `VACUUM` 操作也需要相应的写权限。请确保你当前登录的用户拥有 `SYS_ADMIN` 角色：
    ```sql
    SELECT current_user;
    -- 检查角色
    SELECT rolname, rolsuper FROM pg_roles WHERE rolname = current_user;
    ```
    如果 `rolsuper` 为 `f`，请切换至超级用户执行后续操作。

3.  **监控工具准备**
    你需要能够查询系统视图 `pg_stat_database` 或 `pg_database` 来获取当前数据库及表的事务年龄。确保你有权限访问这些系统目录。同时，建议准备一个监控窗口，以便在执行冻结操作前后对比事务年龄的变化。

4.  **业务低峰期选择**
    `VACUUM FREEZE` 操作会占用大量的 I/O 带宽和 CPU 资源。为了减少对在线业务的影响，强烈建议在业务低峰期（如深夜或凌晨）执行此操作。如果业务无法停机或切换至低峰期，请做好性能波动的预案。

## 二、 操作步骤：冻结年龄设置与执行

本部分将详细指导你如何查看当前的事务年龄状态，调整冻结阈值参数，并执行冻结操作。请严格按照步骤执行，每一步都包含预期结果，以确保操作可控。

### 步骤 1：检查当前数据库和表的事务年龄

在执行冻结操作前，首先需要了解哪些数据库或表已经“老化”。事务年龄越大，回卷风险越高。

1.  登录 KingbaseES 数据库。
2.  执行以下 SQL 语句，查看各数据库的事务年龄（`xact_age`）：

    ```sql
    SELECT datname, age(datfrozenxid) as db_age
    FROM pg_database
    WHERE datname NOT IN ('template0', 'template1')
    ORDER BY db_age DESC;
    ```

3.  执行以下 SQL 语句，查看特定大表的事务年龄。假设你已知某张表 `large_table` 年龄较大：

    ```sql
    SELECT relname, age(relfrozenxid) as table_age
    FROM pg_class
    WHERE relname = 'large_table'
    AND relkind = 'r';
    ```

**预期结果**：
你将看到返回的结果列表。正常情况下，数据库的事务年龄应远小于 `autovacuum_freeze_max_age`（默认值为 2 亿）。如果 `db_age` 或 `table_age` 超过 10 亿，或者接近告警阈值，说明急需处理。例如，你可能发现某个数据库年龄较高，某张核心表年龄极高，这正是触发数据库告警的原因。

### 步骤 2：调整事务冻结年龄参数

KingbaseES 提供了两个关键参数来控制何时触发自动真空（Autovacuum）的冻结行为：
*   `vacuum_freeze_min_age`: 自动真空开始冻结事务的最小年龄。
*   `vacuum_freeze_table_age`: 表级别强制冻结的年龄阈值。

如果业务写入量极大，可以适当调整这些值，但需谨慎。

1.  编辑 `kingbase.conf` 配置文件（位于数据目录 `$KDB_DATA` 下）。
2.  找到以下参数并根据业务负载进行调整。例如，若业务写入极快，可适当提高阈值以减少冻结频率，但绝不能超过安全红线：

    ```ini
    # 单位：页
    vacuum_freeze_min_age = 50000000
    # 表级别冻结年龄
    vacuum_freeze_table_age = 100000000
    ```

    > **注意**：修改 `kingbase.conf` 后，需要重新加载配置或重启数据库才能生效。对于在线系统，建议使用 `SELECT pg_reload_conf();` 重新加载配置，无需重启。

**预期结果**：
配置参数已更新。系统将在下次自动真空检查时依据新阈值判断是否执行冻结。

### 步骤 3：执行表级事务冻结（VACUUM FREEZE）

当发现特定表事务年龄过高时，手动触发 `VACUUM FREEZE` 是最直接的解决手段。**注意：此操作会锁表并产生大量 I/O，请务必在低峰期执行。**

1.  对事务年龄最高的表执行冻结操作。假设表名为 `large_table`：

    ```sql
    VACUUM (FREEZE, VERBOSE) large_table;
    ```

    *   `FREEZE`: 强制将表中所有可见元组的事务ID标记为冻结。
    *   `VERBOSE`: 输出详细日志，方便你监控进度。

2.  对于其他非核心但年龄较高的表，可以依次执行类似命令。如果表非常多，建议编写脚本批量执行，或分批进行。

**预期结果**：
控制台将输出类似以下的日志，显示处理了多少页、多少行：
```
INFO: vacuuming "public.large_table"
INFO: "large_table": removed 0 row versions from 1234 pages
INFO: "large_table": found 0 removable, 12345678 removable row versions in 1234 out of 123456 pages
...
VACUUM
```
操作完成后，表的事务年龄将被重置为 0 或极小值。

### 步骤 4：执行数据库级事务冻结

当所有主要表的事务年龄都已降低后，还需要对数据库本身进行冻结，以重置数据库级别的计数器。

1.  对目标数据库执行数据库级冻结：

    ```sql
    VACUUM (FREEZE) DATABASE your_database_name;
    ```

    或者在当前连接的数据库中执行：

    ```sql
    VACUUM (FREEZE);
    ```

**预期结果**：
数据库级别的事务年龄（`datfrozenxid`）被重置。此时，数据库整体的回卷风险大幅降低。

> **关键提示**：为了保证解决问题效率，建议优先处理事务年龄最大的那张表。一旦最大表的年龄降下来，数据库的紧急告警通常会解除，此时你可以登录数据库，从容地对其他表和整个数据库进行 `VACUUM FREEZE` 操作，避免在业务高峰期同时冻结所有对象导致系统崩溃。

## 三、 验证方法：确认操作成功

操作完成后，必须验证事务年龄是否已降低，以确保回卷风险已消除。

1.  **验证表级年龄**
    再次执行步骤 1 中的表级查询：

    ```sql
    SELECT relname, age(relfrozenxid) as table_age
    FROM pg_class
    WHERE relname = 'large_table'
    AND relkind = 'r';
    ```

    **成功标准**：`table_age` 应接近 0 或远小于之前的值。

2.  **验证数据库级年龄**
    再次执行步骤 1 中的数据库级查询：

    ```sql
    SELECT datname, age(datfrozenxid) as db_age
    FROM pg_database
    WHERE datname = 'your_database_name';
    ```

    **成功标准**：`db_age` 显著降低，不再处于危险区间。

3.  **检查自动真空日志**
    查看 KingbaseES 的日志文件（通常位于 `$KDB_DATA/pg_log`），确认是否有新的 `autovacuum` 任务成功完成，且未报错。

## 四、 注意事项：常见坑与最佳实践

在操作事务冻结时，以下注意事项至关重要，忽视它们可能导致性能问题或数据异常。

*   **避免“冻结炸弹”效应**：`VACUUM FREEZE` 需要读取表中每一行数据并修改元组头信息，这会引发巨大的随机 I/O 和 CPU 开销。**切勿**在业务高峰期同时对所有大表执行 `VACUUM FREEZE`。应遵循“先大后小、分批执行”的原则。
*   **区分自动真空与手动冻结**：`autovacuum` 默认情况下**不会**执行冻结操作，除非表年龄超过 `vacuum_freeze_table_age` 且满足其他条件。手动 `VACUUM FREEZE` 是强制手段，不应频繁使用，否则会成为性能瓶颈。
*   **监控磁盘空间**：`VACUUM` 操作会产生临时文件，虽然最终会清理，但在极端情况下可能短暂占用额外磁盘空间。请确保磁盘使用率低于 80%。
*   **不要忽略扩展表和分区表**：如果使用了分区表，需要对每个分区单独执行 `VACUUM FREEZE`，或者对父表执行（取决于版本和配置，建议对分区表直接操作分区）。对于扩展表（如 `pg_catalog` 下的系统表），通常由系统自动管理，DBA 无需手动干预，除非遇到极端异常情况。
*   **参数调整的保守性**：不要随意将 `vacuum_freeze_min_age` 设置得过高。过高的阈值会导致事务ID积累过快，增加回卷风险。建议保持默认值或仅在专家指导下微调。
*   **备份的重要性**：虽然 `VACUUM` 是清理操作，但在执行任何破坏性或资源密集型操作前，确保拥有最近的逻辑或物理备份，以防万一。

## 结语

事务冻结年龄的管理是 KingbaseES 数据库长期稳定运行的基石。通过本指南，你已经掌握了从监控、参数调整到手动冻结的全流程操作。成功执行 `VACUUM FREEZE` 后，你的数据库将摆脱事务回卷的威胁，获得更长的稳定运行周期。

**下一步建议**：
1.  **建立监控告警**：在 KES OPS 或自定义监控系统中，添加对 `pg_database.datfrozenxid` 和 `pg_class.relfrozenxid` 的监控，设置阈值告警，以便在问题发生前主动干预。
2.  **优化 Autovacuum 配置**：根据业务写入频率，调整 `autovacuum_vacuum_cost_limit` 等参数，确保自动真空能及时触发，减少手动干预的频率。
3.  **定期健康检查**：将事务年龄检查纳入 DBA 的例行健康检查清单，每周或每月执行一次快速扫描，确保数据库始终处于健康状态。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准
