# 金仓数据库：融合数据库生产环境部署与主备集群配置实战指南

围绕金仓数据库在实际项目中的应用，本文梳理了相关技术要点与实施经验，供技术团队参考。

![融合数据库生产环境部署与主备集群配置实战指南](https://dashscope-a717.oss-accelerate.aliyuncs.com/1d/52/20260708/b2c23dbd/47202267-xQqRDFKT_5bc097132ad5.png?Expires=1783558493&OSSAccessKeyId=LTAI5tPxpiCM2hjmWrFXrym1&Signature=sQcYnp6%2B3MgLdoLHLBDNDQ%2B9Yyo%3D)

在开始部署之前，你需要确保手头拥有至少三台配置一致的 Linux 服务器（建议内存 16GB+，CPU 8 核+），并已规划好 KingbaseES V9 的安装路径、数据目录以及专用的数据库账号。本操作的前提是服务器网络互通且防火墙已放行 KingbaseES 默认端口（通常为 54321），同时需提前准备好 `kingbase` 用户权限的 root 提权脚本。

完成本指南的操作后，你将获得一个经过生产级加固的 KingbaseES V9 单机数据库实例，并成功搭建起一套基于流复制的主备（Primary-Replica）高可用集群。最终，你将具备在主库发生故障时，通过自动化脚本或手动指令在秒级内完成故障转移的能力，确保业务连续性得到保障。

## 一、环境准备与前置检查

在正式安装软件之前，环境的一致性直接决定了后续主备同步的稳定性。请务必按照以下步骤完成基础环境的“体检”。

1.  **操作系统与内核优化**
    确保服务器运行在 CentOS 7/8 或麒麟 V10 等电科金仓官方认证的操作系统上。需调整内核参数以支持高并发连接，特别是 `fs.file-max` 和 `net.core.somaxconn`。
    *   **预期结果**：系统内核参数配置生效，无报错。
    *   **操作命令**：
        ```bash
        # 临时生效
        sysctl -w fs.file-max=65536
        sysctl -w net.core.somaxconn=65535
        # 永久生效需修改 /etc/sysctl.conf
        ```

2.  **用户与权限配置**
    创建专用的 `kingbase` 用户用于安装和运行数据库，严禁使用 root 直接运行数据库进程。
    *   **预期结果**：创建成功，且该用户属于 `kingbase` 组。
    *   **操作命令**：
        ```bash
        groupadd kingbase
        useradd -g kingbase -m -d /home/kingbase -s /bin/bash kingbase
        echo "kingbase:kingbase" | chpasswd
        ```

3.  **时间同步与主机名**
    生产环境必须保证所有节点时间严格同步，否则会导致主备复制延迟或心跳检测失败。
    *   **预期结果**：所有节点时间误差在 1 秒以内。
    *   **操作命令**：
        ```bash
        # 检查时间同步状态
        chronyc sources -v
        # 设置主机名（需修改 /etc/hostname 和 /etc/hosts）
        hostnamectl set-hostname node-primary
        ```

> **注意**：在电科金仓的实测案例中，曾有多次因 NTP 时间漂移导致主备节点出现“脑裂”现象，务必在部署前完成时间同步配置。

## 二、KingbaseES V9 安装与单机部署

本步骤将完成主库的完整安装。请确保安装介质（ISO 或 RPM 包）已上传至服务器。

1.  **解压安装包并执行安装**
    使用 `kingbase` 用户登录，解压安装包并运行安装脚本。
    *   **预期结果**：安装程序启动，无依赖缺失报错。
    *   **操作命令**：
        ```bash
        su - kingbase
        tar -xvf KingbaseES_V9_R1_Linux_x86_64.tar.gz
        cd KingbaseES_V9_R1_Linux_x86_64
        ./setup.sh
        ```
    *   **配置要点**：在安装向导中，选择“自定义安装”，安装路径建议设为 `/opt/Kingbase/ES/V9`，数据目录设为 `/opt/Kingbase/Data`。

2.  **初始化数据库实例**
    安装完成后，使用 `sys_ctl` 工具初始化数据库实例。
    *   **预期结果**：`initdb` 执行成功，生成 `data` 目录下的系统文件。
    *   **操作命令**：
        ```bash
        /opt/Kingbase/ES/V9/server/bin/sys_ctl -D /opt/Kingbase/Data initdb
        ```

3.  **配置监听与连接参数**
    编辑 `kingbase.conf` 文件，开启监听并配置主备复制参数。
    *   **预期结果**：配置生效，主库可接受连接。
    *   **操作命令**：
        ```bash
        vi /opt/Kingbase/Data/kingbase.conf
        # 修改以下关键项：
        listen_addresses = '*'
        port = 54321
        wal_level = replica
        max_wal_senders = 10
        max_replication_slots = 10
        ```

4.  **启动数据库服务**
    使用 `sys_ctl` 启动数据库实例。
    *   **预期结果**：数据库状态显示为 `running`。
    *   **操作命令**：
        ```bash
        /opt/Kingbase/ES/V9/server/bin/sys_ctl -D /opt/Kingbase/Data start
        ```

## 三、主备集群（流复制）配置实战

主备集群是电科金仓数据库高可用方案的核心，通过物理流复制实现数据实时同步。

1.  **配置主库复制权限**
    在主库的 `sys_hba.conf` 中，允许备库 IP 进行复制连接。
    *   **预期结果**：备库 IP 被加入白名单，类型设为 `replication`。
    *   **操作命令**：
        ```bash
        vi /opt/Kingbase/Data/sys_hba.conf
        # 添加一行：
        host    replication    kingbase    192.168.1.100/32    trust
        ```

2.  **创建复制用户**
    在主库创建用于同步数据的专用用户。
    *   **预期结果**：用户创建成功，拥有 `REPLICATION` 权限。
    *   **操作命令**：
        ```bash
        /opt/Kingbase/ES/V9/server/bin/ksql -U kingbase -d postgres
        CREATE USER replicator WITH REPLICATION LOGIN PASSWORD 'strong_password';
        \q
        ```

3.  **配置备库并创建基线备份**
    在备库节点，使用 `sys_basebackup` 工具从主库拉取完整数据。
    *   **预期结果**：备库数据目录包含主库的完整数据文件。
    *   **操作命令**（在备库执行）：
        ```bash
        rm -rf /opt/Kingbase/Data/*
        /opt/Kingbase/ES/V9/server/bin/sys_basebackup -h 192.168.1.10 -U replicator -D /opt/Kingbase/Data -Fp -Xs -P
        ```

4.  **启用备库同步模式**
    在备库的 `kingbase.conf` 中配置 `primary_conninfo`，并创建 `standby.signal` 文件以标识为备库。
    *   **预期结果**：备库进入 `hot_standby` 模式，开始接收主库 WAL 日志。
    *   **操作命令**：
        ```bash
        # 编辑 kingbase.conf
        vi /opt/Kingbase/Data/kingbase.conf
        # 设置连接信息
        primary_conninfo = 'host=192.168.1.10 port=54321 user=replicator password=strong_password'
        # 创建信号文件
        touch /opt/Kingbase/Data/standby.signal
        # 启动备库
        /opt/Kingbase/ES/V9/server/bin/sys_ctl -D /opt/Kingbase/Data start
        ```

> **实操经验**：在配置 `primary_conninfo` 时，务必确保主库的 `wal_level` 为 `replica` 或更高，否则备库启动后会立即报错并退出。这是新手最容易忽略的“隐形坑”。

## 四、验证集群健康状态

部署完成后，必须通过多维度验证主备同步是否正常工作。

1.  **检查连接状态**
    分别登录主库和备库，查看连接状态。
    *   **预期结果**：主库可读写，备库仅可读（除系统表外）。
    *   **操作命令**：
        ```bash
        # 主库查询
        /opt/Kingbase/ES/V9/server/bin/ksql -U kingbase -c "SELECT * FROM sys_stat_replication;"
        # 备库查询（应显示为备库模式）
        /opt/Kingbase/ES/V9/server/bin/ksql -U kingbase -c "SELECT sys_is_in_recovery();"
        ```

2.  **验证数据同步延迟**
    在主库插入测试数据，观察备库是否实时同步。
    *   **预期结果**：备库查询结果与主库一致，延迟为 0 或毫秒级。
    *   **操作命令**：
        ```bash
        # 主库插入
        INSERT INTO test_table (id, name) VALUES (1, 'test_data');
        # 备库查询（需在备库执行）
        SELECT * FROM test_table WHERE id = 1;
        ```

3.  **故障切换测试（可选）**
    手动停止主库服务，验证备库是否能自动或手动提升为主库（需配合第三方工具如 KOPS 或脚本实现，此处仅验证基础切换逻辑）。
    *   **预期结果**：备库状态变为 `primary`，业务连接可切换至新主库。

## 五、关键注意事项与避坑指南

在操作过程中，以下细节直接决定生产环境的稳定性，请务必仔细阅读。

*   **网络策略限制**：电科金仓数据库的主备复制对网络延迟非常敏感。确保主备节点间的网络延迟低于 10ms，且防火墙未拦截 `54321` 端口及 `sys_log` 相关端口。
*   **配置文件差异**：`kingbase.conf` 和 `sys_hba.conf` 在修改后必须执行 `sys_ctl reload` 生效，切勿直接重启数据库，以免业务中断。
*   **版本一致性**：主备节点的 KingbaseES V9 版本必须完全一致（包括补丁号），否则会导致流复制无法建立或数据损坏。
*   **WAL 日志管理**：生产环境中需配置 `archive_mode` 和 `archive_command`，定期归档 WAL 日志，防止磁盘空间被日志占满导致数据库挂起。
*   **权限隔离**：`replicator` 用户仅用于复制，严禁在备库进行写操作，否则会导致集群状态异常。

## 结语

恭喜你完成了电科金仓 KingbaseES V9 的生产环境部署与主备集群搭建。至此，你的数据库基础设施已具备高可用基础。接下来，建议你结合电科金仓自带的 KMonitor 监控工具配置告警策略，并制定详细的故障演练计划，定期验证主备切换流程的可靠性，确保在真实故障发生时能够从容应对。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考

## FAQ

**Q: 主备集群配置后备库无法启动，报错找不到 WAL 文件怎么办？**
A: 这通常是因为主备节点版本不一致或 `kingbase.conf` 配置错误。请检查主库 `wal_level` 是否设为 `replica`，备库 `primary_conninfo` 中的密码和 IP 是否正确。若版本不一致，必须升级备库至与主库完全相同的 KingbaseES V9 版本。此外，检查备库数据目录权限，确保 `kingbase` 用户拥有读写权限。

**Q: 如何验证主备同步是否真的在运行，而不仅仅是启动成功？**
A: 登录主库执行 `SELECT * FROM sys_stat_replication;`，观察 `sent_lsn` 和 `write_lsn` 是否持续变化且数值接近。若数值停滞，说明同步中断。同时，在主库创建表并插入数据，立即在备库查询，若数据未同步，需检查网络连通性及防火墙策略，特别是 54321 端口是否被拦截。

**Q: 生产环境中主库宕机，备库如何快速切换为主库？**
A: 基础流复制模式下，需手动将备库的 `standby.signal` 文件删除，并执行 `sys_ctl promote` 命令将其提升为主库。但在生产高可用场景，建议结合电科金仓的 KOPS 或第三方 HA 软件（如 Pacemaker）实现自动故障转移。手动切换时，务必确认备库数据无丢失风险，且网络已恢复稳定。

**Q: KingbaseES V9 的主备集群支持跨机房部署吗？**
A: 支持。电科金仓数据库的主备集群基于物理流复制，理论上支持跨网络部署。但跨机房部署时，网络延迟会显著增加，可能导致同步延迟增大。建议配置异步复制模式或调整 `synchronous_commit` 参数以平衡数据一致性与性能，同时需确保主备节点间网络带宽充足。

**Q: 安装过程中提示缺少依赖库，如何解决？**
A: 电科金仓数据库依赖特定的系统库，如 `libaio`、`readline` 等。请确保操作系统已安装这些基础包。在 CentOS 上可执行 `yum install -y libaio readline`。若仍报错，请检查安装介质的完整性，并确认操作系统内核版本是否在官方支持列表中，避免使用非标准裁剪版系统。
