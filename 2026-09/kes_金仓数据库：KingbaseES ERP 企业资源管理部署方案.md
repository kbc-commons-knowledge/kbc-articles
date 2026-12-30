# 金仓数据库：KingbaseES ERP 企业资源管理部署方案

金仓数据库在实际业务中如何落地？本文结合具体场景，整理了关键逻辑、实施步骤与参考建议。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


在企业数字化转型的深水区，ERP（企业资源计划）系统作为核心业务中枢，其底层数据库的稳定性、并发处理能力及数据一致性直接决定了业务的连续性。对于正在使用或评估电科金仓（原人大金仓）数据库的 DBA 和运维人员而言，如何在 ERP 场景下完成 KingbaseES 的高可用部署，是实现业务平滑过渡的关键一步。

本教程将指导你完成 KingbaseES 集群环境的规划、安装与基础配置。你需要准备符合要求的服务器资源、操作系统权限以及安装介质。完成本操作后，你将获得一个具备主备高可用能力的基础数据库集群，为后续 ERP 业务系统的接入、数据迁移及性能调优提供坚实可靠的底层支撑。

## 第一部分：前置条件与环境准备

在开始部署之前，必须确保硬件、软件及网络环境满足 KingbaseES V9 集群部署的基本要求。ERP 系统通常涉及大量事务处理，对 I/O 和内存较为敏感，因此规划需严谨。

### 1.1 硬件与网络规划
*   **服务器数量**：集群至少需要两台服务器，分别作为主节点（Primary）和备节点（Standby）。建议节点总数不超过 8 个，以平衡管理复杂度与高可用收益。
*   **IP 地址规划**：每个节点需分配独立的 IP 地址。若需配置虚拟 IP（VIP）以实现故障自动切换，需额外规划一个 VIP 地址。
*   **存储容量**：数据目录容量应按业务数据容量的 1.5 倍进行规划，预留空间用于 WAL 日志增长及日常维护。
*   **网络要求**：节点间需保持低延迟通信，建议配置万兆网卡以支持同步复制数据的高效传输。

### 1.2 操作系统与内核参数
*   **操作系统**：支持主流 Linux 发行版（如 CentOS、Ubuntu）及国产操作系统（如银河麒麟 V10、统信 UOS）。
*   **内核参数优化**：生产环境必须调整系统内核参数以支持高并发数据库运行。需编辑 `/etc/sysctl.conf`，添加以下关键参数并执行 `sysctl -p` 生效：
    *   `kernel.shmmax`：设置最大共享内存段大小，建议设为物理内存的 50%-70%。
    *   `kernel.shmmni`：设置共享内存段最大数量。
    *   `vm.overcommit_memory`：建议设置为 1，允许内存过度分配，避免 OOM  killer 误杀数据库进程。
    *   `net.ipv4.tcp_tw_reuse`：设置为 1，加快 TIME_WAIT 套接字的复用。

> **注意**：内核参数修改需重启系统或执行 `sysctl -p` 立即生效，请务必在业务低峰期操作。

### 1.3 软件环境准备
*   **用户创建**：创建专用的数据库管理用户（如 `kingbase`），用于安装和运行数据库实例，避免使用 root 用户直接运行数据库服务。
*   **依赖包检查**：确保系统已安装 `git`、`make`、`gcc` 等编译和版本控制工具。
*   **安装包获取**：从电科金仓官方渠道或内部 Git 仓库拉取 KingbaseES V9 的安装包或源码。

## 第二部分：KingbaseES 集群安装部署步骤

本节以 Linux 环境下安装 KingbaseES V9 并配置基础主备集群为例，展示具体操作流程。

### 步骤 1：解压安装包并初始化实例
首先，将安装包上传至服务器指定目录，并解压。随后使用 `sys_ctl` 或安装脚本初始化数据库实例。

```bash
# 1. 进入安装目录
cd /opt/kingbase/ES/V9

# 2. 解压安装包（以 tar.gz 为例）
tar -zxvf KingbaseES_V009R001C010_Linux64.tar.gz

# 3. 切换至 kingbase 用户
su - kingbase

# 4. 初始化主节点实例
# 假设数据目录为 /data/kingbase/data1
sys_ctl init -D /data/kingbase/data1 -Z main
```

**预期结果**：终端输出显示实例初始化成功，`/data/kingbase/data1` 目录下生成 `postgresql.conf`（或 `kingbase.conf`）、`pg_hba.conf` 等配置文件。

### 步骤 2：配置主节点参数
编辑主节点的数据目录下的 `kingbase.conf` 文件，启用流复制功能并设置监听地址。

```ini
# 在 kingbase.conf 中添加或修改以下参数
listen_addresses = '*'
port = 54321
wal_level = replica
max_wal_senders = 5
wal_keep_segments = 64
```

**预期结果**：主节点已配置为支持流复制模式，允许接收来自备节点的同步请求。

### 步骤 3：配置认证与启动主节点
编辑 `pg_hba.conf` 允许备节点 IP 进行流复制认证连接。

```bash
# 在 pg_hba.conf 中添加
# TYPE  DATABASE        USER            ADDRESS                 METHOD
host    replication       kingbase        <备节点IP>/32             md5
```

启动主节点实例：
```bash
sys_ctl start -D /data/kingbase/data1
```

**预期结果**：主节点服务启动成功，可通过 `psql -h localhost -p 54321 -U kingbase -d kingbase` 连接并查询数据。

### 步骤 4：部署备节点并同步数据
在备节点服务器上执行相同的解压和初始化操作，然后使用 `sys_ctl` 或 `ksql` 工具进行主备同步。

```bash
# 在备节点上，使用 sys_repl 工具或 pg_basebackup 进行基础备份恢复
# 假设主节点 IP 为 192.168.1.100
sys_repl primary -h 192.168.1.100 -p 54321 -U kingbase -d kingbase -D /data/kingbase/data1_backup
```

或者使用标准的 `pg_basebackup` 命令（KingbaseES 兼容 PostgreSQL 生态，支持该标准命令）：
```bash
pg_basebackup -h 192.168.1.100 -p 54321 -U kingbase -D /data/kingbase/data1 -Fp -Xs -P
```

**预期结果**：备节点数据目录被主节点数据完整复制，包含相同的 WAL 日志段。

### 步骤 5：配置备节点并启动
在备节点上创建 `standby.signal` 文件以标识其为备节点，并配置 `kingbase.conf`。

```bash
# 创建 standby.signal 文件
touch /data/kingbase/data1/standby.signal

# 配置 kingbase.conf
primary_conninfo = 'host=192.168.1.100 port=54321 user=kingbase password=<your_password>'
recovery_target_timeline = 'latest'
```

启动备节点：
```bash
sys_ctl start -D /data/kingbase/data1
```

**预期结果**：备节点启动成功，开始从主节点拉取 WAL 日志并应用，进入恢复模式。

## 第三部分：验证方法

部署完成后，需通过以下命令验证集群状态是否正常。

1.  **检查主备角色**：
    在主节点执行 SQL 查询：
    ```sql
    SELECT pg_is_in_recovery();
    ```
    *   主节点应返回 `f` (false)。
    *   备节点应返回 `t` (true)。

2.  **检查同步状态**：
    在主节点执行：
    ```sql
    SELECT client_addr, state, sync_state FROM pg_stat_replication;
    ```
    *   预期结果中应看到备节点的 IP 地址，且 `state` 为 `streaming`，`sync_state` 为 `async` 或 `sync`（取决于配置）。

3.  **数据一致性验证**：
    在主节点创建测试表并插入数据，在备节点查询验证是否同步可见。

## 第四部分：注意事项

*   **防火墙与安全组**：确保主备节点之间的端口（默认 54321）及 WAL 复制端口在防火墙中开放。
*   **时钟同步**：集群节点间必须保持 NTP 时钟同步，时钟差异过大会导致复制延迟或故障切换异常。
*   **权限管理**：数据库实例目录的属主必须为 `kingbase` 用户，避免权限错误导致启动失败。
*   **版本一致性**：确保主备节点安装的 KingbaseES 版本完全一致，避免兼容性问题。

> **提示**：在生产环境中，建议结合 KES OPS 或 KEMCC 等运维管控平台进行集中监控，以便及时发现集群异常。

## 结语

完成 KingbaseES 集群的基础部署后，你的 ERP 系统便拥有了一个高可用的数据库底座。下一步，建议进行压力测试以验证集群在 ERP 典型业务负载下的性能表现，并根据实际业务需求调整 `shared_buffers`、`work_mem` 等内存参数。对于从 Oracle 或 MySQL 迁移数据的场景，可进一步评估使用 KFS 进行异构数据同步，以实现平滑割接。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准
