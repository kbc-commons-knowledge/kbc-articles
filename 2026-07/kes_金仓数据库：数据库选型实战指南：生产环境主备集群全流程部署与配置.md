# 金仓数据库：数据库选型实战指南：生产环境主备集群全流程部署与配置

![金仓数据库生产环境主备集群高可用架构示意图](https://dashscope-a717.oss-accelerate.aliyuncs.com/1d/29/20260717/b2c23dbd/91574375-4HTcP0xy_3aefa6932b36.png?Expires=1784311400&OSSAccessKeyId=LTAI5tPxpiCM2hjmWrFXrym1&Signature=9GfbTljWZBNzHiOaMmoE47NBHAg%3D)

在着手部署生产环境主备集群前，请确保你已拥有至少两台配置一致的 Linux 服务器（建议内存 16GB+，CPU 8 核+），并已规划好静态 IP 地址、端口及数据库的安装目录。本指南将引导你完成从基础环境检查到主备切换验证的完整过程，最终你将获得一个高可用的数据库集群架构，具备自动故障检测和主备切换能力，确保核心业务数据在单节点故障时实现秒级恢复。

本教程基于主流数据库官方发布的高可用组件文档编写，针对生产场景的稳定性要求进行了优化。通过本操作，你将掌握利用数据库自带的高可用方案构建主备架构的核心技能，避免常见配置陷阱，为后续扩展更复杂的分布式架构打下坚实基础。

## 一、前置条件与环境准备

在开始部署前，必须确保底层环境满足数据库高可用集群运行的硬性指标。根据官方规格说明，生产环境主备集群对系统内核参数、网络延迟及存储性能有明确要求。

### 1. 硬件与系统资源要求
*   **操作系统**：推荐 CentOS 7.9、RedHat 8.0 或麒麟等主流 Linux 发行版。
*   **网络环境**：主备节点之间内网延迟需低于 1ms，且监听端口和复制端口双向互通。
*   **磁盘空间**：数据目录需预留至少 50GB 可用空间，且建议使用 SSD 或高性能 SAN 存储。
*   **时间同步**：所有节点必须配置 NTP 服务，确保时间误差在 1 秒以内，否则会导致主备切换失败或数据不一致。

### 2. 软件与权限准备
*   **安装包**：准备好数据库 V9 的安装包及高可用组件（如 KES RWC 或 KES TDC 相关组件，视具体部署模式而定）。
*   **系统用户**：创建专用数据库用户（如 `KingbaseES`），并赋予其 sudo 权限。
*   **目录权限**：确保数据目录、归档目录、日志目录的属主为 `KingbaseES` 用户，权限设置为 700。

> **注意事项**：切勿使用 root 用户直接运行数据库服务，这可能导致权限混乱甚至数据损坏。官方强烈建议创建专用系统用户进行运维操作。

## 二、主备集群部署操作流程

本章节将演示如何在一主一备的架构下，完成数据库 V9 的部署与高可用配置。

### 1. 基础环境配置
首先，在两台服务器（Master 和 Slave）上执行系统参数优化。

```bash
# 修改 sysctl.conf 参数，提升文件描述符限制
sysctl -w fs.file-max=2097152
sysctl -w vm.swappiness=1
sysctl -w vm.overcommit_memory=1

# 修改 ulimit.conf 限制
echo "KingbaseES soft nofile 65536" >> /etc/security/limits.d/KingbaseES.conf
echo "KingbaseES hard nofile 65536" >> /etc/security/limits.d/KingbaseES.conf
```

**预期结果**：执行 `sysctl -a | grep file-max` 确认参数生效，且 `ulimit -n` 显示 65536。

### 2. 安装数据库 V9 软件
在 Master 节点上解压安装包并执行安装脚本。

```bash
# 切换到 KingbaseES 用户
su - KingbaseES

# 执行安装（以静默模式为例，需提前准备 response 文件）
./install.bin -i -f /path/to/kingbase_response_file.txt
```

安装过程中，确保选择“标准安装”模式，并指定数据目录路径。

**预期结果**：安装完成后，在 `/home/KingbaseES/KingbaseES` 目录下生成软件目录，在 `/home/KingbaseES/data` 生成数据目录。

### 3. 初始化主库实例
在 Master 节点上初始化数据库实例。

```bash
# 使用 initdb 工具初始化
/home/KingbaseES/KingbaseES/server/bin/initdb -D /home/KingbaseES/data -U system -E UTF-8
```

**预期结果**：提示"database system is ready to accept connections"，并在数据目录下生成 `KingbaseES.conf` 和 `sys_hba.conf`。

### 4. 配置主库与启动服务
编辑 `KingbaseES.conf` 开启归档和流复制功能。

```bash
# 编辑配置文件
vim /home/KingbaseES/data/KingbaseES.conf

# 设置关键参数
wal_level = replica
max_wal_senders = 3
wal_keep_size = 1GB
archive_mode = on
archive_command = 'cp %p /home/KingbaseES/archive/%f'
listen_addresses = '*'
```

启动主库服务：
```bash
/home/KingbaseES/KingbaseES/server/bin/KingbaseES -D /home/KingbaseES/data
```

**预期结果**：服务启动成功，通过 `ps -ef | grep KingbaseES` 可看到相关进程。

### 5. 配置备库并同步数据
在 Slave 节点上执行相同的安装步骤，然后使用 `sys_basebackup` 进行全量备份。

```bash
# 在 Slave 节点执行备份
/home/KingbaseES/KingbaseES/server/bin/sys_basebackup -h <Master_IP> -D /home/KingbaseES/data -U system -P -Fp -Xs -R
```

**预期结果**：进度条显示 100%，并在数据目录下自动生成 `standby.signal` 文件和 `recovery.conf`（或 `KingbaseES.auto.conf`）。

### 6. 启动备库与高可用监控
启动备库实例：
```bash
/home/KingbaseES/KingbaseES/server/bin/KingbaseES -D /home/KingbaseES/data
```

**预期结果**：备库启动后，通过日志观察，确认其开始从主库接收 WAL 日志，状态显示为"standby"。

> **独特见解**：在实际运维中，许多 DBA 容易忽略 `sys_basebackup` 参数 `-R` 的作用。该参数会自动生成 `standby.signal` 文件，这是数据库识别备库身份的关键。若手动创建该文件，需确保权限正确，否则备库将尝试作为主库启动导致冲突。

## 三、集群验证与故障切换测试

部署完成后，必须通过一系列验证步骤确认集群的高可用性。

### 1. 数据同步验证
在主库创建测试表并插入数据，在备库查询确认。

```sql
-- 主库操作
CREATE TABLE test_sync (id INT, name VARCHAR(50));
INSERT INTO test_sync VALUES (1, 'KingbaseES');

-- 备库查询
SELECT * FROM test_sync;
```

**预期结果**：备库能立即查询到主库插入的数据，证明流复制正常工作。

### 2. 主备角色验证
检查主备节点的当前角色状态。

```sql
-- 主库
SELECT sys_is_in_recovery();
-- 返回 false

-- 备库
SELECT sys_is_in_recovery();
-- 返回 true
```

**预期结果**：主库返回 false，备库返回 true，表明角色区分正确。

### 3. 故障切换演练（模拟）
手动停止主库服务，观察备库是否自动接管。

```bash
# 停止主库
/home/KingbaseES/KingbaseES/server/bin/sys_ctl stop -D /home/KingbaseES/data
```

**预期结果**：
1.  备库日志中会出现"promoting to primary"相关记录。
2.  原备库自动提升为主库，并开始接受写入请求。
3.  若配置了 VIP（虚拟 IP），VIP 应漂移至新主库。

## 四、关键注意事项与常见坑点

在生产环境部署过程中，以下细节极易引发故障，请务必关注。

*   **防火墙配置**：务必关闭或放行主备节点间的所有通信端口（54321, 54322 等）。数据库的流复制对网络稳定性要求极高，防火墙拦截会导致复制中断。
*   **归档目录权限**：归档目录必须由 `KingbaseES` 用户拥有，且权限不能过于宽松（如 777），否则可能导致 WAL 文件无法写入，进而引发主库挂起。
*   **时间同步**：主备节点时间差超过 1 秒会导致复制延迟警告，甚至触发脑裂。务必配置 NTP 服务。
*   **配置文件命名**：数据库的配置文件名为 `KingbaseES.conf`。混淆不同产品的配置文件可能导致配置不生效。
*   **版本一致性**：主备节点必须安装完全相同的数据库 V9 版本（包括小版本号），否则无法建立复制连接。

> **常见故障**：若备库启动后无法同步，检查 `KingbaseES.auto.conf` 中的 `primary_conninfo` 参数，确保主库的用户名和密码配置正确，且 `sys_hba.conf` 中允许该用户进行流复制连接。

## 结语

完成上述步骤后，你已成功构建了一个基于数据库 V9 的生产级主备集群。这不仅提升了系统的可用性，也为后续向 KES RWC（读写分离集群）或 KES TDC（分布式集群）演进奠定了坚实基础。

建议下一步进行压力测试，模拟高并发写入场景，观察主备切换时的 RTO（恢复时间目标）是否满足业务 SLA 要求。同时，结合 KMonitor 或 KOPS 等运维管理平台，建立自动化的监控告警机制，确保集群长期稳定运行。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考

## FAQ

**Q: 数据库主备集群切换失败怎么办？**
A: 切换失败通常由网络中断、WAL 日志缺失或权限问题引起。首先检查备库日志中是否有"cannot connect to primary"或"WAL segment missing"错误。确认主备节点时间同步，检查 `sys_hba.conf` 中是否允许复制用户连接。若主库已宕机且无备份，需检查归档目录是否完整。建议优先使用官方提供的故障诊断工具分析，避免手动强制切换导致数据不一致。

**Q: 部署数据库主备集群需要多久？**
A: 在标准的两台服务器环境下，完成从系统初始化到主备切换验证的全流程通常需要 1-2 小时。其中环境准备（系统参数、防火墙）约 30 分钟，软件安装与初始化约 20 分钟，数据同步时间取决于数据量大小（GB 级数据通常需 5-10 分钟），最后的验证测试约 15 分钟。具体时长受网络带宽、磁盘 I/O 性能及数据量影响，建议预留充足时间进行调试。

**Q: 数据库 V9 支持几主几备的架构？**
A: 数据库默认支持一主一备架构，这是最基础且常用的高可用模式。通过 KES RWC 组件，可以扩展为一主多备（通常支持 1 主 3 备或 1 主 5 备），实现读写分离和负载均衡。对于更复杂的场景，可结合 KES TDC 实现多活或分布式架构。具体支持数量取决于集群组件版本和硬件资源，建议根据业务负载需求规划，避免过度配置。

**Q: 主备切换后数据会丢失吗？**
A: 在配置为同步复制（synchronous_commit = on）模式下，主库在收到备库确认前不会提交事务，因此理论上可实现 RPO=0，无数据丢失。但在异步复制（默认模式）下，若主库突然宕机，可能丢失少量未传输的 WAL 日志。建议关键业务开启同步复制模式，并定期测试切换流程，确保数据一致性符合业务要求。

**Q: 为什么备库无法启动？**
A: 备库无法启动常见原因包括：1. `standby.signal` 文件缺失或权限错误；2. `KingbaseES.conf` 中 `wal_level` 参数设置不正确；3. 主库未开启流复制功能；4. 备库数据目录权限不属于 `KingbaseES` 用户。请检查日志文件中的具体报错信息，优先确认 `sys_is_in_recovery()` 函数状态及网络连通性。
