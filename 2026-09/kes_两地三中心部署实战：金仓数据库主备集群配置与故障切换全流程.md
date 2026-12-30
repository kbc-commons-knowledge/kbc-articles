# 两地三中心部署实战：金仓数据库主备集群配置与故障切换全流程

金仓数据库在实际业务中如何落地？本文结合具体场景，整理了关键逻辑、实施步骤与参考建议。

![文章示意图](http://192.168.0.139:8001/images/48c33a9e81c1.png)


在构建高可用、高容灾的企业级数据底座时，两地三中心（Two-Site Three-Data-Center）架构已成为金融、电信及关键基础设施行业的标准实践。对于运维人员和DBA而言，如何基于电科金仓（原人大金仓）KingbaseES 实现跨地域的主备集群配置，并确保在极端故障下实现自动故障切换，是保障业务连续性的核心挑战。本文旨在通过实操指南，帮助读者掌握从环境准备、集群部署、参数调优到容灾演练的全流程操作，最终构建一个具备自动故障转移能力且运维可视化的双活或主备容灾体系。

通过本教程，你将能够：
1.  **明确前置条件**：了解两地三中心架构对网络、硬件及KingbaseES版本的硬性要求。
2.  **掌握核心配置**：学会配置KingbaseES主备集群，特别是将切换模式从手动调整为自动，以实现故障自愈。
3.  **执行成功验证**：通过具体的SQL命令和日志检查，验证主备同步状态及切换功能的有效性。
4.  **规避常见风险**：识别网络延迟、时钟同步及配置不一致等常见坑点，确保生产环境稳定性。

## 一、 前置条件与准备

在开始部署之前，必须确保基础环境满足两地三中心架构的高可用要求。KingbaseES 提供了强大的集群管理能力，但其稳定性高度依赖于底层环境的规范性。

### 1. 环境与网络要求
*   **节点规划**：至少需要3个数据库节点，分别位于中心A（主中心）、中心B（备中心）和中心C（灾备中心）。建议中心A部署主库（Primary）和1个备库（Standby），中心B部署1个备库，中心C部署1个备库。
*   **网络延迟**：两地三中心对网络延迟敏感。建议根据业务RPO/RTO要求及复制模式评估网络延迟，通常同城数据中心之间延迟建议较低，异地数据中心之间延迟需评估业务容忍度（具体取决于RTO/RPO要求）。
*   **防火墙配置**：确保所有节点间KingbaseES默认端口（通常为5432或自定义端口）及repmgr管理端口互通。

### 2. 软件与权限
*   **操作系统**：推荐CentOS 7.9+、RedHat 8+ 或 Ubuntu 20.04+。确保所有节点时间同步（NTP/Chrony），时钟偏差需控制在毫秒级，避免主备心跳检测误判。
*   **KingbaseES版本**：统一使用 **KingbaseES V8/V9系列**。确保所有节点安装相同的版本号及补丁级别，避免版本差异导致的兼容性故障。
*   **系统权限**：建议使用专用用户（如 `kingbase`）运行数据库服务，并具备sudo权限以执行重启服务等操作。
*   **依赖组件**：安装 `repmgr` 工具集，它是KingbaseES集群管理的核心组件，负责节点发现、主备同步及故障切换。

### 3. 目录结构准备
在每个节点上创建一致的目录结构，例如：
```bash
# 以kingbase用户执行
mkdir -p /data/kingbase/data
mkdir -p /data/kingbase/archive
chown -R kingbase:kingbase /data/kingbase
```

## 二、 操作步骤：主备集群配置与自动切换设置

本节以“中心A主库 + 中心B备库 + 中心C备库”为例，演示如何配置集群并开启自动故障切换。

### 步骤 1：初始化主库（Primary）并配置基础参数

在中心A的节点上，初始化KingbaseES数据库实例，并配置 `kingbase.conf` 以支持流复制和归档。

```bash
# 切换到kingbase用户
su - kingbase

# 初始化数据库（假设使用initdb脚本）
initdb -D /data/kingbase/data -E UTF8 --locale=C

# 编辑 kingbase.conf
vi /data/kingbase/data/kingbase.conf

# 添加或修改以下关键参数：
# 1. 监听所有IP
listen_addresses = '*'
# 2. 开启归档，用于备库恢复
wal_level = replica
archive_mode = on
archive_command = 'cp %p /data/kingbase/archive/%f'
# 3. 允许最大连接数（根据业务量调整）
max_connections = 200
# 4. 预写日志同步模式，两地三中心建议 sync 或 on 以确保数据不丢失
synchronous_standby_names = '*'
```

**预期结果**：主库成功初始化，`kingbase.conf` 中WAL归档和复制参数配置无误，主库可正常启动。

### 步骤 2：启动主库并创建复制用户

启动主库，并创建一个具有 replication 权限的专用用户，供备库连接主库同步数据。

```bash
# 启动主库
sys_ctl start -D /data/kingbase/data

# 连接数据库
ksql -U system -d testdb -h 127.0.0.1

# 创建复制用户（替换为你的实际密码）
CREATE USER repuser WITH REPLICATION PASSWORD 'StrongPassword123!';
```

**预期结果**：主库启动成功，`repuser` 创建成功，具备复制权限。

### 步骤 3：部署并配置备库（Standby）

在中心B和中心C的节点上，使用 `sys_basebackup` 从主库拉取数据，构建备库。

```bash
# 在中心B节点执行
# 1. 清空备库数据目录（如果是全新初始化）
rm -rf /data/kingbase/data/*

# 2. 从主库拉取数据（替换为主库IP）
sys_basebackup -h <Primary_IP> -U repuser -D /data/kingbase/data -Fp -Xs -P -R

# 3. 注意：-R 参数会自动生成 standby.signal 和 postgresql.auto.conf
# 如果手动配置，需确保 standby.signal 文件存在
touch /data/kingbase/data/standby.signal
```

**预期结果**：备库数据目录结构与主库一致，且包含 `standby.signal` 文件，表明该实例将作为备库运行。

### 步骤 4：配置 repmgr 集群管理

这是实现“自动故障切换”的关键步骤。需要在每个节点上配置 `repmgr.conf`。

```ini
# 在每个节点的 /etc/repmgr.conf 中配置（示例为中心A主库）
# 注意：每个节点的 node_id, node_name, connection_string 必须唯一且正确

node_id=1
node_name='primary_node_a'
connection_string='host=192.168.1.10 user=kingbase dbname=testdb'
data_dir='/data/kingbase/data'
log_file='/data/kingbase/log/repmgr.log'

# 关键配置：设置切换模式为 automatic
# 默认为 manual，必须改为 automatic 才能实现故障自动拉起
failover='automatic'
promote_command='/opt/kingbase/ES/V9/bin/repmgr standby promote'
follow_command='/opt/kingbase/ES/V9/bin/repmgr standby follow'
```

**预期结果**：所有节点配置完成，`failover` 参数设置为 `automatic`。

### 步骤 5：注册节点并建立集群

在主库上执行注册命令，将主库和备库加入同一个集群。

```bash
# 在主库（中心A）执行
repmgr primary register

# 在备库（中心B）执行
repmgr standby register --primary-host=192.168.1.10

# 在备库（中心C）执行
repmgr standby register --primary-host=192.168.1.10
```

**预期结果**：所有节点在 `repmgr` 系统中注册成功，集群拓扑结构建立完毕。

## 三、 验证方法

配置完成后，必须通过以下步骤验证集群状态及自动切换功能。

### 1. 检查集群状态

在主库上执行以下命令，查看集群拓扑：

```bash
repmgr cluster show
```

**预期结果**：
*   输出表格中应包含所有3个节点。
*   Primary节点状态为 `running`，Role为 `primary`。
*   Standby节点状态为 `running`，Role为 `standby`，且 `upstream_node` 指向Primary。
*   无红色警告或错误信息。

### 2. 验证数据同步

在主库创建测试表并插入数据：

```sql
CREATE TABLE test_sync (id int, info text);
INSERT INTO test_sync VALUES (1, 'hello kingbase');
```

在备库查询：

```sql
SELECT * FROM test_sync;
```

**预期结果**：备库能立即或短时间内查询到主库插入的数据，证明流复制正常。

### 3. 模拟故障与自动切换

**警告**：此操作仅建议在测试环境或非业务高峰期进行。

1.  停止主库服务：`sys_ctl stop -D /data/kingbase/data`
2.  立即执行 `repmgr cluster show` 或在备库查看日志。

**预期结果**：
*   备库应自动检测到主库失联。
*   由于配置了 `failover='automatic'`，一个备库（通常是最先进的）会自动提升为新的 Primary。
*   集群状态中，原Primary显示为 `failed` 或 `disconnected`，新Primary显示为 `primary`。
*   业务连接字符串指向新Primary后，服务应自动恢复。

## 四、 注意事项与常见坑

### 1. 网络分区与脑裂风险
*   **问题**：在网络不稳定时，可能出现“脑裂”，即两个节点都认为自己应该是主库。
*   **对策**：确保 `repmgr.conf` 中 `quorum` 设置合理。在两中心架构中，建议配置仲裁节点或调整 `node_rejoin_after` 策略。

### 2. 时钟同步
*   **问题**：时钟偏差超过阈值会导致心跳检测失败，引发误切换。
*   **对策**：所有节点必须配置统一的NTP源，并定期校验时间偏差。

### 3. 归档路径权限
*   **问题**：备库恢复时需要读取主库的WAL归档文件。
*   **对策**：确保 `/data/kingbase/archive` 目录对所有参与集群的用户可读可写，且网络文件系统（如NFS）挂载稳定。

### 4. 配置文件一致性
*   **问题**：手动修改 `kingbase.conf` 后未重启或重新加载，导致配置未生效。
*   **对策**：修改配置后，务必执行 `SELECT sys_reload_conf();` 或重启服务，并使用 `repmgr cluster show` 验证。

> **声明**：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准
