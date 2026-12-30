# 金仓数据库：Kingbase FlySync部署：网络与库故障自愈实操

围绕金仓数据库在实际项目中的应用，本文梳理了相关技术要点与实施经验，供技术团队参考。

![文章示意图](http://192.168.0.139:8001/images/73f88d728742.png)

本文旨在指导运维工程师在部署电科金仓异构数据同步软件[Kingbase FlySync](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)（简称KFS）时，如何通过高可用配置实现网络波动或数据库实例故障后的自动恢复与断点续传。通过本指南，您可以掌握KFS在企业版环境下的核心自愈能力配置，确保在链路中断或服务重启后，数据同步能够无缝衔接，避免人工介入重启进程，保障业务连续性。

## 1. 操作目标

### 1.1 目标概述
本次操作的核心目标是构建具备**故障自愈能力**的数据同步链路。我们将配置KFS以应对源端数据库到KFS、KFS到目标端数据库等关键链路的网络中断，以及数据库实例本身的宕机与恢复。通过合理的参数设置，实现故障后的自动重连和数据断点续传，确保数据不丢失、不重复。

### 1.2 适用环境
- **操作系统**：主流Linux发行版（如CentOS 7/8, Ubuntu 18.04/20.04等）。
- **数据库环境**：源端支持多种主流关系型数据库，目标端为KingbaseES或其他支持的目标库。
- **KFS版本**：本指南基于KFS企业版特性编写，重点演示高可用（HA）与断点续传配置。

## 2. 环境准备

### 2.1 系统与环境要求
在部署前，请确保服务器满足以下基础条件：
- **内存与CPU**：建议至少2核4G以上，若涉及大规模数据同步，需根据吞吐量评估资源。
- **网络连通性**：源端、目标端及KFS节点间需保持基础TCP/IP连通性，特别是RMI端口（默认11000/11001）和KUFL端口（默认3112）需互通。
- **时间同步**：所有节点需配置NTP时间同步，避免日志时间戳混乱影响故障排查。

### 2.2 前置检查清单
- [ ] 确认防火墙已放行KFS所需端口（11000, 11001, 3112, 8089, 8090, 8091等）。
- [ ] 确认源端数据库已创建同步专用用户，并赋予相应读取权限。
- [ ] 确认目标端KingbaseES数据库实例运行正常，且已创建目标Schema。
- [ ] 准备KFS安装包及License文件（license.dat）。

## 3. 安装部署（基于企业版）

### 3.1 安装 KFS 软件
KFS的安装过程相对标准化，主要涉及解压、初始化配置及服务注册。

1. **解压安装包**
   将安装包上传至服务器，并解压到指定目录。
   ```bash
   tar -zxvf kfs_install_package.tar.gz -C /opt/kfs/
   ```

2. **初始化配置**
   在安装用户（如`kfs`）的 `$HOME` 目录下创建 `flysync.ini` 配置文件。这是KFS的核心配置入口，所有关键参数均在此定义。
   ⚠️ **警告**：请勿随意修改配置文件权限，确保安装用户拥有读写权限。

3. **验证配置**
   使用 `fspm` 工具校验配置文件的语法正确性。
   ```bash
   fspm validate
   ```
   预期结果：若配置无误，命令将返回验证通过信息；若有误，请根据提示修正 `flysync.ini`。

4. **安装服务**
   执行安装命令，将KFS注册为系统服务。
   ```bash
   fspm install
   ```

5. **部署 License**
   将购买的 `license.dat` 文件复制到KFS的安装目录中。
   ```bash
   cp license.dat /opt/kfs/install/
   ```

6. **启动服务**
   启动KFS核心服务。
   ```bash
   replicator start
   ```

### 3.2 验证安装状态
启动后，检查服务状态是否为在线。
```bash
fsrepctl services
```
预期结果：应看到服务状态显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志 `fsrepsvc.log`。

## 4. 配置步骤：启用高可用与自愈

### 4.1 关键配置文件解析
KFS的自愈能力依赖于 `flysync.ini` 中的高可用（HA）参数及恢复重试参数。以下是关键配置段落的解析。

```ini
[defaults]
# 安装目录与脚本
install-directory=/opt/kfs/install
profile-script=~/.bash_profile

# RMI端口，用于服务间通信
rmi-port=11000

# 启用HA集群模式
repl_ha_cluster_mode=true

# 目标端本地集群配置（KFS节点间）
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=10.10.3.72:8081::100
repl_ha_local_cluster_node_id=10.10.3.72:8081::100

# 源端主集群配置（源DB到源KFS）
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=10.10.3.71:8081::100
```

### 4.2 配置自动重连与断点续传参数
为了实现故障后的自动恢复，必须配置重试策略。**这些参数决定了KFS在检测到连接断开后，尝试重新连接的最大次数、间隔时间及重置时间。**

在 `flysync.ini` 的对应数据源段（如 `[mysql_master]` 或 `[kes_slave]`）中添加或修改以下参数：

```ini
# 自动恢复最大尝试次数
repl_auto_recovery_max_attempts=30

# 每次尝试恢复的延迟间隔（示例值，可根据网络状况调整）
repl_auto_recovery_delay_interval=60s

# 重置恢复计数的间隔时间
repl_auto_recovery_reset_interval=300s
```
⚠️ **注意**：`repl_auto_recovery_max_attempts` 默认为30，`repl_auto_recovery_delay_interval` 默认为60s，`repl_auto_recovery_reset_interval` 默认为300s。若需调整，请确保数值合理，避免频繁重试导致日志膨胀或资源耗尽。

### 4.3 配置源端与目标端连接信息
确保源端和目标端的连接参数正确，包括主机、端口、用户及密码。

```ini
[mysql_master]
role=master
master=10.10.3.71
members=10.10.3.71
kufl-port=3112
replication-host=192.168.1.100
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
# 启用异构主库支持
enable-heterogeneous-master=true
# 过滤规则，仅同步指定库表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

## 5. 验证测试：故障自愈实操

### 5.1 场景一：网络故障自愈验证
本场景模拟源端DB到源端KFS之间的网络链路中断。

1. **模拟网络中断**
   在源端数据库服务器或KFS节点上，使用 `iptables` 阻断相关端口通信。
   ```bash
   # 示例：阻断源DB到KFS的KUFL端口通信
   iptables -A OUTPUT -p tcp --dport 3112 -j DROP
   ```
   预期结果：KFS日志 `fsrepsvc.log` 中应出现连接超时或断开的错误信息，同步状态可能暂时变为 `OFFLINE`。

2. **恢复网络**
   清除iptables规则，恢复网络连通性。
   ```bash
   iptables -F
   ```

3. **验证自动重连**
   观察KFS状态。
   ```bash
   fsrepctl services
   ```
   预期结果：在配置的重试时间内，KFS应自动重新建立连接，状态恢复为 `state: ONLINE`，并继续同步中断期间产生的新数据。

### 5.2 场景二：数据库实例故障自愈验证
本场景模拟源端或目标端数据库实例宕机后恢复。

1. **模拟数据库宕机**
   停止源端或目标端数据库服务。
   ```bash
   # 以KingbaseES为例
   sys_ctl stop -D /path/to/data
   ```

2. **恢复数据库**
   重新启动数据库服务。
   ```bash
   sys_ctl start -D /path/to/data
   ```

3. **验证断点续传**
   在数据库恢复期间，在源端插入测试数据。
   检查目标端数据是否完整同步。
   预期结果：KFS在检测到数据库不可用后进入等待恢复状态，一旦数据库上线，KFS自动重连，并从断点处继续同步，**确保插入的测试数据不丢失、不重复**。

### 5.3 数据一致性校验
通过比对源端和目标端的记录数或关键业务数据，确认同步完整性。
```sql
-- 在源端和目标端分别执行
SELECT COUNT(*) FROM target_table;
```
若数量一致且无报错，则验证通过。

## 6. 常见问题

### Q：故障恢复后数据是否重复？
A：KFS企业版支持断点续传机制。在数据库重启或主备切换后，KFS会基于日志位点（LSN/SCN）从断点处继续同步，**不会重复传输已确认提交的数据**，也不会丢失中断期间产生的新数据。

### Q：自动重连需要多长时间？
A：自动重连的时间取决于配置的 `repl_auto_recovery_delay_interval` 和 `repl_auto_recovery_max_attempts`。默认情况下，KFS会每隔60秒尝试一次，最多尝试30次。实际重连耗时还受网络状况和数据库启动速度影响，**具体恢复时间需结合现场网络环境评估**。

### Q：标准版是否支持断点续传？
A：根据当前证据，**断点续传及同步软件故障自动恢复特性主要面向KFS企业版**。标准版的具体功能支持情况，建议联系厂商确认当前版本的详细许可协议。

### Q：磁盘空间不足会导致自愈失败吗？
A：是的。KFS在恢复过程中需要写入日志（如 `fsrepsvc.log`, `replicator-user.log`）及临时数据。若磁盘空间不足，可能导致服务无法启动或同步中断，从而**影响自愈能力的正常发挥**。建议配置磁盘监控告警。

### Q：如何查看故障恢复的详细日志？
A：主要查看以下日志文件：
- `fsrepsvc.log`：服务核心日志，包含连接状态、HA切换信息。
- `failure_record_file.log`：故障记录文件。
- `replicator-user.log`：同步任务详细日志。
使用 `tail -f` 命令实时监控这些日志，可观察 `state: ONLINE` 的变化及错误堆栈。

## 7. 最佳实践

### 7.1 监控与告警建议
- **状态监控**：部署监控工具（如Prometheus + Grafana）采集KFS服务的 `state` 字段。当状态变为 `OFFLINE` 或 `ERROR` 时，立即触发告警。
- **延迟监控**：监控 `appliedLatency` 指标，若延迟持续升高，可能预示网络拥塞或数据库性能瓶颈，需及时介入。

### 7.2 性能优化建议
- **合理配置重试参数**：在广域网高延迟环境下，可适当增加 `repl_auto_recovery_delay_interval`，避免因网络抖动导致频繁重试消耗资源。
- **HA节点规划**：HA集群至少包含2台物理机器加1个虚拟节点，确保仲裁机制有效。**虚拟节点仅参与选主，不承载同步负载**，以最大化同步性能。
- **定期清理日志**：配置日志轮转策略，防止 `fsrepsvc.log` 等文件过大占用磁盘空间，影响系统稳定性。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。
