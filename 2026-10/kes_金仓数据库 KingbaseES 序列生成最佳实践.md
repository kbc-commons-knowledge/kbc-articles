# 金仓数据库 KingbaseES 序列生成最佳实践

结合金仓数据库的落地实践，本文对核心概念、操作步骤与验证方法进行了系统整理。

![文章示意图](http://192.168.0.139:8001/images/bbee04e9cd1d.png)


在使用 KingbaseES 进行表结构设计时，如何高效且规范地生成唯一标识符是开发者经常面临的问题。虽然许多开发者习惯使用自增整数列，但在金仓数据库（KingbaseES）中，利用[序列（Sequence）](https://docs.kingbase.com.cn/cn/KES-V9R1C10/administration/DB_Obj_Mgmt/15managing-sequence)配合显式调用序列生成器，是更为灵活且符合大型系统架构要求的最佳实践。本指南旨在帮助你掌握在 KingbaseES 数据库中正确创建和管理序列的方法，避免常见陷阱，确保数据生成的高效性与一致性。

你需要准备一个已安装的 KingbaseES 数据库实例，并具备相应表的 `CREATE`、`INSERT` 权限。操作完成后，你将能够熟练运用序列机制为业务表生成连续、无冲突的主键或唯一标识，并理解其在高并发场景下的性能表现及维护要点。

## 一、前置条件

在开始操作之前，请确保满足以下环境与权限要求：

1.  **数据库环境**：已部署并运行 KingbaseES 版本。
2.  **连接工具**：使用 `ksql` 客户端或 KES Studio 等管理工具连接到目标数据库。
3.  **权限要求**：当前登录用户需拥有目标 Schema 下的 `CREATE` 权限，以及目标表的 `INSERT`、`SELECT` 权限。
4.  **基础认知**：了解 SQL 基本语法，理解序列（Sequence）作为独立对象与表数据的解耦特性。

## 二、操作步骤

本部分将指导你从零开始创建序列，并将其应用于表的主键生成中。

### 步骤 1：创建序列对象

序列是数据库中的独立对象，用于生成唯一的整数序列。建议为每个需要自增 ID 的表创建独立的序列，以便独立控制起始值、步长和缓存策略。

在命令行或查询工具中执行以下 SQL 语句：

```sql
-- 创建名为 seq_user_id 的序列
-- START WITH 1: 起始值为 1
-- INCREMENT BY 1: 每次递增 1
-- NOCACHE: 不缓存序列值，确保绝对连续（生产环境高并发时建议适当调整 CACHE）
-- NOCYCLE: 循环关闭，达到最大值后报错
CREATE SEQUENCE seq_user_id
    START WITH 1
    INCREMENT BY 1
    NOCYCLE;
```

**预期结果**：
执行成功后，数据库返回 `CREATE SEQUENCE` 消息。此时，序列对象已创建，但尚未关联任何表。

### 步骤 2：创建使用序列的表

接下来，创建一张测试表，并在插入数据时显式调用序列。虽然 KingbaseES 支持 `SERIAL` 类型简化操作，但在复杂业务逻辑和迁移场景中，显式管理序列更利于后期维护。

```sql
-- 创建用户信息表
CREATE TABLE t_user (
    user_id INTEGER NOT NULL PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**预期结果**：
数据库返回 `CREATE TABLE` 消息，表结构创建成功。

### 步骤 3：插入数据并获取序列值

在插入数据时，使用 `nextval()` 函数获取序列的下一个值。这是确保主键唯一性的关键步骤。

```sql
-- 插入一条测试数据
INSERT INTO t_user (user_id, username)
VALUES (nextval('seq_user_id'), 'test_user_01');

-- 再次插入，验证序列是否自动递增
INSERT INTO t_user (user_id, username)
VALUES (nextval('seq_user_id'), 'test_user_02');
```

**预期结果**：
数据库返回 `INSERT 0 1` 两次。此时，`t_user` 表中应有两行数据，`user_id` 分别为 1 和 2。

### 步骤 4：验证序列当前值

为了确保后续插入或重置序列时不会发生主键冲突，需要掌握如何查询序列的当前状态。

```sql
-- 查看序列当前值
SELECT currval('seq_user_id');

-- 查看序列详细信息（包括 last_value, is_called 等）
SELECT * FROM seq_user_id;
```

**预期结果**：
`currval()` 返回最后一次 `nextval()` 生成的值（即 2）。查询序列对象本身会显示 `last_value` 为 2，`is_called` 为 `t` (true)，表示最后一次调用已消耗了该值。

## 三、验证方法

操作完成后，通过以下步骤验证序列是否正常工作：

1.  **数据连续性检查**：
    执行 `SELECT * FROM t_user ORDER BY user_id;`，确认 `user_id` 列的值是否按预期递增，且无重复值。

2.  **序列同步性检查**：
    手动插入一条指定 ID 的数据（例如 ID 为 100），然后再次执行 `INSERT INTO t_user (user_id, username) VALUES (nextval('seq_user_id'), 'test_user_03');`。
    **预期结果**：新插入的数据 ID 应为 101，证明序列在手动干预后仍能正确递增，未出现断层或回退。

3.  **并发安全性测试**（可选）：
    在两个不同的会话中同时执行 `SELECT nextval('seq_user_id');`。
    **预期结果**：两次返回的值应不同，且差值为 1。这证明了序列在高并发环境下的原子性和安全性。

## 四、注意事项

在使用序列生成器时，以下关键点需要特别注意：

> **提示 1：避免使用 `lastval()` 依赖当前会话**
> `lastval()` 返回当前会话最后一次 `nextval()` 的值。如果在同一个会话中调用了其他序列的 `nextval()`，`lastval()` 将返回那个新序列的值，而非预期值。**最佳实践**是始终显式使用 `nextval('序列名')`，以确保代码的可读性和安全性。

> **提示 2：缓存策略对性能的影响**
> 默认情况下，KingbaseES 可能启用序列缓存（NOCACHE 或 CACHE N）。缓存会预先在内存中生成一批序列值，提升 `nextval()` 的性能，但若数据库异常宕机，可能会丢失未写入磁盘的缓存值，导致序列值跳跃。
> **建议**：对于对连续性要求极高且无法容忍跳跃的业务（如财务流水号），请使用 `NOCACHE`；对于高并发主键生成，建议结合具体部署模式（单机或 RAC 集群）及版本特性，使用 `CACHE N` 以平衡性能与数据风险。

> **提示 3：序列与表的解耦管理**
> 不要将序列的生命周期绑定在表的 `DROP` 操作上，除非你明确希望级联删除。通常建议独立管理序列。如果删除了表但未删除序列，序列依然存在并继续增长。建议在删除表前，先评估是否保留序列供其他表使用，或显式 `DROP SEQUENCE`。

> **提示 4：重置序列时的陷阱**
> 当需要重置序列以匹配表中的最大 ID 时，切勿直接使用 `ALTER SEQUENCE ... START WITH 1`，因为这可能导致生成的值与表中现有主键冲突。
> **正确做法**：先查询表中最大 ID，再设置序列起始值。
> ```sql
> -- 安全重置示例
> SELECT setval('seq_user_id', (SELECT COALESCE(MAX(user_id), 0) FROM t_user));
> ```

## 结语

通过本指南，你已经掌握了在 KingbaseES 数据库中创建、使用和管理序列的最佳实践。序列作为数据库层面的独立对象，提供了比应用层生成 ID 更高的可靠性和性能。

**下一步建议**：
1.  **探索序列的高级特性**：研究 `CYCLE`（循环）和 `MINVALUE`/`MAXVALUE` 边界设置，以应对特殊业务场景。
2.  **性能调优**：在高并发写入场景下，观察 `NOCACHE` 与 `CACHE N` 对 `nextval()` 延迟的影响，选择最适合你业务吞吐量的配置。
3.  **监控与维护**：将序列使用纳入日常监控，定期检查序列增长趋势，预防因序列耗尽导致的业务中断。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准
