# 从 Oracle 到人大金仓数据库：Kingbase FlySync 实时同步部署与配置指南

围绕金仓数据库在实际项目中的应用，本文梳理了相关技术要点与实施经验，供技术团队参考。

![Oracle到人大金仓Kingbase FlySync实时同步部署架构图](http://192.168.0.139:8001/images/496364ce764e.png)
本文档旨在指导已采购电科金仓异构数据同步软件 [金仓KFS异构数据实时同步软件](https://www.kingbase.com.cn/product/details_552_584.html)（简称 KFS）的 DBA 与运维工程师，完成从 Oracle 数据库向 KingbaseES（KES）数据库的实时数据同步链路搭建。适用环境：源端 Oracle 10g/11g/12c/19c，目标端 KES V9，操作系统为 CentOS/RHEL 7/8 或 EulerOS。

## 1. 环境准备与前置检查

1. **检查 Oracle 源端归档模式与补充日志**
   执行以下命令确认归档状态：`archive log list`。
   执行以下命令开启补充日志：`ALTER DATABASE ADD SUPPLEMENTAL LOG DATA;`。
   开启补充日志会轻微增加源端数据库 I/O 开销，请在业务低峰期操作，并提前确认存储空间充足。
   预期结果：Oracle 处于 ARCHIVELOG 模式，补充日志已启用。
   验证方法：执行 `SELECT supplemental_log_data_min FROM v$database;`，返回值应为 YES。

2. **规划网络与系统依赖**
   确保 KFS 部署节点与 Oracle 源端、KES 目标端之间 TCP 端口（默认 1521 及 KFS 服务端口）双向连通。
   在 KFS 服务器安装 JDK 1.8 或更高版本，并配置 `JAVA_HOME`。
   预期结果：网络连通测试通过，Java 环境版本符合要求。
   验证方法：执行 `java -version`，输出包含 1.8 或更高版本号。

## 2. Kingbase FlySync 安装部署

1. **获取安装包并解压**
   将官方提供的 KFS 安装包上传至 `/opt/kfs` 目录。
   ```bash
   # 适配 Linux x86_64 环境，解压至指定目录
   tar -zxvf kfs_install_package.tar.gz -C /opt/kfs
   ```
   预期结果：`/opt/kfs` 目录下生成 `bin`、`conf`、`lib` 等标准目录结构。
   验证方法：执行 `ls /opt/kfs/bin`，应看到 `ksync` 及相关管理脚本。更多部署细节与避坑指南，可查阅 [金仓KFS部署实战：从环境准备到迁移](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)。

2. **配置运行环境变量**
   编辑 `/etc/profile` 或 `~/.bashrc`，追加以下内容：
   ```bash
   # 适配 KFS 运行环境，需根据实际安装路径调整
   export KFS_HOME=/opt/kfs
   export PATH=$KFS_HOME/bin:$PATH
   ```
   预期结果：当前会话可识别 KFS 命令。
   验证方法：执行 `source /etc/profile` 后，输入 `ksync --version`，返回对应版本号即成功。

3. **初始化同步服务目录**
   执行初始化脚本创建必要的日志与状态目录：
   ```bash
   cd $KFS_HOME/bin
   # 初始化数据目录，需确保路径存在且权限正确
   ./ksync-init --init-dir /data/kfs_data
   ```
   预期结果：`/data/kfs_data` 目录生成 `extract`、`apply`、`log` 子目录。
   验证方法：检查 `/data/kfs_data` 权限，确保运行 KFS 的用户拥有读写权限。

## 3. 关键配置步骤（以 Oracle 19c 源端为例）

1. **选择解析方式**
   KFS 支持 Logminer 与 Redo 两种解析引擎。标准单机环境推荐使用 Logminer，RAC 或 ADG 架构可根据负载选择 Redo 方式。具体参数映射规则与线程数配置需严格参照官方技术资料。
   预期结果：解析引擎参数已写入配置文件。

2. **编写同步链路配置**
   编辑 `conf/ksync.ini`，配置源端与目标端连接信息：
   ```ini
   # 适配 Oracle 10g-19c 源端 / KES V9 目标端
   [source]
   type=oracle
   host=192.168.1.100
   port=1521
   service_name=ORCL19C
   user=ksync_user
   password=***
   parse_mode=logminer

   [target]
   type=kes
   host=192.168.1.200
   port=54321
   service_name=kes_v9
   user=kes_admin
   password=***
   ```
   配置文件包含明文密码，部署完成后请立即修改文件权限为 `chmod 600 ksync.ini`，防止未授权访问。
   预期结果：配置文件语法校验通过，源端连接字符串格式正确。
   验证方法：执行 `ksync config check`，返回 `Config check passed` 表示格式无误。

3. **配置 Oracle 端同步用户权限**
   在 Oracle 数据库执行授权脚本，赋予同步账号 Logminer 读取权限：
   ```sql
   GRANT CONNECT, RESOURCE TO ksync_user;
   GRANT SELECT ANY TABLE TO ksync_user;
   GRANT FLASHBACK ANY TABLE TO ksync_user;
   -- 具体权限清单请参照官方文档对应版本要求
   ```
   预期结果：同步用户具备读取数据字典与日志的权限。
   验证方法：使用 `ksync_user` 登录 Oracle，执行 `SELECT * FROM v$log;` 验证权限。

4. **启动同步服务**
   启动 Extract 进程捕获源端变更，启动 Apply 进程写入目标端：
   ```bash
   # 启动 Extract 捕获进程
   ksync start extract --conf /opt/kfs/conf/ksync.ini
   # 启动 Apply 写入进程
   ksync start apply --conf /opt/kfs/conf/ksync.ini
   ```
   预期结果：Extract 与 Apply 进程状态显示为 RUNNING。
   验证方法：执行 `ksync status`，查看进程状态列输出 `RUNNING`，且无 `ERROR` 级别日志。

## 4. 验证测试与链路健康检查

1. **基础连通性验证**
   观察 Extract 进程日志，确认已成功连接 Oracle 源端并读取到 SCN 号。
   预期结果：日志中出现 `Connected to source database successfully` 及初始 SCN 记录。
   验证方法：执行 `tail -f /data/kfs_data/log/extract.log`，搜索 `SCN` 关键字。

2. **数据一致性验证**
   在 Oracle 源端指定同步表插入测试记录：
   ```sql
   INSERT INTO test_sync_table (id, name) VALUES (1001, 'kfs_test_data');
   COMMIT;
   ```
   预期结果：目标端 KES V9 数据库实时写入相同记录。
   验证方法：登录 KES V9，执行 `SELECT * FROM test_sync_table WHERE id=1001;`，数据应即时返回。

3. **延迟监控**
   查看 KFS 监控面板或状态命令输出，关注 `Lag` 指标。
   预期结果：同步延迟保持在毫秒级，无持续堆积。
   验证方法：执行 `ksync monitor lag`，输出 `Current Lag: 0ms` 或 `< 100ms` 表示链路健康。

## 5. 常见问题与解决方案

**Q: Kingbase FlySync (KFS) 是否支持 Oracle 19c 作为源端？具体支持哪些解析方式？**
A: 支持。KFS 完全支持 Oracle 10g 至 19c 作为源端，提供 Logminer 和 Redo 两种解析方式，具体选择需根据数据库架构（单机/RAC/ADG）决定。

**Q: KFS 能否将数据实时同步到 Oracle 作为目标端？**
A: KFS 支持将数据实时同步至 Oracle 10g、11g、12c 作为目标端。针对 Oracle 19c 作为目标端的详细配置和兼容性，建议查阅最新官方技术资料或联系技术支持获取特定版本说明。

**Q: 在 Oracle RAC 环境下，KFS 如何配置以确保高可用？**
A: KFS 支持 Oracle RAC 作为源端，可通过配置 Logminer 或 Redo 解析方式实现。需确保 RAC 节点间的网络互通及共享存储（如 Redo 日志）可访问。

**Q: KFS 安装后，如何验证同步链路是否正常工作？**
A: 建议在 Oracle 源端插入测试数据，观察目标端（KES）是否实时同步该数据；同时检查 KFS 管理界面或日志中的“延迟（Lag）”指标是否为 0 或毫秒级。

**Q: KFS 和 KES 是什么关系？安装时需要注意什么？**
A: KFS（Kingbase FlySync）是异构数据同步软件，KES（Kingbase Enterprise）是数据库产品。两者是独立产品，需分别安装部署，切勿混淆。KFS 负责捕获和传输数据，KES 负责存储数据。

## 6. 最佳实践建议

💡 **建议**：解析方式选型时，Oracle 19c 标准单机优先使用 Logminer，RAC/ADG 环境根据负载选择 Redo 或 Logminer。Redo 方式在极高并发场景下性能表现优异，但配置复杂度较高。
💡 **建议**：部署完成后，立即配置 KFS 状态监控与延迟阈值告警。建议将同步延迟告警阈值设置为 5 秒，以便在链路异常时第一时间介入。
💡 **建议**：在进行 Oracle 端 DDL 变更前，需评估 KFS 的兼容性。异构同步对 DDL 的捕获存在特定窗口期，建议在变更窗口内执行，并提前备份同步链路配置。对于高可用与容灾场景，可进一步参考 [基于Kingbase FlySync构建异地多活集群](https://www.kingbase.com.cn/news/details_584_22155.html) 的架构设计。
