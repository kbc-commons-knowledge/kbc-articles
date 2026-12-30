# 金仓数据库：兼容性可行性结论：KES 是否可作为 MySQL 替代方案

金仓数据库在实际业务中如何落地？本文结合具体场景，整理了关键逻辑、实施步骤与参考建议。

![文章示意图](http://192.168.0.139:8001/images/6428bb7d4b95.png)


基于检索资料，KES 在开启 `CM-MYSQL` 模式后，能够作为 MySQL 的替代方案，实现低成本、低难度、低风险的平滑过渡。

核心依据在于 KES 对 MySQL 的核心数据模型与常用语法提供了原生支持或转换支持。具体包括对数值、文本、日期、JSON、BIT 和 ENUM 等数据类型的兼容，以及对日期时间、数值、字符、聚集、窗口、JSON、Base64 等常用函数的支持。同时，KES 兼容了大部分 MySQL 常用 SQL 语句，包括 `LIMIT`、`INTO`、`JOIN`、`WITH AS`、`INSERT ON DUPLICATE KEY` 等，并提供了 `ksql` 和 `KStudio` 等对标 MySQL 的交互工具。

然而，这种兼容性并非 100% 全覆盖。实现上述能力的前提条件是必须开启 `CM-MYSQL` 模式（部分功能在 `CM-FULL` 模式下也支持）。对于未明确列出的边缘场景或特定高级特性，仍需逐一验证。

## 核心能力覆盖：数据类型与函数支持现状

KES 对 MySQL 数据类型的兼容性结论显示，其对 MySQL 的基本数据类型可以原生支持，或者通过转换进行支持。这直接影响了迁移的难易程度。

**数据类型支持情况**

KES 支持 MySQL 的以下基本数据类型：
- **数值类型**：整型、浮点型、定点数类型。
- **文本字符串类型**：CHAR、VARCHAR、TINYTEXT、MEDIUMTEXT、LONGTEXT。
- **位类型**：支持。
- **日期时间类型**：YEAR、TIME、DATE、DATETIME、TIMESTAMP。
- **枚举与集合类型**：ENUM、SET。资料明确指出，在 MySQL 模式下，KES 兼容 BIT 和 ENUM 数据类型。这些属于 MySQL 的特殊类型，KES 在高级能力方面支持这些类型的使用，以实现对 MySQL 数据库的全面兼容。
- **二进制类型**：BINARY、VARBINARY、BLOB。
- **空间类型**：GEOMETRY、POINT、LINESTRING、POLYGON。
- **JSON 类型**：JSON 对象、JSON 数组。

此外，KES 支持 MySQL 所有操作符，以及数据类型转换。

**常用函数兼容状态**

KES 兼容 MySQL 数据库中支持的内置函数，具体包括：
- **日期时间函数**：兼容 MySQL 常用的日期时间函数。
- **数值函数**：兼容 AWEB、ACOS、CEIL、CEILING 等。
- **字符函数**：兼容 BIT_LENGTH、CHAR_LENGTH、CONCAT、FIND_IN_SET、OCTET_LENGTH 等。
- **聚集函数**：兼容 AVG、BIT_AND、BIT_OR、GROUP_CONCAT、STDDEV_POP 等。
- **窗口函数**：兼容 CUME_DIST、DENSE_RANK、FIRST_VALUE、LAST_VALUE 等。
- **JSON 函数**：兼容 JSON 函数。
- **Base64 转换函数**：兼容 to_base64、from_base64 等。

代码迁移成本主要取决于应用中对上述数据类型和函数的依赖程度。由于核心类型和常用函数均得到支持，常规业务逻辑的代码修改量较少。

## SQL 语法与交互工具适配度

KES 对 MySQL 特有 SQL 语法的支持程度较高，并提供了类 MySQL 的客户端工具，进一步降低了交互层面的适配成本。

**MySQL 特有 SQL 语法支持情况**

KES 支持大部分 MySQL 常用 SQL 语句，主要兼容如下内容：
- **集合操作符**：EXCEPT、INTERSECT、UNION 语句。
- **LIMIT 子句**：支持 `SELECT ... LIMIT`。
- **INTO 子句**：支持 `SELECT ... INTO`。
- **JOIN 子句**：支持 `SELECT ... JOIN`。
- **子查询**：支持包含等号操作符、比较操作符、ANY、IN、SOME、ALL 的子查询；支持行子查询；支持包含 EXISTS、NOT EXISTS 的子查询；支持包含对外层查询表引用的子查询；支持包含 FROM 子句的子查询。
- **更新与插入语句**：支持 UPDATE 语句、VALUES 语句。
- **WITH AS 语句**：支持。
- **COMMENT 子句**：支持。
- **建表 CURRENT_TIMESTAMP ON UPDATE 兼容**：支持。
- **DELETE/UPDATE LIMIT 子句**：支持。
- **INSERT ON DUPLICATE KEY 子句**：支持。
- **MySQL 用户变量**：支持。

这些语法的支持使得将应用从 MySQL 数据库迁移到 KES 数据库只需做很少的代码修改。

**类 MySQL 客户端工具**

在实际应用中，客户导出的 DDL 语句和脚本通常通过 SQL 交互工具执行。对标 MySQL，KES 提供了如下 SQL 交互工具：
- **ksql**：命令行的 SQL 交互工具，类似 MySQL 的命令行 mysql。
- **KES Studio**：图形化的 SQL 交互工具，类似 MySQL 的图形化工具 MySQL Workbench。

通过上述工具，用户可连接数据库服务器，运行数据库实用程序，发送 SQL 语句，运行 SQL 脚本，或运行 KES 数据库管理命令实施数据库管理等。这为熟悉 MySQL 工具链的用户提供了平滑的过渡路径。

## 实施前提与潜在风险边界

实现上述兼容性并非无条件，存在必要的前提条件，且兼容性存在边界，需关注未明确列出的边缘场景。

**实现兼容性的必要前提条件**

KES 对 MySQL 的兼容性依赖于特定的运行模式。资料中多次提及，实现 MySQL 兼容性的必要前提是 `mode_ids` 包含 `CM-MYSQL` 或 `CM-FULL`。

- **CM-MYSQL 模式**：这是实现 MySQL 兼容性的核心模式。在此模式下，KES 支持 MySQL 的数据类型（如 BIT、ENUM）、字符函数、SQL 语句（如 WITH AS、COMMENT、CURRENT_TIMESTAMP ON UPDATE）、INSERT ON DUPLICATE KEY 等。
- **CM-FULL 模式**：部分功能（如操作符兼容性、数值函数、JSON 函数、集合操作符、LIMIT 子句、子查询、UPDATE 语句、VALUES 语句、INSERT ON DUPLICATE KEY 等）在 `CM-FULL` 模式下也支持。

因此，在部署 KES 以替代 MySQL 时，必须确保数据库实例运行在 `CM-MYSQL` 模式（或根据具体功能需求选择 `CM-FULL` 模式）。如果未开启相应模式，上述兼容性特性将不可用。

**兼容性并非 100% 全覆盖**

虽然 KES 兼容了大部分 MySQL 常用功能和语法，但兼容性并非 100% 全覆盖。资料指出，KES 兼容“大部分”MySQL 数据库中支持的内置函数和 SQL 语句。这意味着存在一些边缘场景或特定高级特性可能未被覆盖。

需关注未明确列出的边缘场景，例如：
- 某些极其特殊的 MySQL 存储过程或触发器逻辑。
- 某些非标准的 MySQL 扩展语法。
- 某些特定版本 MySQL 独有的特性。

在迁移前，建议对应用代码进行全面的兼容性扫描，特别是针对未在上述列表中明确提及的功能，逐一进行验证，以评估实际的改造成本和风险。
