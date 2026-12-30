# 电科金仓数据库异构数据同步软件Kingbase FlySync部署指南：集中与分离模式实操

金仓数据库在实际业务中如何落地？本文结合具体场景，整理了关键逻辑、实施步骤与参考建议。

![文章示意图](http://192.168.0.139:8001/images/6f83f6841493.png)


本文档旨在为DBA和运维工程师提供电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的标准化部署指南。KFS是一款面向异构数据平台（如SQL Server、MySQL、DB2、KingbaseES等）的实时数据同步工具，采用物理日志解析技术，支持任意方向的实时数据移动流转。

本文重点阐述KFS的两种核心部署模式：**集中部署**（KFS与数据库同机）和**分离部署**（KFS与数据库异机）。通过本指南，读者将掌握从环境准备、组件安装、基础配置到链路验证的全流程操作，确保同步链路快速跑通。

## 1. 操作目标

### 1.1 适用场景
KFS主要应用于**异地容灾**和**数据集中共享**场景。它解决不同数据平台间数据实时移动流转的问题，保证数据不丢失、状态可监控、流转数据量可统计。在1C2G的最小环境下，KFS也能达到50GB/天的高效增量同步性能，并具备亚秒级同步延迟和事务一致性保障。

### 1.2 部署模式选择：集中 vs 分离
- **集中部署**：KFS组件与数据库实例部署在同一台物理机或虚拟机上。
  - **适用场景**：资源受限环境、测试环境、或网络延迟要求极低的本地同步场景。
  - **优点**：网络开销最小，配置简单。
- **分离部署**：KFS组件与数据库实例部署在不同的机器上。
  - **适用场景**：生产环境、需要计算与存储分离、或KFS处理能力需独立扩展的场景。
  - **优点**：避免同步任务占用数据库服务器CPU/内存资源，提升数据库稳定性。

## 2. 环境准备

### 2.1 系统要求与依赖项
KFS适配国内外典型CPU平台及操作系统（如x86_64、ARM架构的Linux发行版）。
- **硬件建议**：虽然1C2G可运行，但生产环境建议根据同步吞吐量配置更高资源。
- **软件依赖**：确保操作系统安装JDK（通常需JDK 1.8或更高，具体视版本而定），并配置好环境变量。

### 2.2 前置检查清单
在开始安装前，请确认以下事项：
1. **网络连通性**：KFS服务器与源/目标数据库之间网络互通，防火墙已放行相关端口。
2. **数据库权限**：
   - **KingbaseES/PostgreSQL源端**：需开启`wal_level=logical`或`replica`，并配置`max_replication_slots`。
   - **MySQL源端**：需开启`binlog`，格式为`ROW`，并创建具有`REPLICATION SLAVE`、`REPLICATION CLIENT`权限的用户。
   - **SQL Server源端**：需启用数据库级日志备份或CDC功能。
3. **端口规划**：记录KFS组件（Manager、Console、Replicator）及数据库服务的端口，避免冲突。

## 3. 安装部署（以分离模式为例）

### 3.1 组件解压与目录规划
KFS安装包通常包含以下核心组件，请根据分离部署规划，将不同组件解压至不同服务器：
- `KingbaseFlySync-V...-replicator.tar.gz`：**Replicator**，同步引擎，负责数据捕获和投递。
- `manager.tar.gz`：**Manager**，服务中心，负责任务管理和元数据存储。
- `console.tar.gz`：**Console**，管控平台，提供Web可视化界面。
- `compare.tar.gz`：**Compare**，比对服务，用于数据校验。

**操作**：
```bash
# 在KFS服务器上解压组件
tar -zxvf KingbaseFlySync-V00XR00XC00XBYYYYMMDD-replicator.tar.gz -C /opt/kfs/replicator
tar -zxvf manager.tar.gz -C /opt/kfs/manager
tar -zxvf console.tar.gz -C /opt/kfs/console
tar -zxvf compare.tar.gz -C /opt/kfs/compare
```
**预期结果**：`/opt/kfs/`目录下生成对应的组件文件夹，且文件权限正确（建议所有者为kfs用户）。

### 3.2 Replicator 组件安装与初始化
Replicator是核心同步进程，需在每台需要同步的服务器上安装。
1. 进入Replicator目录。
2. 初始化配置（生成默认配置文件）：
```bash
cd /opt/kfs/replicator
./bin/replicator init
```
**预期结果**：生成`conf`目录及`server.conf`、`replicator.conf`等配置文件。

### 3.3 Manager 与 Console 组件部署
Manager负责全局任务调度，Console提供UI。
1. 解压并初始化Manager：
```bash
cd /opt/kfs/manager
./bin/manager init
```
2. 启动Manager服务：
```bash
./bin/manager start
```
**预期结果**：Manager服务启动成功，日志显示监听端口。

3. 启动Console服务：
```bash
cd /opt/kfs/console
./bin/console start
```
**预期结果**：Console服务启动，可通过浏览器访问管控台。

### 3.4 预期结果与验证
**验证方法**：
执行`ps -ef | grep kfs`或查看各组件日志（`logs/`目录下），确认Replicator、Manager、Console进程均处于`RUNNING`状态。若使用分离部署，确保Manager能通过网络访问Replicator节点。

## 4. 配置步骤

### 4.1 关键配置文件解析
- **`server.conf`**：主要配置KFS服务自身的网络参数，如HTTP/HTTPS端口。
  - ⚠️ **警告**：修改默认端口前，请确保防火墙已开放新端口，且无其他服务占用。
- **`replicator.conf`**：配置同步任务的核心参数，包括源端/目标端连接信息、同步模式（全量/增量）、表映射等。

### 4.2 数据源连接配置（以 MySQL 和 KingbaseES 为例）
在`replicator.conf`或通过Console界面配置数据源：

**MySQL源端配置要点**：
- 指定`binlog`位置。若网络中断后恢复，需手动指定最新的`binlog`文件名和Position点，否则可能因日志轮转导致解析失败。

**KingbaseES源端配置要点**：
- KFS解析KingbaseES增量数据采用CDC方式。
- 需确保源端数据库存在有效的**复制槽（Replication Slot）**。

### 4.3 版本适配性说明
KFS对源端数据库版本有特定要求。例如，KingbaseES源端需支持逻辑复制槽功能。具体兼容性建议向厂商确认，避免在老旧版本数据库上启用未支持的CDC特性。

## 5. 验证测试

### 5.1 服务状态检查
确保所有组件健康。
**验证方法**：
访问Console Web界面，登录后查看“集群管理”或“服务状态”，确认所有Replicator节点状态为“在线”。

### 5.2 同步链路连通性验证
1. 在Console中创建同步任务，选择源端和目标端。
2. 执行“连通性测试”。
**预期结果**：测试通过，无连接超时或认证失败错误。

### 5.3 端到端数据同步测试
1. 在源端数据库插入一条测试数据。
2. 观察目标端数据库。
**预期结果**：
- **全量同步**：目标端立即出现全量数据。
- **增量同步**：目标端在**亚秒级**内可见新插入的数据，且数据内容与源端一致，证明事务一致性已保障。

## 6. 常见问题

### 6.1 复制槽已存在错误处理
**Q: KingbaseES源端启动时报错“复制槽已经存在”怎么办？**
A: 这是KingbaseES/PostgreSQL类数据库常见的冲突。请登录数据库执行以下命令查看现有槽位：
```sql
SELECT * FROM pg_replication_slots;
```
如果该槽位未被KFS使用或状态异常，执行删除命令（替换`slot_name`为实际槽名）：
```sql
SELECT sys_drop_replication_slot('slot_name');
```
删除后，重启Replicator服务，KFS会自动重新创建槽位。务必确保源端`wal_level`设置为`logical`或`replica`。

### 6.2 MySQL Binlog 解析中断恢复
**Q: MySQL源端同步中断，提示Binlog解析失败，如何恢复？**
A: 若因网络波动或MySQL重启导致Binlog位置丢失，KFS无法自动定位。解决方案是：
1. 在MySQL中查看当前最新Binlog文件及Position：`SHOW MASTER STATUS;`
2. 在KFS配置中手动指定该`binlog`文件名和Position点。
3. 重启Replicator服务，从指定点开始增量同步。

### 6.3 其他高频故障排查
**Q: DB2源端报错，无法捕获增量数据？**
A: DB2解析增量数据需采用CDC方式。请确认：
1. DB2数据库已启用归档日志。
2. KFS配置中正确指定了CDC捕获参数。
3. 数据库用户具备足够的CDC权限。

## 7. 最佳实践

### 7.1 性能优化建议
- **拓扑规划**：KFS支持一对一、一对多、多对一、级联等任意组合拓扑。建议在测试环境先验证拓扑稳定性，避免复杂拓扑带来的链路延迟累积。
- **资源隔离**：在生产环境中，推荐采用**分离部署**，将KFS资源与数据库资源隔离，防止同步高峰影响业务数据库性能。

### 7.2 高可用与监控建议
- **数据校验**：KFS支持应用业务无需停机即可精确校验修复两端数据。建议在非业务高峰期，定期运行Compare服务进行数据一致性校验，确保同步质量。
- **监控告警**：利用Console监控同步延迟、吞吐量及错误率。设置阈值告警，及时发现“复制槽”、“Binlog”等关键组件异常。
