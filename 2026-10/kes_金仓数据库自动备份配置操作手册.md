# 金仓数据库自动备份配置操作手册

本文以金仓数据库为背景，围绕常见业务场景梳理技术思路、实施路径与注意事项。

![文章示意图](http://192.168.0.139:8001/images/e5695e68c07f.png)


在数字化转型的进程中，时序数据（如物联网传感器读数、金融交易流水、设备运行日志）的体量呈指数级增长。对于使用电科金仓 KingbaseES 的企业而言，数据的安全性是业务连续性的基石。本手册旨在指导 DBA 和运维人员，在 Linux 环境下为 KingbaseES 数据库配置基于 `sys_dump` 工具的自动化逻辑备份。通过配置系统级定时任务，你将实现无需人工干预的定期数据快照，确保在发生人为误操作或逻辑错误时，能够以最小的时间窗口（RPO）快速恢复数据，保障业务系统的稳定运行。

执行本手册后，你将掌握如何编写备份脚本、配置环境变量以及设置 Cron 定时任务。最终，你将拥有一个每天（或指定频率）自动执行、记录日志并保留指定数量历史备份文件的自动化备份体系。这不仅符合企业数据治理中关于“定期备份、可恢复”的合规要求，也能显著降低因数据丢失带来的潜在业务风险。请注意，本操作针对的是逻辑备份场景，适用于大多数常规业务库的定期保护；若需针对硬件故障进行物理级别的高可用容灾，需结合 [KingbaseES OPS](https://www.kingbase.com.cn/news/details_584_21912.html) 或第三方存储快照方案另行配置。

## 第一部分：前置条件

在开始配置自动备份之前，请确保你的操作环境满足以下要求。这些条件是保证备份脚本能够顺利执行且备份文件有效的先决条件。

1.  **环境准备**
    *   **操作系统**：推荐使用 CentOS 7 或更高版本的 Linux 发行版。
    *   **数据库版本**：目标数据库为 **KingbaseES V9** 标准版或企业版。
    *   **备份主机**：建议将备份文件存储在与数据库实例分离的另一台服务器或独立的存储挂载点上，以防止数据库服务器磁盘损坏导致数据双重丢失。
    *   **网络连通性**：如果备份在远程主机执行，需确保备份主机能通过 SSH 或内部网络访问数据库主机。

2.  **权限要求**
    *   **操作系统用户**：建议使用专门的运维账户（如 `backup_user`），或者使用数据库安装用户（如 `kingbase`）。若使用 `root` 执行，需确保后续切换用户权限正确。
    *   **数据库权限**：执行备份的用户必须拥有对应数据库的 `SUPERUSER` 权限或具备 `pg_read_all_data` 角色权限，以便读取所有表结构及数据。
    *   **目录权限**：备份目标目录必须对执行备份的用户拥有读写权限。

3.  **软件依赖**
    *   **sys_dump 工具**：确认 `$KINGBASE_HOME/bin` 目录下存在 `sys_dump` 可执行文件。这是金仓数据库自带的逻辑备份工具，支持并发访问下的数据一致性备份。
    *   **Cron 服务**：确认系统已安装并启用了 `crond` 服务，用于调度定时任务。
    *   **SSH 密钥（可选）**：若备份在远程执行，需配置 SSH 免密登录，避免交互式输入密码导致脚本中断。

## 第二部分：操作步骤

本部分将分步指导你完成从备份脚本编写到定时任务配置的全过程。

### 步骤 1：规划备份目录与保留策略

首先，创建用于存储备份文件的目录，并定义备份文件的命名规范。合理的命名有助于后续识别备份时间和版本。

1.  创建备份目录：
    ```bash
    sudo mkdir -p /data/kingbase_backups
    sudo chown -R kingbase:kingbase /data/kingbase_backups
    ```
    *预期结果*：系统返回无错误信息，且 `/data/kingbase_backups` 目录存在，所有者为 `kingbase` 用户。

2.  创建日志目录，用于记录每次备份的执行情况：
    ```bash
    sudo mkdir -p /var/log/kingbase_backups
    sudo chown -R kingbase:kingbase /var/log/kingbase_backups
    ```
    *预期结果*：日志目录创建成功，确保后续脚本写入日志文件时不会因权限问题报错。

### 步骤 2：编写自动化备份脚本

创建一个 Shell 脚本，封装 `sys_dump` 命令，并加入错误处理和日志记录功能。

1.  使用编辑器创建脚本文件 `auto_backup.sh`：
    ```bash
    vi /opt/kingbase_scripts/auto_backup.sh
    ```

2.  输入以下脚本内容（请根据实际环境修改注释中的变量）：

    ```bash
    #!/bin/bash

    # === 配置区域 ===
    # 请根据实际安装路径修改 KINGBASE_HOME，通常指向安装根目录
    export KINGBASE_HOME="/opt/Kingbase/ES/V9" 
    export PATH=$KINGBASE_HOME/bin:$PATH
    DB_NAME="testdb" # 要备份的数据库名称
    DB_PORT=54321  # 请根据实际数据库端口修改
    BACKUP_DIR="/data/kingbase_backups"
    LOG_DIR="/var/log/kingbase_backups"
    LOG_FILE="$LOG_DIR/backup_$(date +%Y%m%d).log"
    TIMESTAMP=$(date +%Y%m%d_%H%M%S)
    BACKUP_FILE="$BACKUP_DIR/${DB_NAME}_${TIMESTAMP}.dmp"
    RETENTION_DAYS=7 # 保留最近7天的备份

    # === 执行备份 ===
    echo "[$(date)] 开始备份数据库: $DB_NAME" >> $LOG_FILE

    # 使用 sys_dump 进行逻辑备份
    # -U: 用户名
    # -h: 主机地址
    # -p: 端口号
    # -F: 输出格式 (c 表示自定义归档格式，推荐用于后续还原)
    # -f: 输出文件路径
    # --no-password: 如果配置了 .pgpass 或使用环境变量，可避免交互输入密码
    # 注意：实际生产中建议配置 .pgpass 文件或使用环境变量 KINGBASE_PGPASSWORD

    sys_dump -U kingbase -h 127.0.0.1 -p $DB_PORT -Fc -f "$BACKUP_FILE" "$DB_NAME" 2>> $LOG_FILE

    # 检查退出状态
    if [ $? -eq 0 ]; then
        echo "[$(date)] 备份成功: $BACKUP_FILE" >> $LOG_FILE
    else
        echo "[$(date)] 备份失败! 请检查日志: $LOG_FILE" >> $LOG_FILE
        exit 1
    fi

    # === 清理旧备份 ===
    echo "[$(date)] 开始清理 $RETENTION_DAYS 天前的旧备份..." >> $LOG_FILE
    find "$BACKUP_DIR" -name "${DB_NAME}_*.dmp" -mtime +$RETENTION_DAYS -delete
    echo "[$(date)] 清理完成" >> $LOG_FILE
    ```

3.  赋予脚本执行权限：
    ```bash
    chmod +x /opt/kingbase_scripts/auto_backup.sh
    ```
    *预期结果*：脚本具备可执行权限，后续可直接运行。

### 步骤 3：配置数据库认证（免密登录）

为了避免脚本在运行时需要交互式输入密码，需配置 `pgpass` 文件或使用环境变量。推荐配置 `pgpass`。

1.  切换到数据库安装用户（如 `kingbase`）：
    ```bash
    su - kingbase
    ```

2.  创建 `.pgpass` 文件：
    ```bash
    vi ~/.pgpass
    ```

3.  添加一行配置，格式为 `主机:端口:数据库:用户名:密码`：
    ```text
    127.0.0.1:54321:testdb:kingbase:YourStrongPassword123
    ```

4.  设置文件权限为仅所有者可读：
    ```bash
    chmod 600 ~/.pgpass
    ```
    *预期结果*：当脚本以 `kingbase` 用户运行时，`sys_dump` 将自动读取此文件，无需手动输入密码。

### 步骤 4：配置 Cron 定时任务

最后，将备份脚本添加到系统的定时任务调度器中。

1.  编辑当前用户的 Crontab：
    ```bash
    crontab -e
    ```

2.  添加以下行，表示每天凌晨 2 点执行备份：
    ```cron
    0 2 * * * /opt/kingbase_scripts/auto_backup.sh
    ```

3.  保存并退出编辑器。

*预期结果*：系统提示 `crontab: installing new crontab`，表示定时任务已成功注册。

## 第三部分：验证方法

配置完成后，必须立即验证备份功能是否正常，不要等到灾难发生才进行测试。

1.  **手动触发测试**
    立即手动执行一次脚本，观察是否有报错：
    ```bash
    /opt/kingbase_scripts/auto_backup.sh
    ```
    检查 `/data/kingbase_backups/` 目录下是否生成了新的 `.dmp` 文件，且文件大小大于 0。

2.  **检查日志文件**
    查看 `/var/log/kingbase_backups/` 下的日志，确认没有 `ERROR` 或 `FATAL` 级别的报错：
    ```bash
    cat /var/log/kingbase_backups/backup_$(date +%Y%m%d).log
    ```
    *预期结果*：日志末尾显示 `备份成功` 且无异常堆栈信息。

3.  **验证备份可恢复性（关键步骤）**
    逻辑备份的价值在于可恢复。建议在测试环境中创建一个新库，尝试恢复刚才的备份：
    ```bash
    # 创建测试库
    # 注意：请根据实际 KingbaseES 版本确认创建用户和数据库的标准命令（如 createuser/createdb 或 sys_createuser/sys_createdb）
    sys_createuser testdb_restore
    sys_createdb -U kingbase -h 127.0.0.1 -p $DB_PORT testdb_restore

    # 执行恢复
    sys_restore -U kingbase -h 127.0.0.1 -p $DB_PORT -d testdb_restore /data/kingbase_backups/testdb_*.dmp
    ```
    恢复成功后，查询关键表数据，确认数据完整性。

## 第四部分：注意事项

在执行和维护自动备份过程中，请密切关注以下关键点，以避免常见陷阱。

> **⚠️ 性能影响提示**
> `sys_dump` 是逻辑备份工具，在备份大型数据库时会产生一定的 CPU 和 I/O 开销。虽然它不阻塞其他用户写入，但会占用网络带宽和磁盘空间。**最佳实践**是选择业务低峰期（如凌晨）执行备份，并监控数据库负载。若发现备份导致主库响应变慢，可考虑增加备份并行度或调整 `sys_dump` 的并行参数（如果版本支持）。

> **⚠️ 密码安全提示**
> `.pgpass` 文件中包含明文密码。请确保该文件权限严格设置为 `600`，且仅数据库安装用户可访问。严禁将 `.pgpass` 文件提交到版本控制系统（如 Git）中。

> **⚠️ 空间管理提示**
> 自动备份脚本中包含清理旧备份的逻辑。请定期检查 `/data/kingbase_backups` 所在磁盘的剩余空间。如果磁盘空间不足，`sys_dump` 可能会因无法写入而失败，且 Cron 任务通常不会自动重试。建议配置磁盘空间监控告警。

> **⚠️ 版本兼容性提示**
> `sys_dump` 生成的备份文件通常具有高版本向下兼容的特性，但**低版本无法恢复高版本生成的备份**。请确保恢复环境使用的 KingbaseES 版本不低于备份时的版本。建议在升级数据库前，先进行一次全量备份。

## 结语

通过本手册的操作，你已经成功为金仓数据库构建了第一道数据防线。自动化备份是数据库运维中最基础也最重要的工作之一。然而，备份只是手段，恢复才是目的。

**下一步建议：**
1.  **定期演练恢复**：建议每季度至少进行一次真实的恢复演练，验证备份文件的有效性，并记录恢复所需时间（RTO），以评估当前备份策略是否满足业务连续性要求。
2.  **监控集成**：将备份脚本的日志接入现有的监控平台（如 Zabbix 或 Prometheus），设置“备份失败”或“备份文件过大/过小”的告警规则，实现被动防御向主动监控的转变。
3.  **多副本策略**：对于核心业务数据，建议在完成本地自动备份后，通过 `rsync` 将备份文件同步至异地或对象存储，构建异地容灾能力。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准
