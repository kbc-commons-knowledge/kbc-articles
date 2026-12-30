# 金仓数据库Clusterware部署命令详解：KingbaseES集群配置与实战指南

本文以金仓数据库为背景，围绕常见业务场景梳理技术思路、实施路径与注意事项。

![文章示意图](http://192.168.0.139:8001/images/1c703a047e25.png)


在数字化转型的关键阶段，数据库的高可用性（High Availability, HA）与业务连续性是企业架构设计的核心考量。对于正在评估或部署电科金仓（原人大金仓）KingbaseES集群的DBA与运维人员而言，掌握从单机环境到集群架构的快速部署路径，是确保业务系统稳健运行的第一步。本文旨在通过详实的命令示例与实战步骤，帮助技术团队完成KingbaseES读写分离集群或高可用集群的基础构建，明确从环境准备、节点配置到服务启动的全流程操作规范。

通过本指南的操作，你将能够在一主一备或主备多节点架构中，成功部署[金仓数据库集群环境](https://docs.kingbase.com.cn/cn/KES-V9R1C10/availability/rwc/CLI_Installation/Cluster_Setup)。预期结果是：主节点（Primary）正常提供读写服务，备节点（Standby）保持数据同步并在主节点故障时具备自动或手动切换能力，从而消除单点故障，提升系统整体的容灾水平与扩展能力。

## 一、 前置条件：环境与权限准备

在开始任何集群部署操作之前，必须确保底层基础设施与软件环境满足金仓数据库的运行要求。这不仅是安装的前提，更是保障集群稳定性的基石。

### 1.1 硬件与操作系统规划
金仓数据库KingbaseES集群支持广泛的国产架构与主流Linux平台。请确认你的服务器环境符合以下要求：
*   **架构支持**：LoongArch、Feiteng、Sw64、Kunpeng、Mips64等国产架构，以及x86_64平台。
*   **操作系统**：Kylin V10（银河麒麟）、CentOS、UOS等主流Linux发行版。
*   **节点数量**：集群至少需要两台服务器（一主一备）。建议集群节点总数不超过8个，以保证管理效率与同步性能。

### 1.2 网络与存储规划
*   **IP地址**：为主机（Primary）和备机（Standby）分别分配静态IP。若需配置虚拟IP（VIP）以实现故障自动转移，需额外规划一个VIP地址。
*   **存储容量**：数据目录的磁盘容量应按业务数据容量的1.5倍进行规划，预留空间用于WAL日志、临时文件及未来增长。
*   **目录隔离**：强烈建议将数据文件目录（Data Directory）与其他数据库配置目录独立划分。这可以降低单个文件目录满载对整个数据库系统的影响，提升IO性能。

### 1.3 软件与环境准备
*   **单机安装**：集群部署前，必须在每台服务器上预先安装好KingbaseES单机版数据库。
*   **用户权限**：使用专用的数据库管理员用户（如`kingbase`或`root`，视安装策略而定）执行安装与配置命令。
*   **License文件**：确保拥有有效的KingbaseES License文件，并放置在集群各节点可访问的路径下。

> **注意**：请确保所有节点的时间同步（NTP），时间差异过大会导致集群心跳检测异常，进而引发脑裂或切换失败。

## 二、 操作步骤：KingbaseES集群配置实战

以下以搭建一主一备（1 Primary + 1 Standby）集群为例，详细说明部署流程。假设主机IP为`10.10.8.217`，备机IP为`10.10.8.208`，数据库安装路径为`/opt/Kingbase/ES/data`。

### 步骤 1：配置主机（Primary）参数

在主节点服务器上，修改`kingbase.conf`以启用流复制并配置监听。

```bash
# 进入数据库配置目录
cd /opt/Kingbase/ES/data

# 备份原配置文件
cp kingbase.conf kingbase.conf.bak

# 编辑配置文件
vi kingbase.conf
```

在`kingbase.conf`中，确保或添加以下关键配置：

```ini
# 监听所有IP，允许集群节点连接
listen_addresses = '*'

# 开启WAL日志归档，这是流复制的基础
wal_level = replica
archive_mode = on
archive_command = 'cp %p /opt/Kingbase/ES/data/archive/%f'

# 配置最大流复制连接数
max_wal_senders = 10

# 配置主节点IP（用于备节点连接）
# 若使用集群管理工具，请参照对应版本文档
```

**预期结果**：配置保存后，主节点已开启WAL归档功能，并准备接受来自备节点的连接请求。

### 步骤 2：初始化备节点（Standby）

金仓数据库提供便捷的工具来初始化备节点数据目录，确保主备数据一致。在主节点上执行以下命令，将主节点数据同步到备节点。

```bash
# 在主节点上执行，将数据同步到备机的指定目录
# 命令示例：ksql或专用同步工具
# 假设备机数据目录为 /opt/Kingbase/ES/data_standby

# 使用kingbase自带的同步工具（具体命令依版本工具链而定，此处以通用逻辑为例）
# 确保备机已安装KingbaseES并创建好空的数据目录
```

*注：在KingbaseES中，通常使用`ksql`或集群管理脚本进行初始化。若使用手动流复制，需使用`sys_rmpgdata`或类似工具将主库数据拷贝至备库目录，并生成`standby.signal`或`recovery.conf`（视版本而定，部分版本采用`kingbase.conf`中的`standby_mode`参数）。*

更通用的操作方式是配置备节点的`kingbase.conf`：

```ini
# 在备节点 10.10.8.208 上编辑 kingbase.conf
standby_mode = 'on'
primary_conninfo = 'host=10.10.8.217 port=54322 user=kingbase password=YourPassword'
```

**预期结果**：备节点配置了`standby_mode = 'on'`，并知晓如何连接主节点获取WAL流。

### 步骤 3：启动集群服务

按照“先备后主”或“先主后备”的顺序启动数据库服务，建议先启动备节点，再启动主节点，以减少主节点启动时的同步压力。

```bash
# 在备节点 (10.10.8.208) 上启动
sys_ctl start -D /opt/Kingbase/ES/data_standby -l standby.log

# 在主节点 (10.10.8.217) 上启动
sys_ctl start -D /opt/Kingbase/ES/data -l primary.log
```

**预期结果**：两个节点的服务进程均处于运行状态（Running），日志中无报错信息。

### 步骤 4：配置高可用切换（可选但推荐）

若使用KingbaseES集群软件，需通过[集群管理工具](https://docs.kingbase.com.cn/cn/KES-V9R1C10/availability/rwc/Database_Operation/Cluster_Operations)注册节点并配置VIP漂移策略。若为简单主备，需配置脚本或使用第三方HA工具（如Keepalived）。

```bash
# 示例：使用金仓自带的集群管理命令（假设已安装集群组件）
# 注册主节点
kes_cluster add node primary --host 10.10.8.217 --port 54322

# 注册备节点
kes_cluster add node standby --host 10.10.8.208 --port 54322

# 启动集群管理
kes_cluster start
```

**预期结果**：集群管理器识别到主备两个节点，并建立监控关系。

## 三、 验证方法：确认集群状态

部署完成后，必须通过多维度验证确保集群工作正常。

### 3.1 检查进程状态
在任意节点执行：
```bash
ps -ef | grep kingbase
```
**预期结果**：应看到主节点和备节点的相关进程（如`kingbase`、`syslogger`、`walreceiver`等）均正常运行。

### 3.2 检查数据同步状态
登录主节点数据库，查询同步状态：
```sql
-- 登录主节点
ksql -U kingbase -d testdb

-- 执行查询
SELECT client_addr, state, sync_state FROM pg_stat_replication;
```
**预期结果**：`client_addr`显示备节点IP（10.10.8.208），`state`为`streaming`，`sync_state`为`sync`或`async`（取决于配置）。这表明备节点正在实时同步主节点数据。

### 3.3 检查备节点只读属性
登录备节点：
```sql
-- 登录备节点
ksql -U kingbase -d testdb -h 10.10.8.208

-- 尝试写入（应失败）
INSERT INTO test_table VALUES (1);
```
**预期结果**：备节点拒绝写入操作，返回错误提示“cannot execute INSERT in a read-only transaction”，证明备节点处于正确的只读同步模式。

## 四、 注意事项：避坑与最佳实践

在金仓数据库集群部署过程中，以下细节极易被忽视，导致部署失败或性能瓶颈。

1.  **防火墙与安全组**：
    *   必须开放主备节点之间的数据库端口（默认54322，具体以安装配置为准）以及集群管理端口。
    *   在Linux环境中，需检查`iptables`或`firewalld`规则，确保`10.10.8.217`与`10.10.8.208`之间通信无阻。

2.  **配置文件差异**：
    *   严禁直接复制`kingbase.conf`而不修改关键标识（如`sys_id`在某些集群模式下需自动处理，但`listen_addresses`需根据节点IP调整）。
    *   确保`postgresql.conf`（若存在兼容层配置）与`kingbase.conf`参数不冲突。

3.  **WAL日志空间**：
    *   监控`archive_command`指向的归档目录空间。若归档目录写满，主节点将停止写入业务数据。建议配置监控告警。

4.  **网络延迟**：
    *   主备节点间的网络延迟应控制在毫秒级。高延迟会导致流复制滞后，增加故障切换时的数据丢失风险（RPO增大）。

5.  **版本一致性**：
    *   集群内所有节点的KingbaseES版本、小版本及补丁级别必须完全一致。混用版本可能导致二进制协议不兼容，引发集群分裂。

## 结语

完成KingbaseES集群部署后，建议立即进行故障切换演练，验证VIP漂移或手动切换脚本的有效性。对于生产环境，建议结合**KES OPS**（集中运维管控一体化平台）或**KEMCC**（企业级统一管控平台）进行集中监控，实现从单机部署到集群化运维的平滑过渡。

下一步，你可以探索共享存储集群以支持多写高并发场景，或引入数据同步工具实现跨地域的数据同步与容灾。通过持续的监控与调优，金仓数据库集群将为你的核心业务提供坚实的数据底座。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准
