# SQL Server 国产化迁移实战：从0到1部署金仓数据库全流程

金仓数据库在实际业务中如何落地？本文结合具体场景，整理了关键逻辑、实施步骤与参考建议。

![文章示意图](http://192.168.0.139:8001/images/931b7760d2ed.png)


在数字化转型的深水区，数据库作为企业数据管理的核心基础设施，其稳定性、安全性和自主可控能力至关重要。对于正在评估或计划进行 SQL Server 国产化迁移的 DBA 和运维人员而言，掌握目标数据库的底层部署逻辑是迁移成功的基石。许多迁移项目失败并非因为数据迁移工具（如 KES DTS）本身，而是因为对目标环境 KingbaseES 的系统级配置、内核参数及集群架构理解不足。

本教程旨在帮助你从零开始，在 Linux 环境下独立完成电科金仓 KingbaseES 单机及高可用集群的基础部署。通过本文，你将明确迁移前的硬件与系统准备清单，掌握从内核参数优化、数据库安装到集群环境配置的标准操作流程。完成本教程后，你将拥有一个符合生产环境标准、具备高可用基础架构的 KingbaseES 运行环境，为后续使用 KES DTS 进行数据迁移和兼容性改造打下坚实基础。

## 第一部分：前置条件与环境准备

在开始部署之前，必须确保硬件、操作系统及基础软件环境满足 KingbaseES 的最低运行要求。金仓数据库管理系统 KingbaseES 支持多种操作系统，包括主流 Linux 发行版（如 CentOS、Kylin V10、UOS）以及国产操作系统。以下准备工作是后续步骤顺利执行的先决条件。

### 1. 硬件配置建议
根据行业通用经验及生产环境最佳实践，建议服务器配置如下：
*   **CPU**：建议选择 x86_64 或国产海光、鲲鹏、飞腾等架构，核心数根据业务负载选择，最少不低于 8 核。
*   **内存**：建议不低于 16GB。需遵循 “物理内存 40% 配给 shared_buffers” 的原则，并预留足够内存处理并发会话及操作系统开销。
*   **存储**：建议采用 RAID10 阵列保障数据安全。WAL 日志文件与数据文件建议分离部署在不同物理磁盘或 SSD 上，以提升 I/O 性能。
*   **网络**：双千兆网卡，若部署集群或 RAC，生产环境建议配置万兆网卡以保障节点间通信低延迟。

### 2. 操作系统与内核准备
*   **操作系统**：本文以银河麒麟 V10 或 CentOS 7.9 为例。需确保系统已安装必要的依赖包。
*   **内核参数优化（生产环境必做）**：
    为了避免 KingbaseES 在运行中出现共享内存不足或信号量限制问题，必须修改 `/etc/sysctl.conf`。执行以下命令并生效：
    ```bash
    # 添加或修改以下参数
    fs.aio-max-nr = 1048576
    fs.file-max = 6815744
    kernel.shmall = 2097152
    kernel.shmmax = 4294967295
    kernel.shmmni = 4096
    kernel.sem = 250 32000 100 128
    net.ipv4.ip_local_port_range = 9000 65500
    net.core.rmem_default = 262144
    net.core.rmem_max = 4194304
    net.core.wmem_default = 262144
    net.core.wmem_max = 1048586
    # 生效配置
    sysctl -p
    ```
    > **注意**：`kernel.shmmax` 的值应设置为物理内存的一半或更大，具体数值需根据实际内存大小计算。

### 3. 软件安装包准备
*   **KingbaseES 安装包**：从电科金仓官方渠道获取 KingbaseES V9 版本的 Linux 安装介质（通常为 `.sh` 可执行文件或 RPM 包）。
*   **JDK 环境**：KingbaseES 的管理工具及客户端依赖 JDK，建议安装 JDK 1.8 或以上版本。
*   **Git（可选）**：若通过代码仓库获取最新补丁或脚本，需配置 Git 环境。

## 第二部分：KingbaseES 部署操作步骤

本部分以在单台主机上安装 KingbaseES 单机版为例，详细说明从解压到初始化的全过程。若需部署集群（如 RWC 读写分离或 RAC 共享存储集群），需在单机安装完成后，参考集群专属文档进行后续配置。

### 步骤 1：创建数据库专用用户与组

出于安全考虑，严禁使用 root 用户直接运行数据库进程。

```bash
# 1. 创建用户组 dba
groupadd dba

# 2. 创建数据库用户 kingbase，并指定主目录和默认组
useradd -g dba -d /home/kingbase -m kingbase

# 3. 设置用户密码
passwd kingbase
```
**预期结果**：系统中存在 `kingbase` 用户，且属于 `dba` 组，主目录为 `/home/kingbase`。

### 步骤 2：上传并解压安装包

将 KingbaseES 安装包上传至 `/opt` 或 `/home/kingbase/software` 目录，并修改权限。

```bash
# 假设安装包名为 KingbaseES_V009R006C001_Linux_64bit.bin
cp KingbaseES_V009R006C001_Linux_64bit.bin /home/kingbase/software/

# 修改文件权限为可执行
chmod +x /home/kingbase/software/KingbaseES_V009R006C001_Linux_64bit.bin

# 切换至 kingbase 用户执行安装脚本
su - kingbase
cd /home/kingbase/software
./KingbaseES_V009R006C001_Linux_64bit.bin
```

**预期结果**：启动图形化安装界面（需确保服务器具备图形环境或通过 VNC 连接）或控制台静默安装提示。若选择界面安装，按照向导点击“下一步”；若选择静默安装，需准备 `response` 响应文件。

### 步骤 3：执行数据库安装

在安装向导中，注意以下关键配置：
1.  **安装路径**：建议默认路径或自定义 `/opt/Kingbase/Server/V9`。
2.  **实例路径**：建议与安装路径分离，例如 `/opt/Kingbase/data`，便于数据备份与管理。
3.  **端口号**：默认端口为 `54321`，可根据环境修改。
4.  **超级用户密码**：务必设置强密码，并妥善保管。

**安装完成后，系统会自动创建数据库实例服务。**

### 步骤 4：初始化数据库实例（若未自动完成）

若选择静默安装或未自动初始化，需手动执行初始化脚本。

```bash
# 进入安装目录下的 bin 目录
cd /opt/Kingbase/Server/V9/bin

# 执行初始化脚本，指定数据目录、端口、编码格式等
./sys_ctl init -D /opt/Kingbase/data -p 54321 -E UTF-8
```
> **提示**：`sys_ctl` 是金仓数据库的系统控制工具，对应 PostgreSQL 的 `pg_ctl`。`-D` 指定数据目录，`-E` 指定字符集为 UTF-8 以支持中文。

**预期结果**：终端输出初始化成功信息，并在 `/opt/Kingbase/data` 目录下生成 `kingbase.conf`、`pg_hba.conf` 等配置文件。

### 步骤 5：启动数据库服务

```bash
# 切换至 kingbase 用户
su - kingbase

# 启动数据库服务
sys_ctl start -D /opt/Kingbase/data -p 54321

# 检查服务状态
sys_ctl status -D /opt/Kingbase/data -p 54321
```
**预期结果**：`sys_ctl status` 返回 "server is running"，表示数据库实例已成功启动并监听指定端口。

## 第三部分：验证方法

部署完成后，需通过多种方式验证数据库是否正常运行且可访问。

1.  **进程检查**：
    使用 `ps` 命令查看数据库进程是否存在。
    ```bash
    ps -ef | grep kingbase
    ```
    **预期结果**：能看到 `kingbase` 用户运行的 `sys_ctl` 或数据库主进程。

2.  **端口监听检查**：
    使用 `netstat` 或 `ss` 命令检查端口是否处于监听状态。
    ```bash
    netstat -tuln | grep 54321
    ```
    **预期结果**：显示 `54321` 端口处于 `LISTEN` 状态。

3.  **客户端连接测试**：
    使用自带的 `ksql` 客户端工具进行本地连接测试。
    ```bash
    ksql -U sysdba -d testdb -p 54321 -h 127.0.0.1
    ```
    **预期结果**：成功进入 `ksql` 命令行交互界面，可执行 `SELECT version();` 并返回正确的 KingbaseES 版本信息。

4.  **配置文件检查**：
    检查 `kingbase.conf` 中的 `listen_addresses` 是否包含 `'*'` 或具体 IP，`port` 是否正确。检查 `pg_hba.conf` 是否允许本地认证（如 `md5` 或 `trust`）。

## 第四部分：注意事项与常见坑

在部署过程中，以下细节极易被忽视，导致后续迁移或运行出现故障。

### 1. 防火墙与安全组
Linux 默认可能开启防火墙（firewalld 或 iptables）。部署完成后，若外部客户端无法连接，需开放对应端口。
```bash
# CentOS/RHEL 示例
firewall-cmd --zone=public --add-port=54321/tcp --permanent
firewall-cmd --reload
```
> **警告**：生产环境中，建议通过防火墙策略严格限制源 IP，仅允许特定迁移服务器或应用服务器连接。

### 2. 字符集与排序规则
SQL Server 默认使用 `Chinese_PRC_CI_AS` 等排序规则。KingbaseES 默认遵循 SQL 标准，排序规则为 `zh_CN.UTF-8`。在迁移前，需评估应用层对字符排序的依赖。若应用强依赖 SQL Server 的特定排序行为，需在 KingbaseES 中创建对应排序规则的 Collation，或在应用层做适配。

### 3. 集群部署的前置依赖
若你的目标是部署 **KingbaseES RWC（读写分离集群）** 或 **RAC（共享存储集群）**，单机安装仅是第一步。集群部署前必须确保：
*   **时间同步**：所有节点必须通过 NTP 严格同步时间，误差需控制在毫秒级。
*   **SSH 免密登录**：部署节点间需配置 `kingbase` 用户的 SSH 免密登录，以便自动化脚本执行。
*   **共享存储**：RAC 模式需挂载 NFS 或 ASM 共享存储，并正确配置权限。

### 4. 资源限制
KingbaseES 进程受操作系统文件句柄数和进程数限制。需修改 `/etc/security/limits.conf`：
```text
kingbase soft nofile 65536
kingbase hard nofile 65536
kingbase soft nproc 65536
kingbase hard nproc 65536
```
修改后需重新登录生效。

## 结语

完成上述步骤后，你已经成功搭建了一个符合生产标准的 KingbaseES 基础环境。这不仅是数据库迁移的起点，更是构建高可用数据架构的基础。

**下一步建议：**
1.  **性能基线测试**：使用 `sysbench` 或 `tpcc` 对单机进行基准测试，记录 CPU、I/O 和内存的使用情况，作为迁移后的性能对比基线。
2.  **高可用集群搭建**：若业务要求高可用，建议在单机验证通过后，按照《KingbaseES RWC 集群部署手册》或《KES RAC 使用手册》进行集群扩展。
3.  **数据迁移评估**：使用 **KES DMS** 工具对源 SQL Server 数据库进行兼容性扫描，生成差异报告，提前规避语法和功能不兼容问题。
4.  **数据同步准备**：若需实时同步，可评估 **Kingbase FlySync (KFS)** 的配置，确保网络链路和账号权限已就绪。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准。
