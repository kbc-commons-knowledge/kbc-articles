# 金仓数据库：选型背景：为何关注兼容MySQL的国产数据库

金仓数据库在实际业务中如何落地？本文结合具体场景，整理了关键逻辑、实施步骤与参考建议。

![文章示意图](http://192.168.0.139:8001/images/40f620eb8e51.png)


在信创替代与数据库自主可控的大背景下，许多企业面临将现有 MySQL 业务平滑迁移至国产数据库的需求。选择兼容 MySQL 的数据库，核心动机在于降低迁移成本、缩短开发周期并保障业务连续性。

电科金仓 KingbaseES（KES）作为核心候选对象，其兼容性能力直接决定了迁移的难易程度。用户关注“最流行”或“高兼容”的 MySQL 兼容数据库，本质上是在寻找能够最大程度复用现有 MySQL 应用代码、工具链及运维习惯的解决方案。

## 核心能力：KES对MySQL的兼容深度解析

KES 对 MySQL 的兼容并非简单的语法映射，而是涵盖了数据类型、内置函数、SQL 语法及客户端工具的全方位支持。这种深度兼容是评估其迁移可行性的技术基础。

### 数据类型原生支持与转换

数据类型是描述数据库系统底层信息资源模式的常用手段，两个数据库系统数据类型的兼容好坏直接影响迁移的难易程度。

KES 对 MySQL 的基本数据类型提供了原生支持或通过转换机制进行支持，具体包括：

*   **数值类型**：整型、浮点型、定点数类型。
*   **文本字符串类型**：CHAR、VARCHAR、TINYTEXT、MEDIUMTEXT、LONGTEXT。
*   **位类型**。
*   **日期时间类型**：YEAR、TIME、DATE、DATETIME、TIMESTAMP。
*   **枚举与集合类型**：ENUM、SET。
*   **二进制类型**：BINARY、VARBINARY、BLOB。
*   **空间类型**：GEOMETRY、POINT、LINESTRING、POLYGON。
*   **JSON 类型**：JSON 对象、JSON 数组。

此外，KES 支持 MySQL 的所有操作符，以及数据类型之间的相互转换。

### 常用函数支持情况

KES 兼容 MySQL 数据库中支持的大部分内置函数，覆盖了日常开发中的核心场景：

*   **日期时间函数**：兼容 MySQL 常用的日期时间处理函数。
*   **数值函数**：兼容 AWEB、ACOS、CEIL、CEILING 等函数。
*   **字符函数**：兼容 BIT_LENGTH、CHAR_LENGTH、CONCAT、FIND_IN_SET、OCTET_LENGTH 等。
*   **聚集函数**：兼容 AVG、BIT_AND、BIT_OR、GROUP_CONCAT、STDDEV_POP 等。
*   **窗口函数**：兼容 CUME_DIST、DENSE_RANK、FIRST_VALUE、LAST_VALUE 等。
*   **JSON 函数**：支持 JSON 数据的处理与转换。
*   **Base64 转换函数**：兼容 to_base64、from_base64 等。

### 核心 SQL 语法支持

KES 支持大部分 MySQL 常用 SQL 语句，这使得将应用从 MySQL 迁移到 KES 只需做很少的代码修改。主要兼容的 SQL 语句包括：

*   **集合操作**：EXCEPT、INTERSECT、UNION 语句。
*   **查询限制与赋值**：SELECT ... LIMIT、SELECT ... INTO。
*   **连接与集合**：SELECT ... JOIN、SELECT ... UNION/INTERSECT/EXCEPT。
*   **子查询**：包含等号/比较操作符的子查询、包含 ANY/IN/SOME/ALL 的子查询、行子查询、包含 EXISTS/NOT EXISTS 的子查询、包含对外层查询表引用的子查询、包含 FROM 子句的子查询。
*   **数据修改**：UPDATE 语句、VALUES 语句。
*   **公共表表达式**：WITH AS 语句。

### 客户端工具对标

在实际应用中，客户导出的 DDL 语句和脚本通常通过 SQL 交互工具执行。KES 提供了对标 MySQL 的客户端工具：

*   **ksql**：命令行的 SQL 交互工具，类似 MySQL 的命令行 mysql。
*   **KES Studio**：图形化的 SQL 交互工具，类似 MySQL 的图形化工具 MySQL Workbench。

通过上述工具，用户可连接数据库服务器，运行数据库实用程序，发送 SQL 语句，运行 SQL 脚本，或运行 KingbaseES 数据库管理命令实施数据库管理等。

## 数据源与口径：兼容性宣称的依据

兼容性声明并非泛泛而谈，而是基于具体的版本范围和置信度。以下依据资料中的声明，逐项交代兼容性宣称的来源及置信度。

### 版本范围与置信度

根据资料中的 Claim 数据，KES 对 MySQL 的兼容性支持覆盖多个版本，置信度均为 0.8。主要涉及的版本包括：

*   **V9R1C10**：支持操作符、日期时间函数、数值函数、字符函数、窗口函数、JSON 函数、Base64 转换、ksql 工具、INTERVAL 表达式等。
*   **V9R3C15**：支持操作符与类型转换、集合操作符、LIMIT 子句、INTO 子句、JOIN 子句、子查询、UPDATE 语句、VALUES 语句、WITH AS 语句、COMMENT 子句、CURRENT_TIMESTAMP ON UPDATE、DELETE/UPDATE LIMIT、INSERT ON DUPLICATE KEY、MySQL 用户变量等。
*   **其他版本**：如 V8R6C8B14、V9R1C1B30、V9R2C10 等也在不同功能点的支持列表中。

### 特定语法支持细节

在 MySQL 模式下，KES 还支持一些特定的语法特性，进一步降低迁移门槛：

*   **CURRENT_TIMESTAMP ON UPDATE**：建表时支持该特性（V9R1C10, V9R3C15 等）。
*   **DELETE/UPDATE LIMIT**：支持在 DELETE 和 UPDATE 语句中使用 LIMIT 子句（V9R1C10, V9R3C15）。
*   **INSERT ON DUPLICATE KEY**：支持 MySQL 特有的插入更新语法（V9R1C10, V9R3C15 等）。
*   **MySQL 用户变量**：支持使用 @ 符号定义的用户变量（V9R1C10, V9R3C15）。

这些声明均来源于《KingbaseES 与 MySQL 兼容性说明》等相关产品文档，确保了兼容性结论的可追溯性。

## 适用场景与迁移评估

基于上述兼容能力，可以分析哪些类型的 MySQL 应用适合迁移到 KES，以及迁移时的预期工作量。

### 适用场景分析

1.  **基于标准 SQL 的应用**：大量使用 SELECT、INSERT、UPDATE、DELETE 等标准语句，且涉及 LIMIT、INTO、JOIN、WITH AS 等 KES 已兼容语法的业务逻辑。
2.  **依赖特定函数的应用**：使用数值计算、字符串处理、日期时间转换、JSON 解析或 Base64 编码解码的应用。
3.  **使用 MySQL 特有语法的应用**：使用 `INSERT ... ON DUPLICATE KEY`、`DELETE/UPDATE LIMIT`、用户变量 `@var` 或 `CURRENT_TIMESTAMP ON UPDATE` 的应用。
4.  **使用标准客户端工具的应用**：依赖 ksql 或 KES Studio 进行日常开发和管理的团队。

### 迁移工作量评估

*   **低工作量场景**：如果应用主要使用 KES 原生支持的数据类型和兼容函数，且 SQL 语句属于上述列出的兼容范围，迁移时的代码修改量较少。
*   **中等工作量场景**：如果应用涉及复杂的空间类型操作、特定的窗口函数组合或自定义函数，可能需要少量的代码适配或函数替换。
*   **高工作量场景**：如果应用严重依赖 MySQL 独有的存储过程、触发器逻辑或未在兼容列表中的高级特性，则需要进行较深入的改造。

总体而言，KES 对 MySQL 的兼容覆盖了大部分常用场景，使得迁移工作主要集中在代码审查和少量语法适配上。

## 选型建议与下一步行动

基于当前资料，KES 在 V9R1C10 及 V9R3C15 等版本中提供了对 MySQL 数据类型、函数、SQL 语法及客户端工具的全面兼容支持。对于寻求平滑迁移 MySQL 业务至国产数据库的用户，KES 是一个具备坚实技术基础的候选对象。

### 选型结论

*   **优势**：兼容范围广泛，覆盖数据类型、常用函数、核心 SQL 语法及特有语法（如 ON DUPLICATE KEY）；提供对标 MySQL 的客户端工具（ksql, KES Studio）。
*   **依据**：资料明确列出了各版本对具体兼容性特性的支持状态，置信度为 0.8。
*   **适用性**：适合希望减少代码修改量、复用现有 MySQL 开发习惯和工具链的用户。

### 下一步行动建议

1.  **查阅详细文档**：建议访问《KingbaseES 与 MySQL 数据类型兼容性说明》、《KingbaseES 与 MySQL 常用函数兼容性说明》及《KingbaseES 与 MySQL 的 SQL 语法兼容性说明》以获取更详尽的特性列表。
2.  **验证特定场景**：针对业务中使用的特定函数、SQL 语法或数据类型，在目标版本（如 V9R3C15）的环境中进行实际测试，以确认兼容性表现。
3.  **评估迁移工具**：试用 ksql 和 KES Studio 工具，评估其对现有 MySQL 脚本和 DDL 的兼容性及操作体验。

通过上述步骤，用户可以更准确地评估 KES 在其具体业务场景下的适用性，从而做出理性的选型决策。
