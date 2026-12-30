# 金仓数据库：Oracle 实时同步实战指南：从 0 到 1 配置主备集群全流程与生产环境排查

在信创与数据库国产化替代持续推进的背景下，金仓数据库在核心系统中的应用日益广泛，本文对此展开说明。

![KingbaseES 主备集群实时同步架构图，展示主库与备库通过 WAL 日志流进行数据复制的高可用架构](https://dashscope-a717.oss-accelerate.aliyuncs.com/1d/ad/20260720/b2c23dbd/39351539-jbXgkMSz_ab3fd5f531c5.png?Expires=1784565593&OSSAccessKeyId=LTAI5tPxpiCM2hjmWrFXrym1&Signature=DHFFj9kwYqF5UBIAkfLOzbKcBE8%3D)

本文旨在指导具备基础数据库运维经验的 DBA 或开发者，在 KingbaseES V9 环境中，从零开始搭建基于物理日志流（WAL）的主备高可用集群，并掌握生产环境下的实时同步故障排查能力。在操作开始前，请确保你已准备好两台配置相同的 Linux 服务器（建议内存 16GB+，SSD 存储），并拥有 root 及数据库超级用户权限；同时需确认网络互通且防火墙已放行 KingbaseES 默认端口（默认 5432）及流复制端口。

完成本教程后，你将成功构建一个具备自动故障切换能力的主备集群，实现关键业务场景下的数据实时零丢失同步（RPO=0）；同时，你将掌握一套标准化的生产环境健康检查与故障定位流程，能够独立解决主备延迟、断连、权限拒绝等常见同步异常，确保核心业务系统的连续性与数据一致性。

## 一、前置条件与环境准备

在动手配置之前，必须确保底层环境满足 KingbaseES V9 高可用集群的硬性要求。KingbaseES 的流复制机制对操作系统内核参数、网络延迟及磁盘 I/O 有严格限制，任何前置条件的缺失都可能导致同步失败。

1.  **硬件与操作系统要求**
    *   你需要两台独立的服务器，建议操作系统版本为 CentOS 7.9、Kylin KingbaseES V9 或 EulerOS 2.8。
    *   内存建议不低于 16GB，磁盘必须使用 SSD 或高性能 NVMe，因为流复制依赖高频的 WAL 写入。
    *   **性能提示**：KingbaseES V9 的流复制机制要求主备节点间网络延迟控制在较低水平以保证最佳同步性能，若延迟过高，备库可能出现严重滞后。

2.  **网络与防火墙配置**
    *   确保主库（Master）与备库（Standby）之间能够互相 Ping 通。
    *   必须关闭 SELinux 或将策略设置为 Permissive 模式，避免权限拦截。
    *   开放主库的 5432 端口（用于业务连接）以及流复制专用端口（默认 5433，需在配置中明确）。
    *   **命令示例**：
        ```bash
        # 检查端口连通性
        telnet <主库 IP> 5432
        telnet <主库 IP> 5433
        ```
    *   **预期结果**：端口连接成功，无超时或拒绝提示。

3.  **数据库安装与初始化**
    *   在主库和备库上安装相同版本的 KingbaseES V9。
    *   在主库上初始化数据库，并开启归档模式（WAL Archiving）。
    *   **关键配置**：修改 `KingbaseES.conf` 文件，设置 `wal_level = replica`，`max_wal_senders` 和 `max_replication_slots` 需根据业务量预留（建议至少 5 个）。
    *   **命令示例**：
        ```sql
        -- 在 KingbaseES 中检查归档状态
        SELECT name, setting FROM sys_parameters WHERE name LIKE '%wal%';
        ```
    *   **预期结果**：`wal_level` 显示为 `replica` 或 `logical`，归档状态为 `on`。

## 二、主备集群全流程配置步骤

本章节将带你完成从创建同步用户到备库接管的全流程。请严格按照顺序操作，每一步的验证都至关重要。

### 步骤 1：创建流复制专用用户
在数据库迁移或兼容场景中，通常需要一个专门用于同步的账号。在 KingbaseES V9 中，我们可以参考 **[KingbaseES 在线体验实战：](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/Oracle迁移/其他/KingbaseES 在线体验实战：从零到 Oracle 兼容数据库全功能掌握)** 中的流程，创建具有 `REPLICATION` 权限的用户。

1.  登录主库超级用户（如 `system` 或 `kes`）。
2.  执行创建命令并设置强密码。
    ```sql
    -- 创建同步用户
    CREATE USER rep_user WITH REPLICATION LOGIN PASSWORD 'StrongPassword123!';
    ```
3.  **预期结果**：系统返回 `CREATE ROLE`，表示用户创建成功。

### 步骤 2：配置主库权限与白名单
KingbaseES V9 默认拒绝所有远程连接，必须修改 `KingbaseES.conf` 和 `sys_hba.conf` 文件。

1.  编辑主库的 `KingbaseES.conf`，确保 `listen_addresses = '*'`。
2.  编辑 `sys_hba.conf`，添加允许备库 IP 进行流复制的规则。
    ```text
    # 允许备库 IP 进行流复制
    host    replication     rep_user      <备库 IP>/32      md5
    ```
3.  重启主库使配置生效。
    ```bash
    sys_ctl restart -D /data/KingbaseES/data
    ```
4.  **预期结果**：主库服务重启成功，且 `sys_hba.conf` 规则已加载。

### 步骤 3：创建备库基础目录
备库不能直接运行，必须先通过 `sys_basebackup` 工具从主库拉取完整数据。

1.  停止备库上的 KingbaseES 服务（如果已启动）。
2.  清空备库的数据目录，确保无残留数据。
3.  使用 `sys_basebackup` 命令拉取数据。
    ```bash
    # 切换到 KingbaseES 操作系统用户执行
    sys_basebackup -h <主库 IP> -U rep_user -D /data/KingbaseES/data -Fp -Xs -P -R
    ```
    *   `-Fp`: 使用物理备份格式。
    *   `-Xs`: 包含当前 WAL 日志。
    *   `-R`: 自动生成 `standby.signal` 文件并配置 `primary_conninfo`。
4.  **预期结果**：命令执行完毕，显示进度条完成，备库目录下生成 `standby.signal` 文件和 `KingbaseES.auto.conf`。

### 步骤 4：启动备库并验证同步
备库启动后，会自动识别 `standby.signal` 并进入热备模式。

1.  启动备库服务。
    ```bash
    sys_ctl start -D /data/KingbaseES/data
    ```
2.  登录备库，检查同步状态。
    ```sql
    -- 在备库执行
    SELECT * FROM sys_stat_replication;
    ```
3.  **预期结果**：
    *   备库成功启动，无报错。
    *   `sys_stat_replication` 表中出现一条记录，`state` 字段显示为 `streaming`，表示数据正在实时同步。

## 三、验证方法与故障排查

配置完成后，必须通过实际业务操作验证同步的实时性和一致性。生产环境中，很多故障并非配置错误，而是网络抖动或资源争抢导致。

### 验证数据实时同步
1.  在主库插入一条测试数据。
    ```sql
    -- 主库
    INSERT INTO test_table (id, name) VALUES (1001, 'sync_test');
    COMMIT;
    ```
2.  在备库立即查询。
    ```sql
    -- 备库
    SELECT * FROM test_table WHERE id = 1001;
    ```
3.  **预期结果**：备库能立即查询到该条记录，且时间差在毫秒级。

### 生产环境常见故障排查
在实际运维中，你可能会遇到以下典型问题，请对照检查：

| 故障现象 | 可能原因 | 排查命令/方法 |
| :--- | :--- | :--- |
| **备库状态非 streaming** | 主备网络不通或配置错误 | 检查 `sys_hba.conf` 权限，使用 `ping` 和 `telnet` 测试网络 |
| **同步延迟高 (Lag)** | 磁盘 I/O 瓶颈或主库 WAL 生成过快 | 在备库执行 `SELECT sys_wal_lsn_diff(sys_current_wal_lsn(), replay_lsn) FROM sys_stat_replication;` |
| **主备断连** | 主库 WAL 日志被清理或归档失败 | 检查主库 `KingbaseES.log` 中的 WAL 归档错误，确认磁盘空间 |
| **权限拒绝 (Permission Denied)** | `sys_hba.conf` 未配置或密码错误 | 核对 `sys_hba.conf` 中的 IP 段和加密方式（md5/scram-sha-256） |

> **实操经验**：在生产环境中，曾遇到过因备库磁盘空间不足导致 WAL 归档失败，进而引发主备断连的案例。切勿仅关注数据库进程状态，务必使用 `df -h` 监控磁盘使用率，这是最容易被忽视的“隐形杀手”。

## 四、关键注意事项与避坑指南

在配置 KingbaseES V9 主备集群时，以下几个细节直接决定了系统的稳定性，请务必注意。

*   **时间同步至关重要**：主备节点的系统时间必须严格同步。如果时间偏差过大，可能导致流复制协议握手失败或日志校验错误。请使用 `ntpdate` 或 `chronyd` 确保两台服务器时间一致。
*   **禁止手动修改备库数据**：备库是只读节点。任何对备库数据的直接修改（如 `UPDATE`、`DELETE`）都会被 WAL 日志覆盖或导致主备状态不一致。如需修改，请在主库操作。
*   **配置文件差异**：KingbaseES V9 的配置文件名为 `KingbaseES.conf` 和 `sys_hba.conf`，请勿照搬其他数据库产品的路径配置，否则可能导致服务无法启动。
*   **版本一致性**：主库和备库的 KingbaseES V9 版本号、补丁级别必须完全一致。混用不同补丁版本可能导致二进制兼容性问题。
*   **归档策略**：确保主库的归档目录在备库启动前已创建并拥有正确的读写权限，否则备库无法拉取历史归档日志。

## 结语

通过上述步骤，你已经成功构建了基于 KingbaseES V9 的实时同步主备集群。这不仅是一个技术配置过程，更是保障业务连续性的关键防线。配置完成并非终点，建议你将上述验证命令和排查脚本固化到监控系统中，设置实时告警。

对于需要处理 Oracle 等异构数据库实时同步的场景，官方推荐使用 **[金仓 KFS 异构数据实时同步软件](https://www.kingbase.com.cn/product/details_552_584.html)**，它是对标 Oracle GoldenGate 的解决方案，支持多种数据库间的数据实时同步和复制。

记住，高可用系统的价值在于故障发生时的“无感切换”，而平时的演练与排查则是实现这一目标的基石。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考

## FAQ 段落

**Q: KingbaseES 主备同步延迟过高怎么办？**
A: 同步延迟通常由网络波动、磁盘 I/O 瓶颈或主库写入压力过大引起。首先检查主备节点间的网络延迟，确保在合理范围内。其次，检查备库所在磁盘的写入性能，若备库磁盘为机械硬盘或负载过高，建议升级至 SSD。此外，可临时调整主库的 `max_wal_senders` 参数限制并发连接数，减轻备库压力。若问题持续，需查看 `KingbaseES.log` 确认是否有 WAL 生成阻塞或归档失败记录。

**Q: 配置完主备后备库无法启动，报错权限拒绝？**
A: 这通常是因为 `sys_hba.conf` 配置不当或密码不匹配。请首先确认主库 `sys_hba.conf` 中已正确添加备库 IP 的流复制权限条目，且加密方式（如 md5）与备库 `KingbaseES.auto.conf` 中的配置一致。其次，检查备库操作系统用户（通常是 `KingbaseES`）对数据目录的读写权限，确保目录所有者为 `KingbaseES` 用户且权限为 700。最后，确认主备节点时间是否同步，时间偏差过大也会导致认证失败。

**Q: 生产环境中如何判断主备集群是否健康？**
A: 健康的 KingbaseES V9 主备集群应满足三个核心指标：一是备库 `sys_stat_replication` 表中的 `state` 字段必须为 `streaming`；二是备库回放位置（`replay_lsn`）与主库当前位置（`current_wal_lsn`）的差值应接近 0，即延迟极低；三是主库和备库的 `sys_stat_activity` 中无异常阻塞进程。建议编写脚本每分钟查询一次 `sys_wal_lsn_diff`，并设置阈值告警，以便在延迟超过 1 秒时立即介入处理。

**Q: KingbaseES 支持异构数据库（如 Oracle）实时同步吗？**
A: KingbaseES 原生支持基于 WAL 日志的物理流复制，主要用于同构集群的高可用。对于 Oracle 等异构数据库的实时同步，官方推荐使用金仓的数据迁移工具 KDTS（KingbaseES Data Transfer Service）或类似产品进行配置。这些工具支持将异构数据源的数据变更实时捕获并转换为 KingbaseES 可执行的 SQL 语句，实现异构数据源的双向或单向同步，具体实施需参考对应产品的配置文档。

**Q: 主库宕机后，备库如何自动接管？**
A: KingbaseES V9 原生流复制本身不包含自动故障切换（Failover）功能，需要配合高可用管理软件（如 KES RWC、KES TDC 或第三方集群软件）来实现。当主库宕机，管理软件会检测到主库不可达，自动将备库提升为主库，并修改 `KingbaseES.conf` 中的 `primary_conninfo` 指向新的主库。若未部署自动切换软件，需人工介入，在备库上删除 `standby.signal` 文件并重启服务，使其升级为读写主库。
