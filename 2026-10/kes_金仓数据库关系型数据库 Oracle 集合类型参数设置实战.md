# 金仓数据库关系型数据库 Oracle 集合类型参数设置实战

在信创与数据库国产化替代持续推进的背景下，金仓数据库在核心系统中的应用日益广泛，本文对此展开说明。

![文章示意图](http://192.168.0.139:8001/images/159e0af5385e.png)


在进行从 Oracle 到电科金仓 KingbaseES 的异构数据库迁移或应用适配过程中，开发者常面临的一个核心挑战是如何处理 Oracle 特有的集合类型（Collection Types）参数。在 Oracle 数据库中，集合类型常用于存储数组、列表等复杂数据结构，并通过存储过程或函数进行传递。然而，KingbaseES 作为高度兼容 Oracle 语法的企业级关系型数据库，其原生类型系统与 Oracle 存在差异。如果直接迁移包含集合类型参数的 PL/SQL 代码，往往会导致编译错误或运行时异常。

本教程旨在帮助 DBA 和开发者解决这一痛点。通过本实操指南，你将掌握在 KingbaseES 中正确定义、配置及使用集合类型参数的方法。你需要准备的是 KingbaseES V9 环境、基本的 SQL 知识以及对 Oracle 集合类型的理解。操作完成后，你将能够成功在 KingbaseES 中复用或重构原有的集合类型逻辑，确保核心交易系统等关键业务模块在信创改造后，数据交互的完整性与高性能，实现“低成本快速适配”的目标。

## 第一部分：前置条件

在执行集合类型参数设置之前，请确保你的环境满足以下要求，以避免因权限或版本差异导致的操作失败。

1.  **数据库版本要求**
    *   必须使用 **KingbaseES V9** 版本。V9 版本在兼容 Oracle 语法及多模数据支持方面进行了显著增强，是进行此类高级特性适配的首选版本。
    *   请确认版本号为 V9 系列（如 V9.0.x），严禁使用未授权或过期的旧版本。

2.  **用户权限要求**
    *   你需要一个拥有 `CREATEROLE` 或特定对象创建权限的用户账号。通常，`system` 用户或具有 `dba` 角色的用户可以满足要求。
    *   如果你使用的是普通业务用户，请确保该用户对其所属的 Schema 拥有 `CREATE`、`USAGE` 和 `EXECUTE` 权限。

3.  **客户端工具准备**
    *   推荐使用 **KES Studio** 或兼容 PostgreSQL 的通用客户端作为连接工具，它们对 KingbaseES 的语法高亮和错误提示支持较好。
    *   如果使用命令行，请确保安装了 `ksql` 客户端，并能成功连接到目标数据库实例。

4.  **知识储备**
    *   了解 Oracle 中 `TABLE OF` 和 `VARRAY` 的基本概念。
    *   理解 KingbaseES 中 `ARRAY` 类型及 `TABLE` 类型的映射关系。

## 第二部分：操作步骤

KingbaseES 并不直接支持 Oracle 风格的嵌套表（Nested Table）作为 PL/SQL 参数直接传递，但可以通过 `ARRAY` 类型或 `TABLE` 类型结合 PL/SQL 记录来实现类似功能。以下是将 Oracle 集合类型参数适配到 KingbaseES 的标准流程。

### 步骤 1：连接数据库并创建测试 Schema

首先，连接到 KingbaseES 数据库，并创建一个专用的测试 Schema，以便隔离测试代码。

```sql
-- 使用 system 用户登录
ksql -U system -d test

-- 创建测试 Schema
CREATE SCHEMA IF NOT EXISTS collection_test;
SET search_path TO collection_test, public;
```

**预期结果**：
控制台返回 `CREATE SCHEMA`，且后续操作默认在 `collection_test` 下进行。

### 步骤 2：定义集合类型（替代方案）

在 Oracle 中，我们通常先创建 Schema 级的 Collection 类型。在 KingbaseES V9 中，最稳健的方式是利用 `ARRAY` 类型或自定义 `TABLE` 类型。这里演示两种常见场景：

**场景 A：使用 ARRAY 类型（推荐，性能最佳）**
Oracle 的 `VARRAY` 或 `TABLE OF` 在 KingbaseES 中最直接的对应是 `ARRAY`。

```sql
-- 定义一个简单的整数数组类型（KingbaseES 原生支持数组，无需显式 CREATE TYPE，直接使用即可）
-- 但在函数参数中，我们可以直接指定类型为 integer[] 或 varchar[]
```

**场景 B：使用自定义 TABLE 类型（模拟 Oracle Nested Table）**
如果需要更复杂的结构化集合，可以创建复合类型。

```sql
-- 定义一个复合类型，模拟 Oracle 中的对象类型
CREATE TYPE emp_info AS (
    emp_id INT,
    emp_name VARCHAR(100),
    salary NUMERIC(10,2)
);

-- 创建基于该类型的表类型，用于模拟嵌套表
CREATE TABLE emp_table_type (LIKE emp_info);
```

**预期结果**：
类型定义成功，无报错信息。

### 步骤 3：创建接受集合参数的存储过程

接下来，创建一个存储过程，演示如何接收和遍历集合参数。我们将对比 Oracle 风格与 KingbaseES 风格的差异。

```sql
CREATE OR REPLACE PROCEDURE collection_test.process_emp_collection(
    p_emp_array emp_table_type[] -- 接收数组类型的集合参数
)
LANGUAGE plpgsql
AS $$
DECLARE
    rec emp_table_type;
BEGIN
    -- 遍历数组参数
    FOREACH rec SLICE 1 IN ARRAY p_emp_array LOOP
        -- 执行插入或逻辑处理
        INSERT INTO collection_test.emp_log (emp_id, emp_name, salary)
        VALUES (rec.emp_id, rec.emp_name, rec.salary);

        -- 可选：打印日志确认处理
        RAISE NOTICE 'Processing employee: %, Salary: %', rec.emp_name, rec.salary;
    END LOOP;

    RAISE NOTICE 'Collection processing completed successfully.';
END;
$$;
```

**预期结果**：
存储过程 `process_emp_collection` 创建成功。注意，这里使用了 `FOREACH ... SLICE 1` 语法，这是 KingbaseES/PostgreSQL 生态中处理数组的标准方式，不同于 Oracle 的 `FOR i IN INDICES OF ...`。

### 步骤 4：调用集合参数存储过程

现在，我们模拟应用层调用，传入一个集合参数。

```sql
-- 准备测试数据
INSERT INTO collection_test.emp_table_type VALUES (1001, 'Alice', 8000);
INSERT INTO collection_test.emp_table_type VALUES (1002, 'Bob', 9000);

-- 将表数据转换为数组并调用存储过程
SELECT collection_test.process_emp_collection(
    ARRAY(SELECT * FROM collection_test.emp_table_type)
);
```

**预期结果**：
控制台输出 `Processing employee: Alice, Salary: 8000` 和 `Processing employee: Bob, Salary: 9000`，以及最终的成功提示。`emp_log` 表中应有两条新记录。

## 第三部分：验证方法

操作完成后，通过以下 SQL 语句验证数据是否被正确处理和存储。

1.  **检查日志表数据**
    ```sql
    SELECT * FROM collection_test.emp_log ORDER BY emp_id;
    ```
    **预期结果**：应看到 Alice 和 Bob 的记录，证明集合参数被正确解析并遍历。

2.  **检查存储过程状态**
    ```sql
    SELECT routine_name, data_type 
    FROM information_schema.routines 
    WHERE routine_schema = 'collection_test' AND routine_name = 'process_emp_collection';
    ```
    **预期结果**：确认过程存在，且参数类型显示为 `ARRAY` 或自定义类型。

3.  **异常处理验证**
    尝试传入 `NULL` 数组，观察过程是否健壮。
    ```sql
    SELECT collection_test.process_emp_collection(NULL::emp_table_type[]);
    ```
    **预期结果**：过程应正常返回，或在 `FOREACH` 循环中正确处理 NULL 情况（取决于具体实现逻辑，建议代码中加入 NULL 检查）。

## 第四部分：注意事项

在实施过程中，请务必注意以下关键点，以避免常见的“坑”。

> **⚠️ 警告：数组索引从 1 开始还是从 0 开始？**
> KingbaseES 的数组索引默认从 **1** 开始，这与 Oracle 一致，但与 Java/Python 等应用层语言不同。在编写应用代码适配时，注意索引偏移量。在 PL/SQL 中，`FOREACH` 语法会自动处理索引，无需手动管理，这是比 Oracle 更简单的地方。

> **⚠️ 警告：集合类型的传递限制**
> KingbaseES 中，`TABLE` 类型作为参数传递时，实际上是通过 `ARRAY` 机制实现的。如果集合数据量极大（如超过数万条），直接通过内存数组传递可能导致性能瓶颈或内存溢出。对于海量数据，建议采用临时表或管道表（Pipeline Table）函数进行分批处理，而非一次性传入巨型集合。

> **⚠️ 注意：类型匹配**
> 在创建数组参数时，确保传入的数据类型与定义的类型严格匹配。例如，`INT[]` 不能直接接收 `VARCHAR` 混合数据，除非进行了显式转换。Oracle 中某些弱类型检查在 KingbaseES 中可能会更严格，需在应用层做好类型校验。

> **⚠️ 注意：兼容模式设置**
> 金仓数据库不同的模式在这里设置。在 `kingbase.conf` 或连接字符串中，确保 `compatibility_mode` 或兼容选项配置正确。虽然 KingbaseES V9 对 Oracle 语法有良好支持，但集合类型的底层实现仍遵循 SQL 标准，不要期望完全原样保留 Oracle 的二进制集合结构。

## 结语

通过本教程，你已经成功在 KingbaseES V9 中实现了 Oracle 集合类型参数的适配与调用。这不仅解决了异构数据库迁移中的语法兼容问题，也为后续核心交易系统的信创改造奠定了坚实基础。

**下一步建议**：
1.  **性能调优**：对于生产环境的大批量数据集合操作，建议结合 KingbaseES 的并行查询特性进行调优。
2.  **全面测试**：在测试环境中，模拟极端数据量（空集合、超大数组、嵌套集合）进行全面回归测试。
3.  **文档沉淀**：将本适配方案整理为团队内部的《异构数据库迁移规范》，推广至其他模块。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准
