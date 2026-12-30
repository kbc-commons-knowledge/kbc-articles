# 金仓数据库KDTS Oracle分区表配置实战：全流程指南与最佳实践

本文以金仓数据库为背景，围绕常见业务场景梳理技术思路、实施路径与注意事项。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


在进行KingbaseES与Oracle之间的数据迁移或同步时，分区表的处理往往是决定项目成败的关键环节。许多DBA和运维人员在面对源端Oracle复杂分区结构（如范围分区、列表分区或哈希分区）时，常因目标端KingbaseES的分区策略映射不当或同步过滤规则配置失误，导致数据丢失或同步中断。本文旨在通过电科金仓（原人大金仓）KingbaseES V9环境下的实操配置，帮助读者掌握从源端准备到目标端验证的全流程，确保分区数据在迁移过程中的完整性与一致性。

完成本指南的操作后，你将能够成功配置金仓KDTS（Kingbase Data Transfer Service）以适配Oracle分区表，实现表结构的自动识别与数据的精准同步。预期结果是：在KingbaseES V9中重建与Oracle一致的分区结构，并通过[KFS（Kingbase FlySync）](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)实现增量数据的实时同步，确保业务切换时数据零差异。

## 一、前置条件与环境准备

在开始配置之前，请确保你的环境满足以下要求，这是保障操作顺利进行的基石。

1.  **软件环境要求**
    *   **源端**：运行Oracle数据库的服务器，需具备网络连通性。
    *   **目标端**：已安装并运行电科金仓 KingbaseES V9 数据库的服务器。请确认 `kingbase.conf` 配置文件中的端口（默认54321）已开放，且 `sys_auth` 系统表中的用户权限配置正确。
    *   **JDK环境**：KDTS和KFS组件运行依赖Java环境，请准备 JDK 1.8 或更高版本，并确保 `JAVA_HOME` 环境变量配置无误。

2.  **权限准备**
    *   **Oracle源端**：需要创建一个具有读取权限的业务用户（如 `KDTS_RAT`），并授予其查询相关分区表的权限。该用户用于抽取源端业务数据及获取重放信息。
    *   **KingbaseES目标端**：你需要以数据库管理员（sys用户）身份登录，拥有创建数据库、表空间及分区表的权限。

3.  **工具准备**
    *   部署好 KDTS 迁移工具，用于结构迁移和全量数据搬迁。
    *   部署好 KFS 同步工具，用于初始搬迁后的实时数据同步。

## 二、操作步骤：Oracle分区表迁移与同步配置

本部分将分步骤指导你完成从结构迁移到增量同步的配置。

### 步骤 1：源端基础数据与权限配置

首先，在Oracle数据库中创建用于同步的用户，并赋予相应权限。

1.  登录Oracle数据库，执行以下SQL创建用户并授权：

```sql
-- 创建同步用户
CREATE USER KDTS_RAT IDENTIFIED BY "oracle";

-- 授予基本权限
GRANT CREATE SESSION TO KDTS_RAT;
GRANT SELECT ANY TABLE TO KDTS_RAT;

-- 针对特定分区表赋予权限（示例）
GRANT SELECT ON schema_name.partition_table TO KDTS_RAT;
```

*   **预期结果**：用户 `KDTS_RAT` 创建成功，且具备查询目标分区表的权限。

### 步骤 2：KingbaseES 目标端结构迁移

使用 KDTS 工具将Oracle的分区表结构迁移到KingbaseES V9。KingbaseES 原生支持范围分区、列表分区、哈希分区及子分区，能够较好地兼容Oracle的分区定义。

1.  启动 KDTS 管理控制台，新建迁移任务。
2.  在“对象选择”阶段，勾选需要迁移的分区表。
3.  在“映射配置”中，确认源端Oracle分区策略与目标端KingbaseES分区类型的对应关系。KingbaseES 会自动识别Oracle的分区键和数据类型。
4.  执行迁移任务。

*   **预期结果**：KingbaseES 中生成与Oracle结构一致的分区表。你可以登录KingbaseES，通过 `SELECT * FROM sys_partition_tables;` 查看分区表对象是否创建成功。

### 步骤 3：KFS 实时同步配置

结构迁移完成后，配置 KFS 进行数据同步。这是处理动态分区和子分区的关键步骤。

1.  在 KFS 配置界面中，添加数据源（Oracle）和接收端（KingbaseES V9）。
2.  **关键配置：白名单与过滤规则**
    由于实际生产环境中，分区表可能根据写入数据动态创建，或者存在普通表挂载为子分区的情况，必须配置底层过滤白名单。
    *   在 KFS 的“同步对象”配置中，将主分区表名及其所有子分区表名加入白名单。
    *   若子分区动态生成，需配置通配符或动态解析规则，确保未显式列出的子分区数据不被过滤。

```properties
# KFS 配置示例片段
sync.objects=partition_table
sync.filter.whitelist=partition_table,partition_table_P1,partition_table_P2
```

*   **预期结果**：KFS 服务启动正常，日志中显示已连接到 Oracle 源端和 KingbaseES 目标端，并开始扫描对象。

### 步骤 4：处理动态分区与子分区挂载

如果业务中存在动态创建分区或普通表转换为子分区的情况，需特别注意 KFS 的过滤机制。

1.  检查 KFS 的同步日志，观察是否有数据被过滤的警告信息。
2.  若发现数据丢失，需更新白名单配置，将新产生的子分区名称纳入监控范围。
3.  重启 KFS 服务以加载新的过滤规则。

*   **预期结果**：同步过程中不再出现因子分区未在白名单中而导致的数据丢弃现象，所有分区数据均能完整同步至 KingbaseES。

## 三、验证方法

操作完成后，必须通过以下方法验证数据的一致性和分区的完整性。

1.  **结构验证**
    在 KingbaseES 中查询分区信息，确认分区数量与 Oracle 端一致。

```sql
-- 在 KingbaseES 中执行
SELECT partitionname, partitiontype 
FROM sys_partition_tables 
WHERE tablename = 'partition_table';
```

*   **预期结果**：返回的分区列表应与 Oracle 端完全匹配。

2.  **数据一致性校验**
    使用 KES DMS（Kingbase Database Migration Service）或自建脚本进行行数比对。

```sql
-- 分别统计源端和目标端的分区数据行数
SELECT partitionname, count(*) 
FROM partition_table 
GROUP BY partitionname;
```

*   **预期结果**：源端与目标端的每个分区数据行数一致，总行数无误。

## 四、注意事项与常见坑

在操作过程中，请特别注意以下关键点，以避免常见故障。

> **⚠️ 动态分区风险**
> 如果分区表是动态创建的，务必在 KFS 中配置动态白名单解析机制。仅配置静态子分区名称会导致新分区数据被过滤，造成数据丢失。这是生产环境中最高频的错误之一。

> **⚠️ 权限隔离**
> 确保 `KDTS_RAT` 用户仅拥有必要的只读权限，遵循最小权限原则，避免在生产环境中使用高权限账户进行同步，以防误操作。

> **⚠️ 字符集兼容**
> KingbaseES 与 Oracle 的字符集可能存在差异（如 AL32UTF8 与 ZHS16GBK）。在结构迁移前，建议检查并统一字符集设置，避免乱码问题。

> **⚠️ 性能调优**
> 对于超大型分区表，全量同步可能耗时较长。建议在业务低峰期执行全量搬迁，并合理配置 KFS 的并发线程数，以平衡同步速度与系统负载。

## 结语

通过上述步骤，你已成功完成了电科金仓 KingbaseES V9 环境下 Oracle 分区表的迁移与同步配置。这不仅实现了数据的无缝流转，也为后续的业务双轨并行上线奠定了坚实基础。

下一步建议：
1.  **压力测试**：在正式切换前，模拟高并发写入场景，验证 KingbaseES 分区表的查询性能与同步延迟。
2.  **监控部署**：结合 KES OPS 或 KEMCC 平台，部署对同步延迟和数据一致性的实时监控告警。
3.  **应急预案**：制定回滚计划，若同步出现严重不一致，能够快速切换回 Oracle 源端。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准
