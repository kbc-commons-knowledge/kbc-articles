# 金仓数据库：数据库故障自切换实战：生产环境高可用集群配置与故障排查全流程

结合金仓数据库的落地实践，本文对核心概念、操作步骤与验证方法进行了系统整理。

![文章示意图](http://192.168.0.139:8001/images/ef6204675ab1.png)


在生产环境中，数据库的连续性直接关系到业务系统的生死存亡。对于使用电科金仓（原人大金仓）KingbaseES V9 的 DBA 和运维人员而言，构建一个具备自动故障检测与切换能力的高可用集群，是保障业务 7×24 小时不间断运行的核心手段。本教程旨在帮助你从零开始，完成 KingbaseES 读写分离集群的搭建，并深入掌握[主备自动切换的底层逻辑](https://docs.kingbase.com.cn/cn/KES-V9R1C10/administration/troubleshooting/高可用)与故障排查技巧。

通过本实操，你将掌握如何配置主备节点以实现数据实时同步，如何调整心跳检测参数以平衡故障发现速度与网络抖动误判，以及如何在主节点宕机后验证备节点的自动接管能力。最终，你将获得一个能够抵御单点硬件或软件故障、实现秒级故障恢复（RTO）的数据库高可用架构，在配置同步复制等严格条件下可实现极低 RPO，确保在面对突发状况时业务透明无感知。

## 一、前置条件与环境准备

在开始配置之前，请确保你的生产环境满足以下基础条件。KingbaseES V9 的高可用集群通常基于流复制机制构建，要求节点间具备低延迟的网络连接。

1.  **硬件与操作系统要求**：
    *   至少两台服务器（一台作为 Primary 主库，一台或多台作为 Standby 备库）。
    *   操作系统建议为 CentOS 7.6+、Ubuntu 18.04+ 或国产麒麟/统信操作系统，确保内核版本稳定。
    *   主机间时间必须同步（建议配置 NTP 服务），时钟偏差过大会导致心跳检测异常。

2.  **软件与权限**：
    *   已安装 KingbaseES V9 数据库软件，且各节点版本必须完全一致。
    *   拥有 `root` 权限用于修改系统参数，拥有 `kingbase` 数据库用户权限用于执行集群配置。
    *   确保各节点间通过 SSH 密钥认证实现免密登录，这是集群监控程序（sys_monitor）执行切换脚本的前提。

3.  **网络配置**：
    *   关闭防火墙或开放数据库端口（如默认端口 54321）及心跳检测端口。
    *   确保主备节点间网络连接稳定，高延迟会显著增加脑裂风险。

## 二、操作步骤：构建高可用集群

本节将以“一主一备”架构为例，演示如何配置流复制并启用自动故障切换功能。

### 步骤 1：配置 Primary 节点（主库）

首先在主库节点上创建用于流复制的专用用户，并修改 `kingbase.conf` 以允许远程连接和开启归档。

```bash
# 切换到 kingbase 用户
su - kingbase

# 登录数据库创建复制用户
ksql -U system -W your_password
CREATE USER repl_user REPLICATION LOGIN CONNECTION LIMIT 1 PASSWORD 'repl_password';
\q
```

接着，修改主库的 `kingbase.conf` 文件：

```ini
# 允许监听所有 IP
listen_addresses = '*'

# 开启 WAL 归档，这是备库同步数据的基础
archive_mode = on
archive_command = 'cp %p /data/kingbase/archive/%f'

# 设置最大流复制连接数
max_wal_senders = 10

# 设置 WAL 保留量，确保备库能拉取到数据
wal_keep_size = 1GB
```

**预期结果**：主库配置生效，重启数据库后，`kingbase.conf` 中的参数被正确加载。

### 步骤 2：配置 Standby 节点（备库）

在备库节点上，使用 `sys_rdsync` 工具（或 `rsync`）将主库的数据目录完整同步到备库。这是构建集群最关键的一步，确保数据起点一致。

```bash
# 停止备库数据库服务
sys_ctl stop -D /data/kingbase/data

# 清空备库数据目录（务必谨慎操作）
rm -rf /data/kingbase/data/*

# 从主库同步数据（假设主库 IP 为 192.168.1.10）
sys_rdsync -h 192.168.1.10 -U kingbase -P your_password /data/kingbase/data /data/kingbase/data
```

同步完成后，在备库创建 `recovery.conf`（V9 版本中通常合并配置或生成 standby.signal 文件，具体视子版本而定，以下以标准流复制配置为例）：

```ini
# 在备库的 kingbase.conf 或专用配置文件中添加
primary_conninfo = 'host=192.168.1.10 port=54321 user=repl_user password=repl_password'
recovery_target_timeline = 'latest'
# 开启自动恢复
hot_standby = on
```

**预期结果**：备库数据目录与主库一致，且配置了指向主库的连接信息。

### 步骤 3：启动集群与验证同步

1.  启动主库数据库。
2.  启动备库数据库。
3.  在主库上检查备库连接状态：

```sql
SELECT client_addr, state, sync_state FROM sys_stat_replication;
```

**预期结果**：`state` 显示为 `streaming`，`sync_state` 显示为 `async` 或 `sync`，表明备库正在从主库拉取 WAL 日志，数据同步正常。

### 步骤 4：配置自动故障切换（Failover）

金仓数据库的高可用依赖于集群监控组件。你需要配置 `sys_monitor` 或相关的 HA 脚本。

1.  **配置心跳检测**：在集群配置文件中设置心跳超时时间（`heartbeat_interval`）和重试次数。如果监控程序长时间收不到 Primary 的心跳，将触发选举。
2.  **配置切换脚本**：编写一个 Shell 脚本，用于在主库宕机时，将 Standby 提升为新的 Primary。

```bash
#!/bin/bash
# failover.sh 示例逻辑
# 1. 验证当前节点是否为备库
# 2. 停止备库服务
# 3. 修改 kingbase.conf 去掉 standby 相关配置
# 4. 启动数据库，使其成为新的主库
# 5. 更新集群配置信息
```

在 `kingbase.conf` 或集群管理配置中启用自动切换功能，并指定上述脚本路径。

**预期结果**：集群配置保存，监控进程启动，开始监听主库状态。

## 三、验证方法：故障切换实战

配置完成后，必须通过模拟故障来验证高可用机制是否生效。

1.  **正常业务验证**：
    在主库写入数据：
    ```sql
    INSERT INTO test_table VALUES (1, 'test_data');
    ```
    在备库查询：
    ```sql
    SELECT * FROM test_table;
    ```
    **预期结果**：备库能立即查到最新数据，证明流复制实时生效。

2.  **故障切换验证**：
    使用 `kill -9` 强制终止主库进程，模拟主库服务器宕机。
    ```bash
    pkill -9 kingbase
    ```
    观察集群监控日志（通常在 `$SYSLOGDIR` 或 `log` 目录下），查看是否检测到主库失联。
    随后检查备库日志，确认是否执行了提升操作。
    连接原备库 IP：
    ```sql
    SELECT sys_is_in_recovery();
    ```
    **预期结果**：`sys_is_in_recovery()` 返回 `f` (false)，表明该节点已提升为新的主库，业务连接可正常写入。

## 四、注意事项与常见坑

在高可用集群运维中，以下细节决定了系统的稳定性：

1.  **脑裂（Split-Brain）风险**：
    如果网络分区导致主备双方都认为自己是对方的主库，会导致数据不一致。
    **对策**：合理设置 `heartbeat_interval` 和 `failover_timeout`，并在生产环境中使用仲裁节点（Quorum）或第三方集群管理软件来辅助判断。

2.  **数据丢失阈值（RPO）**：
    异步复制模式下，主库提交事务后若立即宕机，最后几秒的数据可能未同步到备库。
    **对策**：对数据一致性要求极高的场景，建议配置同步复制（Synchronous Replication），但这会牺牲一定的写入性能。

3.  **时钟同步**：
    如果主备服务器时间偏差超过心跳间隔，会导致误判故障。
    **对策**：务必配置 NTP 服务，确保各节点时间误差在毫秒级。

4.  **监控权限**：
    集群监控程序需要足够的权限访问数据库状态文件和日志。
    **对策**：确保运行监控进程的账户对数据库数据目录有读权限，对日志目录有写权限。

## 结语

完成 KingbaseES V9 高可用集群的配置与故障切换验证后，你的数据库系统已具备抵御单点故障的能力。下一步建议是引入 KES OPS 或 KEMCC 等集中运维平台，对集群状态进行可视化监控和告警管理。此外，定期演练[故障切换流程](https://bbs.kingbase.com.cn/knowledge/kes/高可用集群/主备与读写分离集群/故障处理/集群故障分析案例)，熟悉切换脚本的修改与回滚机制，是保障生产环境长期稳定运行的最佳实践。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准
