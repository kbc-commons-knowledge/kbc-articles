# 金仓数据库WAL日志满处理：生产环境排查与清理实操指南

金仓数据库在实际业务中如何落地？本文结合具体场景，整理了关键逻辑、实施步骤与参考建议。

![文章示意图](http://192.168.0.139:8001/images/2a27c3acb241.png)


当 KingbaseES 数据库的 WAL（Write-Ahead Logging，预写式日志）文件占满磁盘空间时，数据库实例将立即停止写入并进入只读模式，甚至可能因无法完成检查点（Checkpoint）而导致服务不可用。这不仅是存储资源耗尽的问题，更是事务一致性机制受阻的信号。对于 DBA 和运维人员而言，快速定位 WAL 堆积的根本原因（如长时间未执行 Vacuum、归档配置错误、备库延迟或大事务未提交）并安全清理，是保障生产环境高可用的核心技能。

本指南旨在帮助电科金仓（原人大金仓）的 DBA 和运维人员掌握标准化的 WAL 日志排查与清理流程。通过本文，你将明确在磁盘空间告急时的紧急止损措施，掌握利用 `sys_archivecleanup` 等工具清理无效日志的方法，并学会如何通过调整 `vacuum` 策略和归档配置来预防此类问题的再次发生，确保数据库在满足 ACID 特性的同时保持存储资源的健康水位。

## 第一部分：前置条件

在执行任何 WAL 日志清理操作之前，必须确保当前环境满足以下前提条件，以避免误操作导致数据不一致或集群故障。

1.  **环境准备**
    *   **操作系统权限**：你需要拥有 Linux/Unix 系统的 `root` 权限，或者拥有数据库数据目录（`${KINGBASE_DATA}`）所在分区的读写权限，以便执行文件清理和修改配置文件。
    *   **数据库连接**：你需要能够以超级用户（通常为 `system` 或 `kbadmin`）身份登录到 KingbaseES 数据库实例。
    *   **集群状态确认**：如果使用的是 KES RAC 或 KES TDC 集群，需确认主备同步状态。在同步流复制模式下，备库可能因日志未回放而持有 WAL 文件，清理前需确认备库追赶进度。

2.  **权限要求**
    *   **文件系统权限**：清理归档目录（`archive`）中的旧 WAL 文件需要操作系统级别的文件删除权限。
    *   **数据库操作权限**：执行 `VACUUM`、`CHECKPOINT` 以及查看事务 ID 状态需要 `SUPERUSER` 或具有 `sys_admin` 角色的权限。

3.  **数据备份与快照**
    *   **关键建议**：在生产环境执行磁盘清理前，强烈建议对数据库实例创建快照（Snapshot）或对关键表进行逻辑备份。虽然 WAL 清理本身通常不涉及数据删除，但在极端磁盘满情况下，文件系统操作存在风险。
    *   **确认保留策略**：检查 `kingbase.conf` 中的 `archive_command` 和 `archive_cleanup_command` 配置，确认当前归档保留策略，避免误删备库尚需回放的事务日志。

## 第二部分：操作步骤

本部分将指导你从诊断 WAL 堆积原因到执行清理操作的全过程。请严格按照顺序执行，每步操作后请核对预期结果。

### 步骤 1：诊断 WAL 堆积的根本原因

在清理之前，必须明确 WAL 文件为何没有自动删除。KingbaseES 依赖 `sys_archive_cleanup_command` 在备库回放成功后自动清理，若备库延迟或主库归档失败，WAL 文件将堆积。

1.  **检查磁盘空间使用情况**
    登录服务器，查看数据目录和归档目录的磁盘占用。
    ```bash
    df -h ${KINGBASE_DATA}
    du -sh ${KINGBASE_DATA}/pg_wal
    du -sh ${KINGBASE_DATA}/archive  # 如果配置了独立归档目录
    ```
    *   **预期结果**：确认 `${KINGBASE_DATA}/pg_wal` 或归档目录占用率接近 100%。

2.  **检查备库回放延迟（针对集群环境）**
    如果使用了流复制，检查备库是否滞后。
    ```sql
    -- 在主库执行
    SELECT * FROM sys_stat_replication;
    -- 在备库执行
    SELECT * FROM sys_stat_replication; -- 备库通常查看自身回放状态
    ```
    *   **预期结果**：确认 `sync_state` 和 `write_lsn` 与主库的差异。如果备库严重滞后，清理 WAL 可能导致备库数据丢失，需先解决同步问题。

3.  **检查事务 ID 年龄（Transaction Age）**
    事务 ID 回绕是 WAL 无法清理的常见原因。
    ```sql
    SELECT datname, age(datfrozenxid), mxid_age(datminmxid) 
    FROM sys_database WHERE datname = 'your_database';
    ```
    *   **预期结果**：`age` 值应远小于 `autovacuum_freeze_max_age`（默认 2 亿）。如果接近阈值，说明长期未 Vacuum，需优先执行 Vacuum。

### 步骤 2：清理无效的事务日志（Clog, Multixact 等）

KingbaseES 除了 WAL 文件外，还包含 clog（事务状态）、multixact（多事务锁）等日志文件。这些文件由 Vacuum 操作自动清理。如果磁盘满导致 Vacuum 无法执行，需手动干预。

1.  **执行紧急 Vacuum 以清理事务日志**
    尝试对系统表或用户表执行 Vacuum，这会触发相关日志文件的回收。
    ```sql
    -- 清理系统表
    VACUUM VERBOSE sys_tables;
    VACUUM VERBOSE sys_indexes;

    -- 清理用户大表（建议分批进行）
    VACUUM VERBOSE your_large_table;
    ```
    *   **预期结果**：观察日志输出，确认 Vacuum 成功完成。检查磁盘空间是否释放。

### 步骤 3：清理归档目录中的旧 WAL 文件

如果主库的 `pg_wal` 目录已满，通常是因为归档命令 `archive_command` 执行失败或备库未确认回放。若确认这些归档文件不再需要（例如备库已回放完毕，或配置了自动清理命令），可手动清理。

1.  **使用 `sys_archivecleanup` 清理归档**
    `sys_archivecleanup` 是 KingbaseES 提供的专用工具，用于安全地删除早于指定 WAL 位置的文件。
    ```bash
    # 假设我们要保留从 000000010000000100000010 之前的所有归档文件
    # 在实际生产环境中，需先确定“最小需要保留的 WAL 位置”
    # 这通常可以通过查看备库的 replay_lsn 获得

    sys_archivecleanup ${KINGBASE_DATA}/archive <oldest_wal_file_needed>
    ```
    *   **预期结果**：指定位置之前的归档文件被删除，磁盘空间释放。

2.  **手动清理（备选方案）**
    如果无法确定精确的 WAL 位置，且确认备库已同步，可手动删除旧文件。
    ```bash
    # 进入归档目录
    cd ${KINGBASE_DATA}/archive

    # 列出文件并按时间排序，删除旧文件
    ls -lt | tail -n +11 | awk '{print $9}' | xargs rm -f
    ```
    *   **预期结果**：归档目录中早期文件被移除，`df -h` 显示空间释放。

### 步骤 4：处理 `pg_wal` 目录下的残留文件

如果 `pg_wal` 目录下堆积了大量未归档或无效的 WAL 文件（通常文件名以 `.ready` 或 `.partial` 结尾，或大量已归档文件未删除）。

1.  **检查并清理未归档的 WAL**
    确保 `archive_mode` 已开启且 `archive_command` 正常。如果归档正常，未归档文件应很少。
    ```sql
    -- 检查当前 WAL 位置
    SELECT pg_current_wal_lsn();
    ```
    *   **预期结果**：确认当前 WAL 文件位置。

2.  **重启数据库以重新评估 WAL 状态**
    KingbaseES 在启动时会检查 WAL 目录，并触发正常的 WAL 回收机制。但在磁盘满极端情况下，重启后可能仍需手动干预。
    ```bash
    # 优雅重启
    sys_ctl restart -D ${KINGBASE_DATA}
    ```
    *   **预期结果**：数据库重启成功，`pg_wal` 目录中仅保留当前正在使用的 WAL 文件及必要的历史文件。

### 步骤 5：极端紧急情况下使用 sys_resetwal（仅限停机且无扩容空间）

> **⚠️ 警告：此操作风险极高**
> 综上可知，此操作只有在没有磁盘可以进行扩容的时候，同时可以停机操作的时候进行该操作，平时不要执行 `sys_resetwal` 命令进行重置预写日志。

如果 Vacuum 因磁盘满无法写入，且已确认无扩容空间，可在数据库停止状态下使用 `sys_resetwal` 工具重置控制文件。此操作仅用于极端紧急情况，且需确保事务状态一致。

1.  **执行 `sys_resetwal` 重置（需停机）**
    ```bash
    # 在数据库停止状态下执行
    # 格式参考：sys_resetwal -x <nextxid> -o <nextoid> -f <data_directory>
    sys_resetwal -x <nextxid> -o <nextoid> -f ${KINGBASE_DATA}
    ```
    *   **预期结果**：控制文件中的事务 ID 及 WAL 状态被重置，允许新的 Vacuum 操作。

## 第三部分：验证方法

操作完成后，必须验证清理效果及数据库稳定性。

1.  **磁盘空间验证**
    ```bash
    df -h ${KINGBASE_DATA}
    ```
    *   **验证标准**：磁盘使用率应降至安全水位（如 70% 以下）。

2.  **数据库功能验证**
    ```sql
    -- 执行简单的读写操作
    SELECT 1;
    INSERT INTO test_table (id, val) VALUES (1, 'test');
    DELETE FROM test_table WHERE id = 1;
    ```
    *   **验证标准**：读写操作无报错，响应时间正常，无 `disk full` 相关错误日志。

3.  **集群同步状态验证**
    ```sql
    SELECT * FROM sys_stat_replication;
    ```
    *   **验证标准**：备库的 `write_lsn`, `flush_lsn`, `replay_lsn` 应与主库一致或延迟在秒级以内。

4.  **日志检查**
    检查 `${KINGBASE_DATA}/sys_log` 和集群日志 `${install_dir}/kingbase/log/hamgr.log`。
    *   **验证标准**：无 `FATAL: could not write to log` 或 `disk full` 错误。

## 第四部分：注意事项

在生产环境处理 WAL 日志问题时，请严格遵守以下注意事项，避免引发次生故障。

> **⚠️ 警告：备库同步风险**
> 在清理归档文件前，务必确认备库已经回放完所有待清理的 WAL 文件。如果备库延迟，提前清理会导致备库数据不一致甚至启动失败。在 KES RAC 或主备集群中，此步骤至关重要。

> **⚠️ 注意：Vacuum 的性能影响**
> 紧急 Vacuum 可能会消耗大量 I/O 和 CPU 资源，导致业务查询变慢。建议在业务低峰期执行，或使用 `VACUUM (VERBOSE, ANALYZE)` 时注意监控负载。如果表极大，考虑分批次 Vacuum 或使用 `autovacuum` 调整参数临时提高触发频率。

> **⚠️ 注意：归档配置一致性**
> 确保 `kingbase.conf` 中的 `archive_mode`, `archive_command`, `archive_cleanup_command` 配置在主备库之间保持一致（除了 `archive_command` 通常只在主库配置）。错误的配置会导致 WAL 堆积。

> **💡 最佳实践：自动化监控**
> 建议部署监控系统（如 Zabbix, Prometheus + Grafana），对 `${KINGBASE_DATA}/pg_wal` 和归档目录的磁盘使用率设置阈值告警（如 80%）。同时监控 `autovacuum` 的执行频率和事务 ID 年龄，做到预防优于补救。

> **💡 最佳实践：合理设置 `wal_keep_size`**
> 根据业务并发量和备库回放能力，合理设置 `wal_keep_size`。过大会导致 WAL 堆积，过小可能导致备库断连重连后需要大量传输日志。

## 结语

处理 KingbaseES WAL 日志满问题，核心在于“治标”与“治本”相结合。通过上述步骤，你可以快速释放磁盘空间，恢复数据库服务。但更重要的是，通过优化 `autovacuum` 策略、监控事务 ID 年龄、确保备库同步正常以及合理配置归档清理命令，从根源上避免 WAL 堆积问题的复发。

**下一步建议：**
1.  审核当前的 `kingbase.conf` 参数，特别是与 Vacuum 和 WAL 保留相关的配置。
2.  建立定期的磁盘空间和事务 ID 年龄巡检机制。
3.  如果集群规模较大，建议评估使用 KES OPS 或 KEMCC 等运维平台进行集中化的 WAL 管理和监控。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准
