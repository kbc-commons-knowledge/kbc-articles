# 金仓数据库：Kingbase FlySync replicator 安装部署与高可用配置实操指南

围绕金仓数据库在实际项目中的应用，本文梳理了相关技术要点与实施经验，供技术团队参考。

![Kingbase FlySync replicator 安装部署与高可用配置架构图](http://192.168.0.139:8001/images/2c4ee9780e25.png)

本文档旨在指导已采购**电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）**的 DBA 及运维工程师，在 Linux 环境下快速完成 `replicator` 组件的部署、配置及高可用（HA）搭建。本指南基于 KFS V2R2（构建号示例：V002R002B20240829）版本编写，**适用于将 Oracle、SQL Server、MySQL 等源数据库的数据实时同步至 KingbaseES（KES）V9 数据库**的场景。

**操作目标**：完成 Replicator 组件从解压到启动的全流程，确保源端 CDC 捕获正常，并配置主备切换机制。
**适用环境**：CentOS 7/8、RedHat 8、Ubuntu 20.04/22.04 等主流 Linux 发行版，**KES 数据库版本统一为 V9**。

## 1. 环境准备与前置检查

在开始安装前，必须确认环境满足基础依赖。**KFS 是独立的数据同步工具，不包含数据库内核，严禁将其与 KES 数据库混淆部署。**

### 1.1 操作系统与基础依赖
KFS 运行依赖 Ruby 解释器。系统需确保已安装 Ruby 且版本符合官方技术资料要求。
**操作建议**：在操作前执行 `ruby -v` 确认环境。若未安装，请先通过包管理器安装，并检查系统时间同步，确保源库与目标库时间偏差在允许范围内。

### 1.2 网络端口规划
KFS 组件间及与数据库通信需要特定端口。
*   **关键步骤**：规划 `rmi-port`（Replicator 与 HA 通信端口）及数据库连接端口。
*   **验证方法**：使用 `netstat -tunlp | grep <端口号>` 确认端口未被占用。
*   **防火墙策略**：确保源库、目标库及 KFS 服务器之间的相关端口（如 SQL Server 1433、KES 5432、KFS 自定义端口）已开放。

### 1.3 源端数据库特殊检查（高危）
**⚠️ 警告**：若源端为 SQL Server，**必须**确保 SQL Server 的服务名与操作系统机器名一致，否则 CDC 无法启动。
*   **检查命令**：
    ```sql
    -- 在 SQL Server 中执行
    SELECT @@servername;
    ```
    ```bash
    # 在操作系统中执行
    hostname
    ```
*   **预期结果**：上述两个命令输出的字符串必须完全一致。
*   **修复方案**：若不一致，需执行 `sp_dropserver`, `sp_addserver` 修改服务名，或修改操作系统主机名 `hostnamectl set-hostname` 后重启 SQL Server 服务。**严禁在名称不一致的情况下强行启动 KFS**。

## 2. KFS Replicator 安装部署实操

### 2.1 解压安装包
将安装包 `KingbaseFlySync-XXXXXX-replicator.tar.gz` 上传至服务器指定目录（如 `/opt`）。
```bash
# 创建安装目录
mkdir -p /home/hes/kfstest
cd /home/hes/kfstest

# 解压安装包（请替换为实际文件名）
tar -xzf /path/to/KingbaseFlySync-XXXXXX-replicator.tar.gz
```
**预期结果**：解压后生成 `flysync-replicator` 目录及相关依赖文件。

### 2.2 核心配置文件编写
修改 `flysync-replicator/conf/flysync.ini` 文件。
```ini
[defaults]
# 安装目录，必须为绝对路径
install-directory=/home/hes/kfstest
# 启动脚本路径
profile-script=/home/hes/kfstest/flysync-replicator/bin/profile.sh
# RMI 通信端口，确保未被占用
rmi-port=8080
```
**操作建议**：`install-directory` 路径中不要包含中文或特殊字符，避免解析错误。

### 2.3 依赖库配置
KFS 需要源端数据库的 JDBC 驱动才能建立连接。
```bash
# 将 JDBC 驱动包从 extensions 目录拷贝至 lib 目录
# 示例：若源库为 SQL Server，需拷贝对应的 jar 包
cp extensions/jdbc/kingbase8-8.6.0-sqlserver.jar flysync-replicator/lib/
```
**验证方法**：进入 `flysync-replicator/lib` 目录，确认目标数据库的 JDBC 驱动文件已存在。

### 2.4 执行系统更新与启动
使用 `fspm` 工具更新系统环境并启动服务。
```bash
# 进入安装目录
cd /home/hes/kfstest/flysync-replicator

# 执行更新命令（确保依赖库加载正确）
./fspm update

# 启动 Replicator 服务
./replicator start
```
**预期结果**：命令执行后无报错返回。
**验证方法**：
1.  检查进程：`ps -ef | grep replicator` 应看到相关进程。
2.  检查日志：`tail -f logs/replicator.log`，应看到 "Start successfully" 或类似成功日志。

## 3. 高可用（HA）配置与切换演练

KFS 支持 `KFS-HA` 与 `KFS-replicator` 的分离或合并部署。生产环境推荐 **1:2 分离部署**（HA 与 Replicator 独立部署），以隔离计算资源并提升稳定性。

### 3.1 架构规划
*   **节点 A**：部署 Replicator 主节点 + HA 组件。
*   **节点 B**：部署 Replicator 备节点 + HA 组件。
*   **虚拟 IP (VIP)**：需准备第 3 个可 ping 通的 IP 地址，作为业务访问的浮动 IP。

### 3.2 配置与启动
在两个节点上分别配置 HA 组件，指定 VIP 地址及心跳网络。
```bash
# 在 HA 配置中指定 VIP
# 示例配置片段（具体参数参考官方技术资料）
vip-address=192.168.1.100
heartbeat-interface=eth0
```
启动 HA 服务：`./ha start`。

### 3.3 切换验证
**验证方法**：
1.  模拟主节点宕机（`kill -9 <replicator_pid>`）。
2.  观察日志，确认 VIP 漂移至备节点。
3.  检查业务连接是否中断。
**预期结果**：切换过程通常在 **10 秒内** 完成，业务感知极短或无感知。

## 4. 常见问题与故障排查（FAQ）

**Q: 安装 KFS Replicator 前，系统必须安装哪些基础依赖？Ruby 版本有要求吗？**A: 必须安装 Ruby 解释器。具体版本要求请参考官方《安装部署手册》中“环境准备”章节。此外需确保 JDK 环境及必要的系统库。**Q: 配置 SQL Server 为源端时，启动报错“服务器不存在”怎么办？**A: 这是典型的机器名与服务名不一致问题。请执行 `SELECT @@servername` 和 `hostname` 对比。若不一致，需在 SQL Server 中执行 `sp_dropserver`, `sp_addserver` 修改服务名，或修改操作系统主机名 `hostnamectl`，重启 SQL Server 服务后重试。**Q: KingbaseES 源端启动时报“复制槽已经存在”，如何快速修复？**
A: 原因是程序异常未释放资源。请按以下步骤操作：
1.  停止 replicator 服务。
2.  连接源库查看 `restart_lsn`。
3.  执行 `SELECT sys_create_logical_replication_slot('temp_slot', 'pgoutput');` 创建临时槽。
4.  执行 `SELECT sys_drop_replication_slot('旧槽名');` 删除旧槽。
5.  重启 replicator。
6.  确认同步正常后，删除临时槽。

**Q: KFS Replicator 安装后，`flysync.ini` 配置文件中的 `rmi-port` 默认是多少？**A: 建议选择一个未被占用的端口（如 8080, 9090），并在配置文件中显式指定，确保防火墙已放行该端口。**Q: KFS 支持高可用部署吗？切换时间大概多久？**
A: 支持。KFS 由 `KFS-HA` 和 `KFS-replicator` 组成，支持 2 节点及以上部署，需配置 3 个 IP（2 个节点 +1 个 VIP）。实测切换时间在 10 秒内，具体取决于监听检测超时配置。

## 5. 最佳实践与运维建议

*   **配置备份**：每次修改 `flysync.ini` 或同步链路配置前，务必对配置文件进行备份（如 `cp flysync.ini flysync.ini.bak`）。
*   **监控集成**：利用 KFS-HA 的监控能力，将同步状态、延迟时间接入企业监控平台（如 Zabbix、Prometheus），设置阈值告警。
*   **资源隔离**：生产环境建议采用 1:2 分离部署，避免同步任务占用过多数据库服务器资源，影响业务查询性能。
*   **定期巡检**：定期检查源端数据库的 CDC 日志及 KFS 的 `replicator.log`，确保无异常报错堆积。

通过遵循上述步骤，您可以快速构建稳定、高效的异构数据同步链路，实现从传统数据库到 KingbaseES 的平滑迁移与实时同步。对于需要升级解析模式的用户，可参考 [KFS 数据同步软件升级实践：从 xlogical 解析迁移至 redo 解析](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/KFS 数据同步软件升级实践：从 xlogical 解析迁移至 redo 解析) 获取详细方案。
