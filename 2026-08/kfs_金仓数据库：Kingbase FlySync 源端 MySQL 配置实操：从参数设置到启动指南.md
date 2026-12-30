# 金仓数据库：Kingbase FlySync 源端 MySQL 配置实操：从参数设置到启动指南

结合金仓数据库的落地实践，本文对核心概念、操作步骤与验证方法进行了系统整理。

![Kingbase FlySync 源端 MySQL 配置实操与启动指南配图](http://192.168.0.139:8001/images/38e9f45d3a4e.png)

本文旨在指导运维工程师完成**电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）**将 MySQL 数据库配置为源端的完整流程。通过本文，您将掌握从源端权限申请、核心配置文件编写到全量/增量切换启动的实操步骤，实现从历史数据全量迁移到增量实时同步的高效衔接。

## 1. 操作目标与环境准备

### 1.1 本文目标
明确本文旨在指导运维人员完成 KFS 将 MySQL（5.7/8.0）配置为源端的完整流程，实现从全量迁移到实时增量同步的无缝切换。

### 1.2 适用版本与环境
- **KFS 版本**：V1R1 及以上（推荐 V2.0）。
- **源端数据库**：MySQL 5.7 或 8.0。关于详细兼容性列表，可参考 [KingbaseES MySQL兼容性说明文档](https://docs.kingbase.com.cn/cn/KES-V9R1C10/application/application-develop-guide/kes-vs-mysql/)。
- **目标环境**：Linux 操作系统（KFS 部署端）。

### 1.3 前置检查清单
- 确认 MySQL 已开启 Binlog（格式必须为 ROW 或 MIXED）。
- 确认 KFS 安装包已解压至指定目录。
- 确认源端 MySQL 已创建专用同步账号。

**💡 建议**：在开始配置前，务必确认源端 MySQL 与 KFS 部署服务器之间的网络连通性，确保防火墙端口（默认 3306）已开放，保障后续启动时连接稳定。

## 2. 源端 MySQL 数据库权限配置

### 2.1 Binlog 配置要求
作为 CDC（变更数据捕获）的核心依赖，源端 MySQL 的 Binlog 配置至关重要。
- 修改 `my.cnf` 配置文件，确保 `binlog_format` 设置为 `ROW`。
- 确保 `binlog_row_image` 设置为 `FULL`，以完整记录行变更数据。
- **预期结果**：重启 MySQL 服务后，执行 `SHOW VARIABLES LIKE 'binlog_format';` 应返回 `ROW`。

### 2.2 同步账号权限申请
- 创建专用同步用户（例如 `fs_user`），严禁使用 root 账号，以降低安全风险。
- 授予该用户 `REPLICATION SLAVE`, `REPLICATION CLIENT`, `SELECT` 等必要权限。
- **注意**：权限配置准确是 KFS 正常读取 Binlog 的前提，请仔细核对权限范围。

### 2.3 权限验证方法
- 在 MySQL 客户端执行 `SHOW GRANTS FOR 'fs_user'@'%';` 检查权限是否生效。
- **验证方法**：执行后应看到包含 `REPLICATION SLAVE` 和 `REPLICATION CLIENT` 的授权语句。

## 3. KFS 核心配置文件 (`flysync.ini`) 实操

### 3.1 配置文件位置
- 定位 KFS 安装目录下的 `flysync.ini` 文件。该文件是控制同步行为的核心配置文件。关于 KFS 的详细部署与配置步骤，可参考 [金仓KFS部署实战：从环境准备到迁移](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)。

### 3.2 关键参数详解
在 `flysync.ini` 中，需重点配置 `replicator` 进程及 MySQL 连接参数。
- **连接参数**：配置 `replicator.extractor.dbms.host`, `port`, `user`, `password` 以指向源端 MySQL。
- **LOB 大对象处理**：
  - `replicator.extractor.dbms.enableLob`：设置为 `true` 以开启大对象解析，确保大字段完整同步。
  - `replicator.extractor.dbms.maxLobSize`：设置最大解析大小，上限为 200000000 字节（约 200MB）。
- **版本适配**：不同版本参数项可能微调，请以官方技术资料为准。

**💡 建议**：对于包含大量大字段（如 BLOB, CLOB）的表，务必开启 `enableLob` 并合理设置 `maxLobSize`，保障数据同步的完整性与性能。

### 3.3 配置示例与验证
- 配置完成后，**验证方法**：使用 `fsrepctl -service mysql check` 命令检查配置语法是否正确。
- **预期结果**：命令执行后应返回配置检查通过，无语法错误提示。

## 4. 启动与链路切换指南

### 4.1 离线初始化阶段
- 执行 `replicator start offline` 命令。
- **预期结果**：此阶段 KFS 将连接源端进行全量数据拷贝，进程状态显示为离线初始化中。

### 4.2 在线同步切换
- 待全量数据拷贝完成后，执行 `fsrepctl -service mysql online` 命令。实现从历史数据全量迁移到增量实时同步的高效衔接，具体迁移最佳实践可查阅 [KingbaseES MySQL至KingbaseES文档](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/best_practice/mysql_best_practice)。
- **预期结果**：系统开始从全量备份点继续增量解析 MySQL 源端数据，实现实时同步。

### 4.3 状态监控
- 查看 `replicator` 进程状态，确认进程是否存活。
- 观察同步延迟情况，确保延迟在可接受范围内。

## 5. 验证测试与数据比对

### 5.1 同步链路验证
- 在源端 MySQL 写入测试数据（如 INSERT 一条记录）。
- **预期结果**：观察目标端（KES）是否在秒级内同步到该条记录。

### 5.2 命令行数据比对
- 使用 `console/bin/cmdcompare` 工具进行数据一致性校验。
- 配置文件路径：`console/conf/table.properties`。
- **注意**：命令行比对功能推荐在无增量数据同步的场景下使用，以确保比对结果的一致性。

## 6. 常见问题与快速排查 (FAQ)

**Q: KFS 支持哪些版本的 MySQL 作为源端？**A: 支持 MySQL 5.7 和 8.0 版本。KFS V1R1 及以上版本均支持。**Q: 配置文件中关于大对象（LOB）的参数如何设置？**A: 需设置 `replicator.extractor.dbms.enableLob` 为 true 以开启解析，`replicator.extractor.dbms.maxLobSize` 限制最大解析大小为 200MB (200000000 字节)。**Q: 如何从全量同步切换到增量实时同步？**A: 先执行 `replicator start offline` 进行全量，待全量完成后，执行 `fsrepctl -service mysql online` 开启增量解析。**Q: 使用命令行进行数据比对有什么限制？**A: 命令行比对功能推荐在无增量数据同步的场景下使用，以确保比对结果的一致性。**Q: 如果源端 MySQL 的 NTP 时间不同步，会影响 KFS 运行吗？**
A: 通常会有警告，但不影响核心同步功能的正常运行，建议生产环境仍保持时间同步。

## 7. 最佳实践建议

- **生产环境建议开启 NTP 同步**：确保 KFS 部署端与源端 MySQL 时间一致，避免日志解析时的时间戳错乱。
- **定期清理历史 Binlog 的策略**：根据同步延迟和存储容量，制定合理的 Binlog 保留策略，防止磁盘爆满。
- **全量与增量切换时的流量控制建议**：在业务高峰期避免执行全量初始化，建议在业务低峰期进行 `replicator start offline` 操作，以减少对源端数据库的 I/O 压力。
