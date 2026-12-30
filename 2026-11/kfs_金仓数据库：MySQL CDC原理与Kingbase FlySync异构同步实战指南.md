# 金仓数据库：MySQL CDC原理与Kingbase FlySync异构同步实战指南

围绕金仓数据库在实际项目中的应用，本文梳理了相关技术要点与实施经验，供技术团队参考。

![文章示意图](http://192.168.0.139:8001/images/cf0f7ae4ceb0.png)


在构建现代数据架构时，实时数据同步是连接业务数据库与分析型数据仓库的关键桥梁。许多技术管理者常将“全量搬运”与“增量追踪”混淆，导致系统负载过高。理解**变更数据捕获（CDC, Change Data Capture）**的核心价值，在于利用数据库日志机制，仅记录数据的“变化”本身，从而实现低延迟、高吞吐的数据流转。

**电科金仓异构数据同步软件Kingbase FlySync（简称KFS）** 是一款专注于异构数据实时同步的企业级工具。它不直接查询业务表，而是通过解析源端数据库的底层日志（如MySQL的binlog），提取增、删、改动作，并将其封装为标准化的数据流同步至目标端。这种机制使得KFS能够跨越不同的数据库引擎，实现MySQL到KingbaseES、Oracle等异构数据库的高效同步。

### MySQL CDC机制与KFS的解析原理

在MySQL生态中，CDC主要依赖于**binlog（二进制日志）**。binlog记录了所有修改数据的SQL语句或事件。当KFS连接MySQL源端时，它通过MySQL主从复制协议，伪装成一个标准的“从库（Slave）”，向主库申请获取这些binlog日志。

**KFS通过解析binlog日志，提取出数据变更的具体动作，并将其封装成DBMS数据流同步至目标端。**

这意味着，无论目标端是KingbaseES、Oracle还是其他关系型数据库，KFS都能将这些“变化动作”翻译过去。这就是**异构同步**的核心优势：源端和目标端无需使用相同的数据库引擎，只要KFS能读懂源端的日志格式，即可实现数据的无缝流转。

### KFS对MySQL源端的精细化配置

KFS对binlog的解析并非简单的文本读取，而是一个涉及路径定位、事务分片、中继日志管理等多个维度的工程过程。为了确保在高并发和网络波动场景下的稳定性，KFS提供了丰富的参数配置能力。

#### 1. 日志定位与路径配置
KFS首先需要明确日志的存储位置。在默认配置下，MySQL的binlog目录位于 `/var/log/mysql`，文件名模式通常为 `mysql-bin`。DBA可以通过以下参数进行自定义配置：
*   `replicator.extractor.dbms.binlog_dir`：指定MySQL数据库binlog存放目录。
*   `replicator.extractor.dbms.binlog_file_pattern`：指定MySQL源端binlog名称模式。

#### 2. 事务分片与内存管理
为了应对大事务导致的内存溢出或传输阻塞，KFS引入了**事务分片**机制。
*   `replicator.extractor.dbms.transaction_frag_size`：根据事务字节大小进行分片，默认值为 `1000000` 字节。
该机制确保即使面对大型交易事务，KFS也能将其拆分为小块进行传输，保证数据有序到达目标端。

#### 3. 中继日志（RelayLog）与缓冲机制
KFS支持使用RelayLog作为中转站，以增强同步的稳健性。
*   `replicator.extractor.dbms.useRelayLogs`：是否启用RelayLog功能，默认开启（`true`）。
*   `replicator.extractor.dbms.relayLogRetention`：RelayLog自动删除策略保留的文件数量，默认保留 `10` 个。
*   `replicator.extractor.dbms.relayLogReadTimeout`：解析远程读取MySQL binlog的超时时间，默认 `30` 秒。

通过中继日志机制，KFS实现了日志的缓冲与自动清理，既保障了断点续传的能力，又有效控制了磁盘占用。

#### 4. 其他关键超时与标识配置
*   `replicator.extractor.dbms.binlogReadTimeout`：读取binlog中整个事务的超时时间，默认 `120` 秒。
*   `replicator.extractor.dbms.serverId`：从MySQL下载binlog时的唯一标识，默认 `1`。
*   `replicator.extractor.dbms.relayLogWaitTimeout`：获取RelayLog的等待超时时间，默认 `0`。
*   `replicator.extractor.dbms.usingBytesForString`：解析字符串时是否采用字节解析，默认 `true`。

### 断点续传与数据一致性保障

在实际生产环境中，网络中断或服务重启可能导致同步任务失败。如果同步中断后需要从头开始，将造成巨大的资源浪费和数据不一致风险。

KFS支持**指定同步断点**进行恢复。这类似于视频播放中的“断点续播”功能，允许用户从特定的日志点继续同步，而非重头开始。

在KFS中，管理员可以通过命令行工具 `fsrepctl` 指定具体的binlog文件和事件位置来启动同步。例如：
`fsrepctl -service XXXXX online -from-event mgr-binlog.004323:190:-1`

该命令指示KFS从 `mgr-binlog.004323` 文件的第190个事件开始同步。这种精确到事件级别的断点控制，确保了数据的一致性和完整性，有效避免了重复同步或数据遗漏。

### KFS在异构同步中的适用场景与特性

KFS适用于需要将MySQL数据实时同步到异构数据库（如KingbaseES、Oracle等）的场景，尤其适合对数据一致性要求高、需要断点续传能力的生产环境。

**服务端支持与管控台现状**
目前，KFS的MySQL源端解析功能在服务端已全面支持，提供了上述所有高级参数配置能力。需要注意的是，管控台界面暂未开放直接配置这些底层解析参数。这一设计旨在平衡灵活性与易用性：高级用户或自动化运维脚本可以通过命令行或配置文件灵活调用底层能力，而普通用户可通过标准流程完成基础配置。

### 常见技术疑问解答

**Q：KFS是否支持SQL Server的CDC同步？**
A：KFS的核心CDC机制主要基于MySQL的binlog日志解析。关于SQL Server CDC（通常基于事务日志或触发器）的具体支持情况、参数配置及适用版本，建议查阅最新的产品技术资料或联系官方技术支持获取准确信息。在现有公开的技术资料中，主要聚焦于MySQL源端的成熟能力。

**Q：KFS的全量搬迁和增量同步性能有何区别？**
A：全量搬迁和增量同步是两种不同的数据同步模式。在1C2G的标准测试环境下，KFS的增量同步能力约为每天50GB。而全量搬迁的对外参考性能约为200GB/小时。需要注意的是，这些性能指标受硬件配置、网络带宽和数据复杂度影响，实际部署时建议根据现场环境进行压测验证，不承诺所有场景均能达到线性外推的性能值。

**Q：KFS是否支持自定义端口？**
A：是的，KFS支持自定义端口配置。默认情况下，Console的HTTP端口为8089，HTTPS端口为8088；Manager的HTTP端口为8090。这些默认端口可根据实际网络规划进行调整，源数据库和目标数据库的端口也需按实际配置指定，确保网络可达性和安全性。

**Q：KFS在异构同步中如何处理数据格式差异？**
A：KFS通过解析源端的日志事件（如MySQL的binlog），提取出通用的数据变更动作（Insert、Update、Delete），并将其封装为DBMS标准数据流。在目标端，KFS会根据目标数据库的语法和类型映射规则，将这些动作转化为目标库可执行的SQL或API调用。这种“中间件”式的处理方式，屏蔽了源端和目标端的异构差异，实现了数据的无缝流转。
