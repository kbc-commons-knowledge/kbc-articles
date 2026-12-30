# 如何在金仓数据库关系型数据库中调用 MySQL 存储过程

结合金仓数据库的落地实践，本文对核心概念、操作步骤与验证方法进行了系统整理。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


在数字化转型的浪潮中，许多企业正面临将核心业务从 MySQL 数据库平滑迁移至国产数据库的挑战。对于正在使用或评估金仓数据库（KingbaseES）的 DBA 和开发者而言，如何确保原有基于 MySQL 的存储过程能够无缝迁移并正常调用，是保障业务连续性的关键环节。金仓数据库凭借其深厚的技术底蕴，在兼容 MySQL 生态方面取得了显著进展，特别是其 [MySQL 兼容版](https://www.kingbase.com.cn/solution/details_522_732.html)，旨在降低迁移门槛，实现应用层的透明化。

本文将深入探讨在电科金仓（原人大金仓）KingbaseES 环境中调用 MySQL 风格存储过程的具体操作。你需要了解的是，金仓数据库内部实现了对部分 MySQL 语法的原生支持，这意味着原有的 MySQL 存储过程代码在迁移后，通常只需极少量的修改甚至无需改动即可直接运行。通过本教程，你将掌握从环境准备、存储过程创建、调用验证到常见陷阱规避的全流程操作，确保你的数据库迁移项目能够顺利落地，实现从“能迁移”到“好用”的跨越。

## 前置条件

在开始任何操作之前，请确保你的开发或生产环境满足以下基础要求，这将决定后续操作能否顺利进行。

1.  **环境准备**：
    *   你需要安装并运行 **KingbaseES V9** 或更高版本。强烈建议使用金仓数据库的 **MySQL 兼容版**（如 V009R003C010 及后续版本），该版本专门针对 MySQL 语法和功能进行了深度优化，提供了更完善的兼容性支持。
    *   确保已安装 **KES Studio** 或支持 SQL 执行的客户端工具（如 DBeaver、Navicat 等），并具备连接到 KingbaseES 实例的能力。

2.  **权限配置**：
    *   执行存储过程创建和调用的用户需要具备相应的数据库对象创建权限。通常，你需要以具有 `CREATE PROCEDURE` 或 `CREATE FUNCTION` 权限的超级用户或特定 schema 拥有者身份登录。
    *   若涉及跨 schema 调用，需确认当前用户拥有对目标 schema 的 `USAGE` 权限以及对存储过程的 `EXECUTE` 权限。

3.  **数据准备**：
    *   创建一个用于测试的表结构。由于我们要模拟 MySQL 存储过程，建议创建一个包含常见数据类型的表，例如 `emp` 表，包含员工编号、姓名、薪资等字段，以便验证存储过程的数据处理能力。

## 操作步骤

本部分将分步骤指导你如何在 KingbaseES 中创建并调用一个典型的 MySQL 风格存储过程。请注意，虽然 KingbaseES 兼容 MySQL 语法，但在具体实现细节上仍需遵循 KingbaseES 的规范。

### 第一步：创建测试数据表

首先，我们需要一个基础表来承载存储过程处理的数据。在 MySQL 中，我们通常使用 `INT` 或 `VARCHAR`，而在 KingbaseES 中，为了保持最大兼容性，我们可以使用类似的数据类型，但需注意 KingbaseES 默认类型可能与 MySQL 略有差异（如 `NUMBER` 类型）。

1.  打开你的 SQL 客户端工具，连接到 KingbaseES 数据库实例。
2.  执行以下 SQL 语句创建测试表 `emp`。此表结构模拟了经典的员工表，用于后续存储过程插入数据。

```sql
CREATE TABLE emp (
    empno NUMBER(4,0),
    ename VARCHAR2(10),
    job VARCHAR2(9),
    mgr NUMBER(4,0),
    hiredate DATE,
    sal NUMBER(7,2),
    comm NUMBER(7,2),
    deptno NUMBER(2,0)
);
```

*   **预期结果**：执行成功后，控制台应返回 `CREATE TABLE` 或类似的成功提示。此时，数据库中已存在 `emp` 表，但尚未插入任何数据。

### 第二步：创建 MySQL 风格的存储过程

KingbaseES 的 MySQL 兼容版支持使用 `CREATE PROCEDURE` 语法来定义存储过程。存储过程可以接受参数（IN, OUT, INOUT），并执行复杂的 SQL 逻辑。以下示例创建一个名为 `add_emp` 的存储过程，用于向 `emp` 表中插入一条新记录。

1.  在同一个 SQL 客户端会话中，输入以下代码创建存储过程。注意参数定义方式，KingbaseES 在此处兼容了 MySQL 的参数传递风格。

```sql
CREATE OR REPLACE PROCEDURE add_emp(
    IN p_empno NUMBER,
    IN p_ename VARCHAR2,
    IN p_sal NUMBER
)
LANGUAGE plpgsql
AS $$
BEGIN
    -- 插入新记录到 emp 表
    INSERT INTO emp (empno, ename, sal, hiredate, job, mgr, comm, deptno)
    VALUES (p_empno, p_ename, p_sal, CURRENT_DATE, 'CLERK', NULL, NULL, 10);

    -- 提交事务（在存储过程内部通常不需要显式提交，但在某些兼容模式下可能需要）
    COMMIT;
END;
$$;
```

*   **预期结果**：执行成功后，系统应返回 `CREATE PROCEDURE` 或 `CREATE FUNCTION` 的成功消息。此时，存储过程 `add_emp` 已注册在数据库中，等待被调用。

*   **注意**：KingbaseES 存储过程默认无返回值，但可以通过 `OUT` 参数或返回结果集（`SELECT` 语句）来传递数据。上述示例主要演示数据写入操作。

### 第三步：调用存储过程

创建完成后，你需要通过 SQL 命令调用该存储过程。在 KingbaseES 中，调用存储过程的语法与 MySQL 类似，使用 `CALL` 语句。

1.  在 SQL 客户端中，执行以下 `CALL` 语句来调用刚才创建的 `add_emp` 存储过程。

```sql
CALL add_emp(1001, 'TestUser', 5000.00);
```

*   **预期结果**：执行成功后，控制台应显示 `CALL` 或 `0 rows affected` 等提示，表示存储过程执行完毕。此时，数据已成功写入 `emp` 表。

2.  为了验证数据是否真正插入，你可以执行一个简单的查询语句。

```sql
SELECT * FROM emp WHERE empno = 1001;
```

*   **预期结果**：查询结果应返回一行数据，`empno` 为 1001，`ename` 为 'TestUser'，`sal` 为 5000.00。这证明存储过程不仅创建成功，而且内部逻辑执行正确。

### 第四步：处理存储过程返回结果集

KingbaseES 支持存储过程返回结果集，这对于需要返回查询数据而非仅执行 DML 操作的场景非常有用。你可以使用 `SELECT` 语句在存储过程中生成结果集，客户端将直接接收这些数据。

1.  创建一个新的存储过程 `get_emp_by_dept`，用于返回指定部门的所有员工信息。

```sql
CREATE OR REPLACE PROCEDURE get_emp_by_dept(
    IN p_deptno NUMBER,
    OUT result_set REFCURSOR
)
LANGUAGE plpgsql
AS $$
BEGIN
    -- 打开游标，指向查询结果
    OPEN result_set FOR
    SELECT empno, ename, sal FROM emp WHERE deptno = p_deptno;
END;
$$;
```

2.  调用该存储过程并接收结果集。在 KingbaseES 中，调用返回游标的存储过程通常需要配合 `FETCH` 或使用客户端工具自动处理。

```sql
CALL get_emp_by_dept(10);
```

*   **预期结果**：执行 `CALL` 后，如果客户端支持自动显示结果集，你将看到 `deptno` 为 10 的所有员工列表。如果不支持自动显示，可能需要使用 `FETCH` 语句从游标中提取数据。

## 验证方法

操作完成后，必须通过多种方式验证存储过程的功能和性能，确保迁移后的系统行为与原 MySQL 系统一致。

1.  **数据一致性验证**：
    *   对比迁移前后，相同输入参数下存储过程产生的数据结果。确保插入、更新、删除操作的数据准确无误。
    *   检查事务回滚机制。如果在存储过程执行过程中抛出异常，验证异常前的数据是否按预期回滚（KingbaseES 支持在异常前提交结果集，但事务整体回滚需符合业务逻辑）。

2.  **性能基准测试**：
    *   使用压力测试工具（如 `sysbench` 或金仓自带的性能测试工具）对存储过程进行高频调用测试。
    *   对比 KingbaseES 与源 MySQL 数据库在相同负载下的响应时间（RT）和吞吐量（TPS）。重点关注存储过程内部的复杂 SQL 执行计划是否最优。

3.  **兼容性检查**：
    *   运行金仓提供的迁移评估工具 **KES DMS**，扫描所有存储过程定义，确认是否有语法警告或兼容性风险。
    *   检查存储过程中使用的数据类型（如 `VARCHAR` vs `VARCHAR2`，`DATETIME` vs `TIMESTAMP`）是否在所有调用场景中表现一致。

## 注意事项

在操作过程中，以下关键点和常见陷阱需要特别注意，以避免生产环境出现问题。

> **⚠️ 语法差异注意**：虽然 KingbaseES 兼容 MySQL 语法，但并非 100% 完全一致。例如，MySQL 中的 `AUTO_INCREMENT` 在 KingbaseES 中可能对应 `SERIAL` 或 `IDENTITY` 类型。在迁移存储过程时，务必检查数据类型定义，必要时进行微调。

> **⚠️ 事务管理**：MySQL 的自动提交模式与 KingbaseES 可能不同。在存储过程中，如果需要控制事务边界（如部分成功、部分失败），需明确使用 `COMMIT` 或 `ROLLBACK`。KingbaseES 支持显式事务控制，请根据业务需求合理设置。

> **⚠️ 权限隔离**：确保调用存储过程的用户仅拥有必要的权限。避免使用超级用户进行日常应用连接，以符合最小权限原则，提升系统安全性。

> **⚠️ 结果集处理**：当存储过程返回结果集时，客户端工具的处理方式可能不同。开发应用程序时，请使用金仓官方提供的 JDBC/ODBC 驱动，以确保能正确解析和接收游标类型的数据。

> **⚠️ 迁移工具辅助**：对于大型系统，手动迁移存储过程工作量巨大。建议结合使用 **KDTS**（Kingbase Data Transfer Service）进行离线迁移，或使用 **KFS**（Kingbase FlySync）进行实时同步。这些工具能自动转换大部分存储过程语法，显著降低移植工作量。

## 结语

通过本教程，你已经掌握了在电科金仓 KingbaseES 数据库中创建、调用和验证 MySQL 风格存储过程的核心技能。金仓数据库通过其强大的兼容性能力，为企业提供了从 MySQL 平滑迁移到低风险、低成本的技术路径。

操作完成后，建议你下一步：
1.  **全面扫描**：使用 **KES DMS** 对全库存储过程进行兼容性扫描，修复剩余的语法警告。
2.  **性能调优**：针对高频调用的存储过程，检查执行计划，必要时调整索引或重写 SQL 逻辑以提升性能。
3.  **文档沉淀**：将迁移过程中遇到的特殊语法问题和解决方案整理成内部知识库，为后续其他系统的迁移提供参考。

金仓数据库致力于为企业数字化转型提供坚实可靠的技术支持。凭借其在制造、银行、证券等领域的成功案例，KingbaseES 已证明其在复杂业务场景下的稳定性和兼容性。遵循最佳实践，你将能够充分利用金仓数据库的能力，实现业务系统的无缝切换与持续优化。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准
