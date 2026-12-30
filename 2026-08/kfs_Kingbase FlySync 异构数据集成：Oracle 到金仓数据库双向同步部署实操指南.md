# Kingbase FlySync 异构数据集成：Oracle 到金仓数据库双向同步部署实操指南

![Kingbase FlySync 异构数据集成架构图，展示 Oracle 与金仓数据库双向实时同步流程](http://192.168.0.139:8001/images/4f37058bcd98.png)

本文档旨在指导 DBA 和运维工程师完成电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）的部署，实现 Oracle 数据库与 KingbaseES（KES）数据库之间的双向实时数据同步。本文基于官方技术白皮书及实测环境编写，适用于需要构建异地容灾、数据集中共享或云迁移场景的运维团队。

**适用环境**：
- **源端数据库**：Oracle 11g (11.2.0.4) 及以上版本。
- **目标端数据库**：KingbaseES V8 或 V9 系列。
- **操作系统**：中标麒麟、银河麒麟、CentOS 等 Linux 发行版，或 Windows Server。
- **硬件架构**：支持 x86、龙芯、飞腾、鲲鹏等主流架构。

## 1. 环境准备与依赖检查

在启动部署前，必须确认底层环境满足 KFS 运行要求。**KFS 作为数据同步工具，其稳定性高度依赖源端与目标端的日志解析能力**。

### 1.1 操作系统与资源规划
KFS 提供一体化安装包，支持集中部署（与数据库同机）或分布式部署。
- **Linux 环境**：需准备 `KingbaseFlySync-V00XR00XC00XBXXXXXXXX-Linux-XXXX.tar.gz` 安装包。
- **Windows 环境**：需准备 `KingbaseFlySync-V00XR00XC00XBXXXXXXXX-Windows-XXXX.zip` 安装包。
- **资源建议**：确保服务器内存充足，以支撑同步服务（manager）、管控平台（console）及比对服务（compare）的并发运行。

### 1.2 数据库前置配置
**源端 Oracle 配置**：
需开启归档模式并配置 Log Archive 路径，确保 KFS 能解析物理日志。
```sql
-- 检查归档状态
ARCHIVE LOG LIST;
-- 确保开启归档
ALTER SYSTEM SET LOG_ARCHIVE_FORMAT='%t_%s_%r.arc' SCOPE=SPFILE;
-- 开启补充日志（用于主键/唯一键同步）
ALTER DATABASE ADD SUPPLEMENTAL LOG DATA;
```
**目标端 KES 配置**：
确保 KES 版本为 V8 或 V9，并开启 WAL 日志。
```sql
-- 检查 WAL 状态
SHOW archive_mode;
```

## 2. KFS 安装部署实操

### 2.1 解压与初始化
将安装包解压至指定目录，建议路径不含中文及空格。
```bash
# Linux 示例
tar -zxvf KingbaseFlySync-V001R006C003B20220107-Linux-x86_64.tar.gz -C /opt/kfs
cd /opt/kfs
```

### 2.2 图形化安装（推荐）
运行安装脚本，按照向导完成组件安装。KFS 核心组件包括服务中心、管控平台、比对服务及同步程序。
```bash
# 启动安装程序
./install.sh
```
**预期结果**：安装程序自动检测依赖，提示安装成功，并在 `/opt/kfs` 下生成 `manager`、`console`、`replicator` 等目录。

### 2.3 服务启动与验证
安装完成后，需启动 KFS 核心服务。
```bash
# 启动服务中心
./bin/manager.sh start
# 启动管控平台
./bin/console.sh start
```
**验证方法**：执行 `./bin/manager.sh status`，应显示所有组件状态为 `Running`。

## 3. 核心配置：Oracle 到 KES 双向同步

双向同步的核心在于建立两条互为源端和目标端的单向链路，并配置防回环机制。

### 3.1 链路规划
- **链路 A**：Oracle (源) -> KES (目标)
- **链路 B**：KES (源) -> Oracle (目标)

### 3.2 配置防回环参数（关键步骤）
在配置同步任务时，必须在目标端（KES）的同步属性中设置 `property=replicator.log.slave.updates=false`。该参数指示 KFS 忽略由同步服务自身产生的日志变更，仅捕获业务库的原始变更，从而确保双向数据流转的稳定性。

```properties
# 链路 A 配置示例 (Oracle -> KES)
# 在 KES 端作为目标时，需确保不捕获 KFS 写入的日志
property=replicator.log.slave.updates=false
```

### 3.3 启动同步链路
通过管控平台（Console）或命令行工具创建任务。
```bash
# 命令行创建同步任务示例
./bin/replicator.sh create_task \
  --task_name "Oracle_to_KES_Loop" \
  --source_type "ORACLE" \
  --target_type "KES" \
  --source_host "192.168.1.10" \
  --target_host "192.168.1.20" \
  --property "replicator.log.slave.updates=false"
```
**预期结果**：任务创建成功，状态显示为 `Running`，并开始进行全量数据迁移。

## 4. 验证测试与故障排查

### 4.1 全量与增量同步验证
在全量迁移完成后，KFS 自动切换至增量同步模式。
- **验证方法**：在 Oracle 端插入测试数据，观察 KES 端是否在秒级内出现相同数据。
- **验证命令**：查看同步延迟状态。
```bash
./bin/manager.sh show_status --task_name "Oracle_to_KES_Loop"
```
**预期输出**：应显示 `Lag Time: 0ms` 或极小数值，表明实时同步正常。

### 4.2 双向数据一致性校验
利用 KFS 内置的比对功能，校验两端数据一致性。
```bash
./bin/compare.sh verify \
  --task_name "Oracle_to_KES_Loop" \
  --table "TEST_TABLE"
```
**预期结果**：若数据一致，输出 `Consistency Check Passed`；若发现差异，KFS 可自动执行修复操作。

### 4.3 常见异常处理
若同步中断，检查日志文件 `logs/replicator.log`。
- **网络中断**：KFS 具备断点续传能力，网络恢复后自动重连。
- **数据冲突**：若两端同时修改同一行数据，需检查业务逻辑是否允许，并利用比对工具进行人工或自动修复。

## 5. 常见问题 (FAQ)

**Q: 在 Oracle 到 KES 的双向同步中，如何防止数据在两端互相覆盖形成死循环？**A: 必须在配置同步链路时，针对目标端（KES）的写入操作设置 `property=replicator.log.slave.updates=false` 参数，确保 KFS 只捕获业务库的变更，不捕获同步服务产生的日志变更。**Q: KFS 支持哪些版本的 KingbaseES 和 Oracle？**A: 根据实测案例，支持 KingbaseES V8 (如 V008R006) 和 V9 系列，源端支持 Oracle 11g (11.2.0.4) 及以上版本。具体需参照官方兼容性矩阵。**Q: KFS 可以安装在 Windows 服务器上吗？还是必须用 Linux？**A: KFS 支持 Windows 和 Linux 平台。Windows 提供 `.zip` 一体化安装包，Linux 提供 `.tar.gz` 包，且支持中标麒麟、银河麒麟等国产操作系统。**Q: 如果双向同步中发生数据冲突（如两端同时修改同一行数据），KFS 如何处理？**A: KFS 具备数据比对与修复功能。在发生冲突时，需结合业务逻辑配置冲突解决策略（如时间戳优先、主键冲突忽略等），并利用 KFS 的比对工具进行事后数据校验与修复。**Q: 部署 KFS 时，它必须和数据库安装在同一台机器上吗？**
A: 集中部署（与数据库同机）是一种常见方案，但 KFS 也支持分布式部署，可根据实际网络环境和性能需求灵活选择。

## 6. 最佳实践与运维建议

在生产环境部署前，务必进行**柔性迁移与双轨并行**演练。
- **原因**：在正式切换业务流量前，保持源端和目标端数据长期双向同步，利用 KFS 的比对功能验证数据一致性，可最大程度降低割接风险。
- **监控**：建议将 KFS 的同步延迟指标接入现有监控平台，设置阈值告警，确保数据流转状态实时可控。

通过遵循上述步骤，您可以构建一个稳定、高效且具备容灾能力的 Oracle 至 KingbaseES 双向同步架构，实现数据在不同平台间的无缝流转。如需了解更多关于**金仓 KFS 异构数据实时同步软件**的详细信息，可参考官方产品文档。此外，对于需要构建**金仓实时数据集成整体方案**的企业，该方案能灵活支持多源异构数据的实时采集、处理和分发，满足大数据和实时分析场景需求。
