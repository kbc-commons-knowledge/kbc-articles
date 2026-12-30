# 金仓数据库：银行核心系统生产环境部署实战：主备集群配置与高可用调优全流程指南

围绕金仓数据库在实际项目中的应用，本文梳理了相关技术要点与实施经验，供技术团队参考。

![银行核心系统主备集群高可用架构示意图](https://dashscope-a717.oss-accelerate.aliyuncs.com/1d/4a/20260715/b2c23dbd/22458965-dR4mPLKH_3a9cffcfdbd2.png?Expires=1784138511&OSSAccessKeyId=LTAI5tPxpiCM2hjmWrFXrym1&Signature=YTaFLap13sBgRvaIk28M3B%2F32as%3D)

在银行核心系统生产环境中部署企业级数据库，首要前提是完成操作系统内核调优、网络延迟测试及存储 IOPS 达标验证，并具备 root 权限与数据库安装包。操作前需确保主备节点时间同步、防火墙策略已放行，且磁盘空间满足数据文件与归档日志的双倍增长需求。

本教程将引导你完成从基础环境检查到主备集群搭建，再到高可用参数调优的全流程操作。操作完成后，你将获得一个具备自动故障切换能力、基于同步复制且具备秒级恢复能力的高可用集群，能够支撑核心交易业务在单节点故障时实现快速恢复，确保业务连续性。

## 一、前置条件与环境准备

在开始配置之前，必须确保生产环境满足以下硬性指标，这是数据库稳定运行的基石。

### 1. 硬件与操作系统要求
- **操作系统**：推荐 CentOS 7.9 或国产主流操作系统（服务器版），内核版本不低于 3.10。
- **内存**：单节点建议 32GB 以上，核心库实例内存需根据业务量预留足够空间给共享缓冲区（shared_buffers）。
- **存储**：必须使用 SSD 或全闪存阵列，随机 IOPS 需达到高性能标准，延迟低于 1ms。
- **网络**：主备节点间内网延迟需低于 2ms，带宽不低于 10Gbps，确保日志传输不阻塞。

### 2. 软件安装包与权限
- **产品版本**：下载并验证企业级数据库安装包。
- **用户权限**：创建专用数据库用户用于安装，需配置 sudo 免密或 root 权限用于系统调优。
- **依赖库**：安装 libaio、gcc、make、perl 等基础开发工具。

> **注意**：严禁使用非官方推荐的操作系统版本或内核参数，否则可能导致数据库在高压下出现死锁或崩溃。

### 3. 系统内核调优
在操作系统层面，需针对数据库特性调整内核参数。

```bash
# 编辑 /etc/sysctl.conf
echo "fs.file-max = 6815744" >> /etc/sysctl.conf
echo "net.ipv4.ip_local_port_range = 9000 65500" >> /etc/sysctl.conf
echo "net.core.rmem_max = 134217728" >> /etc/sysctl.conf
echo "net.core.wmem_max = 134217728" >> /etc/sysctl.conf
echo "vm.swappiness = 1" >> /etc/sysctl.conf
echo "vm.overcommit_memory = 1" >> /etc/sysctl.conf
# 应用配置
sysctl -p
```

**预期结果**：执行 `sysctl -p` 后无报错，`vm.swappiness` 值为 1，确保系统极少使用 Swap 分区，避免数据库性能抖动。

## 二、主备集群配置操作流程

本章节基于数据库原生的流复制（Streaming Replication）技术构建主备集群，无需第三方中间件即可实现基础高可用。

### 1. 安装数据库主节点
在主节点服务器上执行安装脚本，注意选择“单机模式”安装。

```bash
# 解压并运行安装脚本
unzip Database_V9_R1.zip
cd Database_V9_R1
./install.sh --mode=standalone --instance_name=KES_PRIMARY
```

**预期结果**：安装程序提示"Installation completed successfully"，并在指定目录下生成实例文件。

### 2. 配置主节点（Primary）
编辑数据库配置文件，开启流复制功能。

```ini
# 数据库.conf 配置片段
listen_addresses = '*'
port = 54321
data_directory = '/home/KingbaseES/ES/V9/data/primary'
wal_level = replica
max_wal_senders = 10
max_replication_slots = 10
hot_standby = on
archive_mode = on
archive_command = 'cp %p /data/archive/%f'
```

> **关键点**：`wal_level` 必须设置为 `replica`，这是数据库支持流复制的必要条件。

随后创建复制用户：

```sql
-- 使用 sys 用户登录
CREATE USER replicator WITH REPLICATION LOGIN PASSWORD 'SecurePassword123!';
-- 授权权限
GRANT SELECT ON sys_tablespace TO replicator;
```

**预期结果**：SQL 执行成功，无报错信息，复制用户创建完成。

### 3. 配置备节点（Standby）
备节点无需创建数据库实例，直接通过 `sys_initdb` 或 `sys_basebackup` 初始化。

```bash
# 在主节点上执行备份命令
sys_basebackup -h <主节点IP> -U replicator -D /home/KingbaseES/ES/V9/data/standby -Fp -Xs -P -R
```

**参数说明**：
- `-R`：自动在备节点生成 `standby.signal` 文件，告知系统进入备节点模式。
- `-Xs`：包含 WAL 日志，确保数据一致性。

**预期结果**：备份过程显示进度条，结束后在备节点数据目录下生成 `standby.signal` 文件。

### 4. 启动备节点与集群配置
启动备节点服务，系统会自动检测 `standby.signal` 并连接到主节点进行同步。

```bash
# 在备节点启动服务
sys_ctl start -D /home/KingbaseES/ES/V9/data/standby
```

检查同步状态：

```sql
-- 在主节点查询
SELECT client_addr, state, sync_state, sync_priority FROM sys_stat_replication;
```

**预期结果**：`state` 显示为 `streaming`，`sync_state` 为 `synced`（若配置为同步复制），表示备节点已实时同步主节点数据。

## 三、高可用验证与故障切换测试

配置完成后，必须通过模拟故障验证集群的高可用能力。

### 1. 验证数据一致性
在业务写入数据后，分别在主备节点查询，确保数据完全一致。

```sql
-- 主节点写入
INSERT INTO sys_test_table (id, name) VALUES (1001, 'Test_Data');

-- 备节点查询
SELECT * FROM sys_test_table WHERE id = 1001;
```

**预期结果**：备节点能立即查询到主节点写入的数据，无延迟。

### 2. 模拟主节点故障切换
手动停止主节点服务，观察备节点是否自动提升为主节点（需配合数据库高可用组件或手动脚本实现，此处演示手动提升流程）。

```bash
# 停止主节点
sys_ctl stop -D /home/KingbaseES/ES/V9/data/primary

# 在备节点手动提升（若未配置自动接管）
sys_ctl promote -D /home/KingbaseES/ES/V9/data/standby
```

**预期结果**：备节点状态变为 `primary`，`standby.signal` 文件消失，应用可连接新主节点继续读写。

> **实操经验**：在银行核心场景下，单纯依赖流复制的自动切换可能存在“脑裂”风险。建议结合数据库高可用组件实现仲裁机制，确保切换的绝对安全性。参考 **百日稳跑+性能跃升！ComStar携手电科金仓打造金融核心系统升级典范** 中的实际案例，了解如何在金融核心系统中平衡高可用与数据一致性。

### 3. 性能与压力测试
使用 `sysbench` 或数据库自带的性能测试工具，模拟高并发交易场景。

```bash
# 运行简单读写测试
sysbench --mysql --db-driver=mysql --table-size=1000000 --threads=64 --time=60 --report-interval=1 run
```

**预期结果**：TPS（每秒事务数）稳定，无超时错误，主备切换期间业务中断时间控制在秒级。

## 四、关键注意事项与常见坑

### 1. 时间同步是核心隐患
数据库对时间同步极其敏感。主备节点时间偏差超过 1 秒可能导致复制中断或数据不一致。
- **对策**：必须部署 NTP 服务，并配置 `chronyd` 或 `ntpd` 进行毫秒级同步。

### 2. 网络分区与脑裂风险
生产环境中，网络抖动可能导致主备同时认为自己是主节点。
- **对策**：配置仲裁节点（Witness）或使用分布式组件，确保“多数派”原则生效。

### 3. 归档路径权限
`archive_command` 中指定的归档目录必须有正确的权限，否则会导致 WAL 日志堆积，主节点性能下降。
- **检查命令**：`ls -ld /data/archive`，确保数据库用户拥有写权限。

### 4. 内存参数调优
`shared_buffers` 默认值通常为 128MB，对于银行核心库严重不足。
- **建议**：设置为物理内存的 25%-30%，但需预留足够内存给操作系统和其他进程。

## 五、结语与下一步建议

完成上述步骤后，你已成功构建了一个基于企业级数据库的主备高可用集群。接下来，建议进行以下操作：
1.  **部署监控告警**：集成监控组件或 Prometheus 监控集群状态，配置主节点宕机自动告警。
2.  **制定容灾演练计划**：每季度进行一次真实的故障切换演练，验证恢复指标。
3.  **优化 SQL 性能**：分析慢查询日志，针对核心交易表建立合适的索引。

对于希望深入了解国产数据库在银行核心系统业务中如何赋能创新与升级的读者，可参考 **[国产数据库赋能银行系统创新与业务升级](https://www.kingbase.com.cn/news/details_584_21834.html)** 一文，获取更多关于自主可控数据库在金融领域的应用实践。
