# 电科金仓数据库异构数据同步软件Kingbase FlySync在国产操作系统下的部署实操指南

围绕金仓数据库在实际项目中的应用，本文梳理了相关技术要点与实施经验，供技术团队参考。

![文章示意图](http://192.168.0.139:8001/images/1839237997ae.png)


本文旨在为已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师提供一份在国产操作系统环境下的落地操作指南。目标读者需具备Linux基础操作能力及数据库基本管理知识。本指南基于KFS特性，重点解决在中标麒麟、银河麒麟等操作系统及飞腾、鲲鹏等国产CPU架构下的安装、配置与验证问题。

**操作目标**：通过标准化步骤完成KFS在信创环境中的部署，实现异构数据源（以MySQL为例）到目标端的数据同步，并建立统一的可视化监控体系。

**适用环境**：
- **操作系统**：中标麒麟、银河麒麟、其他主流Linux发行版。
- **硬件架构**：X86、龙芯、飞腾、鲲鹏等CPU体系结构。
- **KFS版本**：CE版本（社区版/企业版通用部署逻辑）。

## 1. 环境准备

在开始安装前，必须确认运行环境符合KFS的兼容性要求。**KFS全面支持中标麒麟、银河麒麟等国产操作系统，以及X86、龙芯、飞腾、鲲鹏等主流CPU架构**，确保在信创环境中无缝运行，无需针对特定国产硬件进行底层代码修改。

### 1.1 依赖项与前置检查清单

虽然KFS提供了独立的可执行包，但宿主系统需满足以下基础条件：
1.  **系统内核**：确保Linux内核版本不低于2.6.32（针对较老麒麟版本）或5.10+（针对新版麒麟V10+）。
2.  **基础工具**：安装`tar`、`unzip`、`netstat`或`ss`、`curl`等网络与解压工具。
3.  **JDK环境**：KFS管控组件（Manager/Console）依赖Java运行环境，建议安装OpenJDK 1.8或更高版本，并配置`JAVA_HOME`环境变量。

### 1.2 网络与端口规划

KFS各组件间通过特定端口通信，需在防火墙中提前放行。

- **Console（管控平台）**：默认HTTP端口 **8089**，默认HTTPS端口 **8088**。
- **Manager（服务中心）**：默认HTTP端口 **8090**。
- **Replicator（同步服务）**：默认RMI端口 **11000**，默认KUFL端口 **3112**。

⚠️ **警告**：若生产环境中上述端口已被占用，请在后续配置文件中修改默认端口，并确保源数据库端口（如MySQL 3306）对KFS服务器IP开放。

## 2. 安装部署

KFS提供两种安装方式：图形化安装程序适合快速验证环境，手动部署包适合生产环境的精细化管控。

### 2.1 方式一：图形化安装程序（快速验证）

适用于测试环境或需要快速搭建原型场景。

1.  下载Linux版图形化安装包（通常为`.sh`或`.bin`文件）。
2.  赋予执行权限：
    ```bash
    chmod +x KFS_Installer_Linux.sh
    ```
3.  启动安装向导：
    ```bash
    ./KFS_Installer_Linux.sh
    ```
4.  按照屏幕提示选择安装路径及组件。

**预期结果**：安装向导界面正常显示，选择组件后无报错退出。

### 2.2 方式二：手动部署包安装（生产环境推荐）

生产环境推荐使用手动部署包，以便对`manager`、`console`、`compare`、`replicator`进行独立配置和资源隔离。

1.  解压安装包至指定目录（例如 `/opt/kfs`）：
    ```bash
    mkdir -p /opt/kfs
    tar -zxvf manager.tar.gz -C /opt/kfs/
    tar -zxvf console.tar.gz -C /opt/kfs/
    tar -zxvf compare.tar.gz -C /opt/kfs/
    tar -zxvf replicator.tar.gz -C /opt/kfs/
    ```
2.  检查解压后的目录结构，确保各组件包含启动脚本（如`start.sh`）和配置文件（如`application.properties`或`.conf`）。

**预期结果**：`/opt/kfs`目录下存在四个独立子目录，且均包含可执行脚本。

### 2.3 关键组件说明

- **Manager**：负责集群管理、任务调度及元数据存储。
- **Console**：提供Web可视化界面，用于监控同步状态和配置拓扑。
- **Replicator**：核心同步引擎，负责数据抽取、转换和加载。
- **Compare**：数据一致性比对服务，用于修复不一致数据。

## 3. 配置步骤

配置的核心在于源端数据源的连接参数及同步策略。以下以MySQL作为源端异构数据源为例。

### 3.1 源端数据源配置

编辑Replicator的源端配置文件（通常为`datasource-mysql-conf`或类似名称的properties文件）。

**关键参数配置示例**：

```properties
# 指定源端数据库类型
datasource-type=mysql

# 源端数据库IP地址
replication-host=192.168.1.100

# 源端数据库端口
replication-port=3306

# 源端数据库用户名及密码
replication-user=root
replication-password=your_secure_password

# 指定服务名（若使用TNS或SID连接方式）
# 对于MySQL通常使用host/port，此处保留字段以兼容配置结构
# mysql_master 表示指定服务名标识

# 指定同步范围（数据库名）
property=replicator.filter.dbselector.db=my_target_db

# 指定同步的表范围（可选，支持正则或通配符）
# property=replicator.filter.replicate.do=my_table_.*
```

⚠️ **警告**：`replication-user`和`replication-password`涉及敏感信息，生产环境中建议使用加密存储或环境变量注入，避免明文硬编码。

### 3.2 关键参数详解与版本适配

在异构同步中，以下参数对稳定性至关重要：

1.  **ServerID唯一性**：
    ```properties
    property=replicator.extractor.dbms.serverId=1001
    ```
    **注意**：若源端为MySQL集群，确保KFS配置的`serverId`与源端其他节点不重复，否则会导致主从同步冲突。

2.  **异构乱码处理**：
    ```properties
    enable-heterogeneous-master=true
    ```
    该参数专门用于避免MySQL在异构同步解析字符串时出现的乱码问题，**建议在所有MySQL源端配置中强制开启**。

3.  **关闭自动重连**：
    ```properties
    repl_auto_recovery_max_attempts=0
    ```
    设置为`0`表示关闭重连重试功能。关闭后，若发生连接失败，系统会立即停止并记录错误，便于运维人员快速定位网络或权限问题，而不是无限重试导致日志混乱。

### 3.3 同步拓扑与任务配置

通过Console控制台或Manager接口配置同步拓扑。KFS支持丰富的拓扑结构，包括**一对一、一对多、多对一及级联**等方式，可任意组合延伸。

1.  登录Console（默认HTTP端口8089）。
2.  在“拓扑管理”中创建新拓扑。
3.  添加源节点（Master）和目标节点（Slave）。
4.  配置同步任务，选择已配置的源端数据源。

**预期结果**：拓扑图显示连接正常，任务状态显示为“已配置”或“待启动”。

## 4. 验证测试

部署完成后，需通过以下步骤验证链路连通性及数据一致性。

### 4.1 服务状态检查

启动各组件后，检查进程状态：

```bash
# 检查Replicator进程
ps -ef | grep replicator

# 检查Console进程
ps -ef | grep console
```

**预期结果**：进程列表中应包含对应的Java进程，且无`Exit Code`异常。

### 4.2 同步链路连通性验证

1.  在Console中查看“数据源管理”页面。
2.  点击源端数据源的“测试连接”按钮。
3.  观察日志输出：

```log
[INFO] Connection test successful for datasource: mysql_master
[INFO] Replicator started successfully.
```

**预期结果**：测试连接返回成功，日志中无`Connection refused`或`Access denied`错误。

### 4.3 数据一致性比对验证

KFS具备**数据一致性比对和修复**能力，支持断点续传。

1.  启动同步任务，观察初始全量搬迁进度。
2.  运行比对任务：
    ```bash
    # 通过API或Console触发比对
    # 示例：调用Compare服务接口
    curl -X POST http://<compare-server-ip>:8090/api/compare/trigger \
    -d '{"task_id": "task_001", "mode": "full_check"}'
    ```
3.  查看比对报告，确认源端与目标端数据行数及关键字段哈希值一致。

**预期结果**：比对结果显示`Consistent`（一致），若有差异，系统应自动生成修复任务并执行。

## 5. 常见问题

### Q: KFS在国产操作系统（如银河麒麟V10）和飞腾/鲲鹏CPU上运行是否有性能瓶颈或兼容性问题？
A: KFS CE版本明确支持中标麒麟、银河麒麟等操作系统，以及龙芯、飞腾、鲲鹏等国产CPU架构。遵循标准Linux部署规范即可，确保在信创环境中稳定运行。

### Q: 生产环境中，推荐使用图形化安装还是手动部署包？
A: 推荐生产环境使用**手动部署包**（manager, console, compare, replicator.tar.gz），以便进行更细粒度的配置管理和资源控制；图形化安装程序更适合快速原型验证或测试环境。

### Q: 在配置MySQL源端时，如何避免异构同步导致的字符串乱码问题？
A: 在源端数据源配置中，必须设置 `enable-heterogeneous-master=true`，该参数专门用于避免MySQL解析字符串时出现的乱码问题。

### Q: 同步任务报错时，系统自动重连导致日志被覆盖，如何快速定位根本原因？
A: 可以在配置中设置 `repl_auto_recovery_max_attempts=0`，这将关闭重连重试功能。关闭后，系统会立即停止并重试，您可以在状态日志中看到具体的错误信息，从而快速定位网络或权限问题。

### Q: KFS支持哪些类型的同步拓扑结构？是否支持跨机房级联？
A: KFS支持丰富的同步拓扑，包括一对一、一对多、多对一以及**级联**方式。这些拓扑可以任意组合延伸，完全支持跨机房或复杂的多级同步场景。

## 6. 最佳实践

### 💡 建议：生产环境部署建议
在生产环境中，建议将`Manager`、`Console`、`Replicator`部署在独立的服务器上，或通过容器化技术进行资源隔离。避免将管控组件与同步引擎部署在同一高负载节点，以防止同步高峰期的IO争用影响监控界面的响应速度。

### 💡 建议：监控与运维建议
利用KFS提供的**可视化监控看板**，重点关注“同步延迟”和“数据一致性”指标。建议开启断点续传功能，以防止因网络抖动导致的全量重传，提升同步效率。对于关键业务数据，建议定期执行一致性比对任务，确保数据零差异。
