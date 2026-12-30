# 金仓数据库：部署Kingbase FlySync：MongoDB异构数据同步实操指南

结合金仓数据库的落地实践，本文对核心概念、操作步骤与验证方法进行了系统整理。

![文章示意图](http://192.168.0.139:8001/images/73e30512265c.png)

本文档旨在指导运维工程师完成电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的部署，重点实现从 MongoDB 到目标数据库（如 KingbaseES 或其他主流关系型数据库）的异构数据实时同步。通过本指南，您将掌握从环境准备、服务安装、参数配置到链路验证的全流程操作。KFS 支持 MongoDB 作为数据源，具备实时数据复制、初始数据搬迁及断点续传能力，最小同步延迟可达 50ms（企业版）。

## 1. 操作目标

### 1.1 场景定义
本指南针对需要将 MongoDB 中的业务数据实时同步至金仓数据库或其他目标库的场景。KFS 作为独立的数据同步工具，不承载业务数据存储，而是通过解析源端变更日志或启用 CDC 机制捕获数据变更。KFS 支持丰富的异构数据源，能够处理多种数据类型及 DDL 操作，支持 1 对 1、1 对 N、N 对 1 等多种同步拓扑结构。

### 1.2 适用版本与环境
- **KFS 版本**：V5、V6（依据官方技术资料，MongoDB 支持状态为“√”）。
- **源端**：MongoDB（需确保 Oplog 开启且保留时间充足，具体兼容性建议查阅最新规格清单）。
- **目标端**：KingbaseES 或其他主流关系型数据库。
- **网络环境**：源端、KFS 服务端、目标端之间需网络互通，防火墙需放行 KFS 内部通信端口。

## 2. 环境准备

### 2.1 系统与环境要求
- **操作系统**：Linux（CentOS 7/8, Ubuntu 18.04/20.04 等主流发行版）。
- **用户权限**：建议使用非 root 用户（如 `kfs_user`）进行安装和运行，避免权限冲突。
- **资源要求**：
  - **CPU**：KFS 支持多处理器、多线程并行解析与入库，建议根据数据量配置多核 CPU。
  - **内存**：根据同步数据量调整 JVM 堆内存及系统缓存。
  - **磁盘**：需预留足够空间存储 KUFL 中间文件及日志。

### 2.2 前置检查清单
1. **MongoDB 源端检查**：
   - 确认 MongoDB 已启用 Oplog（默认启用）。
   - 确保同步用户拥有读取 Oplog 及业务库的权限。
   - **建议**：监控 Oplog 窗口大小，确保 KFS 同步延迟不超过 Oplog 保留时间，以防断点续传失效。
2. **目标端检查**：
   - 确认目标数据库版本与 KFS 兼容。
   - 创建同步专用用户，赋予目标库表的 INSERT/UPDATE/DELETE 权限。
3. **网络检查**：
   - 确保 KFS 服务端与源端、目标端之间的端口连通性（详见第 3.2 节）。

## 3. 安装部署

### 3.1 安装 KFS 服务端
1. **解压安装包**：
   将 KFS 安装包上传至服务器，并解压至指定目录。
   ```bash
   tar -zxvf kfs-v5.x.x.tar.gz -C /opt/kfs/
   ```

2. **配置基础参数**：
   在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。此文件是 KFS 的核心配置，需定义安装目录、RMI 端口、KUFL 端口及数据源连接信息。
   ```ini
   [defaults]
   install-directory=/opt/kfs/install
   profile-script=~/.bash_profile
   rmi-port=11000
   repl_ha_cluster_mode=false
   ```
   > **注意**：RMI 端口默认 11000，KUFL 端口默认 3112。若需启用 HA，需额外配置 `repl_ha_*` 相关参数。

3. **校验配置**：
   使用 `fspm validate` 命令校验 `flysync.ini` 语法及连通性。
   ```bash
   cd <安装包解压目录>/tools
   ./fspm validate
   ```
   **预期结果**：输出 `Validation passed` 或类似成功提示，无报错信息。

4. **执行安装**：
   ```bash
   ./fspm install
   ```
   **预期结果**：安装程序将生成必要的目录结构，并更新 `profile-script` 中的环境变量。

5. **部署 License**：
   将获得的 `license.dat` 文件复制到安装目录。
   ```bash
   cp license.dat /opt/kfs/install/
   ```

### 3.2 启动与端口验证
1. **启动服务**：
   ```bash
   ./replicator start
   ```

2. **验证服务状态**：
   使用 `fsrepctl` 命令检查服务是否上线。
   ```bash
   ./fsrepctl services
   ```
   **预期结果**：
   - 服务状态显示 `state: ONLINE`。
   - 若状态为 `OFFLINE` 或 `ERROR`，请检查 `/opt/kfs/install/logs/fsrepsvc.log` 日志文件。

3. **端口连通性验证**：
   - **RMI 端口 (11000)**：用于 KFS 内部组件通信。
   - **KUFL 端口 (3112)**：用于源端与 KFS 之间的数据传输。
   - **管控平台端口 (8089)**：用于 Web 界面访问。
   - **服务中心端口 (8090)**：用于 API 调用。
   - **比对服务端口 (8091)**：用于数据一致性比对。

   **验证方法**：
   ```bash
   netstat -tlnp | grep -E '11000|3112|8089|8090|8091'
   ```
   **预期结果**：上述端口应处于 `LISTEN` 状态。

## 4. 配置步骤

### 4.1 配置 MongoDB 源端连接
在 `flysync.ini` 中定义 MongoDB 源端信息。KFS 通过连接 MongoDB 并解析其 Oplog 或启用 CDC 来捕获变更。
```ini
[mongo_source]
role=master
master=192.168.1.100
members=192.168.1.100
kufl-port=3112
replication-host=192.168.1.100
replication-port=27017
replication-user=sync_user
replication-password=<占位符>
datasource-type=mongodb
# 其他 MongoDB 特定配置...
```
**关键说明**：
- `datasource-type=mongodb`：指定数据源类型。
- `replication-host/port`：MongoDB 连接地址。
- `kufl-port`：KFS 监听 KUFL 数据的端口，需与目标端或管控平台通信一致。

### 4.2 配置目标端及同步规则
定义目标数据库（以 KingbaseES 为例）及同步过滤规则。
```ini
[kes_target]
role=slave
master=192.168.1.100
master-kufl-port=3112
members=192.168.1.200
kufl-port=3113
replication-host=192.168.1.200
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
```

### 4.3 关键参数说明
1. **DML 过滤（同步范围控制）**：
   为避免同步全库数据造成性能损耗，建议使用 `property=replicator.filter.replicate.do` 指定同步范围。
   ```ini
   property=replicator.filter.replicate.do=mongo_db.collection_name
svc-extractor-filters=replicate
   ```
   **预期结果**：KFS 仅解析并同步指定集合的数据变更。

2. **数据压缩**：
   KFS 支持同步数据传输压缩及 KUFL 中间文件存储/传输压缩，可显著降低网络带宽占用。
   ```ini
   property=replicator.compression.enabled=true
   ```

3. **自动重连**：
   KFS 支持连接数据源失败时自动重连，默认重试次数为 5 次，增强链路稳定性。

## 5. 验证测试

### 5.1 服务状态验证
执行以下命令确认 KFS 服务正常运行：
```bash
./fsrepctl -service replicator status
```
**预期结果**：
- 输出中包含 `state: ONLINE`。
- 日志文件 `fsrepsvc.log` 中无 `ERROR` 级别日志。

### 5.2 同步链路连通性测试
1. **源端写入测试**：
   在 MongoDB 中插入一条测试记录。
   ```javascript
   db.test_collection.insertOne({ "test_key": "test_value", "timestamp": new Date() })
   ```

2. **目标端检查**：
   在 KingbaseES 中查询对应表，确认数据已同步。
   ```sql
   SELECT * FROM test_collection WHERE test_key = 'test_value';
   ```
   **预期结果**：
   - 目标端能查询到刚插入的记录。
   - 管控平台（端口 8089）显示实时同步速度上升，延迟数据增长。

3. **延迟监控**：
   登录管控平台，查看“实时速度/成功率/趋势”及“延迟 TOP10”。
   **预期结果**：
   - 同步成功率应为 100%。
   - **企业版最小同步延迟为 50ms**，在正常网络环境下应接近此值。

### 5.3 数据一致性校验
使用 KFS 内置的数据一致性比对功能，验证源端与目标端数据是否一致。
1. 登录管控平台，进入“数据一致性”模块。
2. 选择 MongoDB 源端和 KingbaseES 目标端，执行全量比对。
3. **预期结果**：比对结果显示“一致”或差异率为 0。KFS 支持数据一致性比对和修复，若发现差异，可根据提示进行修复。

## 6. 常见问题

### Q: KFS V5 对 MongoDB 的具体版本兼容性如何？
**A:** 根据官方资料，KFS V5 和 V6 明确支持 MongoDB 作为数据源。建议查阅《Kingbase FlySync企业版》规格清单确认具体小版本兼容性，通常主流 LTS 版本均支持。

### Q: 部署 KFS 时，必须开放哪些端口？默认值是多少？
**A:** 必须开放 RMI 端口（默认 11000）和 KUFL 端口（默认 3112）。这两个端口用于 KFS 内部通信及数据传输，需确保防火墙放行。此外，管控平台默认端口 8089 也需开放以便 Web 访问。

### Q: 如何配置 KFS 仅同步特定的 MongoDB 集合（表），以减小同步开销？
**A:** 使用 `property=replicator.filter.replicate.do` 参数进行 DML 过滤。例如设置为 `flysync.*` 或具体集合名，以指定同步范围，避免全表解析带来的性能损耗。

### Q: 同步过程中如果 MongoDB 重启或网络抖动，数据会丢失吗？
**A:** 不会。KFS 支持断点续传，具备高容错能力。在数据库重启、主备切换或软件故障后，KFS 可从断点处继续同步，确保数据不丢失。

### Q: KFS 企业版的同步延迟性能表现如何？
**A:** KFS 企业版的最小数据同步延迟为 50ms，并支持多处理器多线程并行解析及小事务合并入库，适合对实时性要求较高的场景。

## 7. 最佳实践

### 7.1 资源配额优化
KFS 支持资源配额，建议配置同步进程对源系统的 CPU 占用率在 5% 以内，以避免影响源端业务性能。
```ini
property=replicator.resource.cpu.limit=5
```

### 7.2 高可用与容错建议
- **HA 部署**：对于关键业务，建议部署 KFS 高可用集群。至少需要 2 台机器加 1 个虚拟节点，确保未达到半数节点在线时不切换，保证数据一致性。
- **日志监控**：定期监控 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，及时发现并处理同步异常。
- **性能调优**：利用 KFS 的多线程并行解析和入库能力，根据硬件配置调整线程数，**单个数据源日增归档量可达 5TB**，充分发挥硬件性能。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。
