# 金仓数据库：核心结论：KES 是否可作为 MySQL 替代方案

结合金仓数据库的落地实践，本文对核心概念、操作步骤与验证方法进行了系统整理。

![文章示意图](http://192.168.0.139:8001/images/5291d0bd1829.png)


KES 在 MySQL 兼容模式下，具备替代 MySQL 的技术可行性。其核心优势在于通过兼容模式实现低成本的迁移，使得将应用从 MySQL 迁移到 KES 只需做很少的代码修改。

## 兼容性评估：数据类型与函数覆盖度

KES 对 MySQL 的基本数据类型提供了原生支持或通过转换进行支持，覆盖了数值、文本、日期、JSON、空间及 ENUM/SET/BIT 等特殊类型。

**数据类型兼容性**

KES 支持 MySQL 的数值类型（整型、浮点型、定点数类型）、文本字符串类型（CHAR、VARCHAR、TINYTEXT、MEDIUMTEXT、LONGTEXT）、位类型、日期时间类型（YEAR、TIME、DATE、DATETIME、TIMESTAMP）、枚举类型 ENUM、集合类型 SET、二进制类型（BINARY、VARBINARY、BLOB）、空间类型（GEOMETRY、POINT、LINESTRING、POLYGON）以及 JSON 类型（JSON 对象、JSON 数组）。

对于 ENUM 和 BIT 等 MySQL 特殊类型，KES 在 MySQL 模式下提供高级能力支持，确保迁移过程中的全面兼容。

**函数兼容性**

KES 兼容 MySQL 常用的各类函数，具体包括：

- 日期时间函数
- 数值函数（如 CEIL、CEILING 等）
- 字符函数（如 BIT_LENGTH、CHAR_LENGTH、CONCAT、FIND_IN_SET、OCTET_LENGTH 等）
- 聚集函数（如 AVG、BIT_AND、BIT_OR、GROUP_CONCAT、STDDEV_POP 等）
- 窗口函数（如 CUME_DIST、DENSE_RANK、FIRST_VALUE、LAST_VALUE 等）
- JSON 函数
- Base64 转换函数（如 to_base64、from_base64 等）

## 语法评估：SQL 语句与操作符支持

KES 支持大部分 MySQL 常用 SQL 语句，涵盖集合操作、LIMIT/INTO/JOIN/WITH AS 等常用子句，以及子查询、UPDATE/VALUES 等 DML 语句。

**SQL 语句支持**

KES 主要兼容如下 MySQL 的 SQL 语句：

- EXCEPT、INTERSECT、UNION 语句
- SELECT ... LIMIT
- SELECT ... INTO
- SELECT ... JOIN
- SELECT ... UNION/INTERSECT/EXCEPT
- 包含等号操作符的子查询
- 包含比较操作符的子查询
- 包含 ANY、IN、SOME 的子查询
- 包含 ALL 的子查询
- 行子查询
- 包含 EXISTS、NOT EXISTS 的子查询
- 包含对外层查询表引用的子查询
- 包含 FROM 子句的子查询
- UPDATE 语句
- VALUES 语句
- WITH AS 语句

**操作符与类型转换**

KES 支持 MySQL 所有操作符，以及数据类型转换。这进一步降低了迁移过程中的代码修改量。

## 工具链评估：开发与运维工具对标

KES 提供了对标 MySQL 的客户端 SQL 交互工具，包括命令行工具 ksql 和图形化工具 KES Studio。

**ksql 命令行工具**

ksql 是命令行的 SQL 交互工具，功能类似 MySQL 的命令行 mysql。通过 ksql，用户可以连接数据库服务器，运行数据库实用程序，发送 SQL 语句，运行 SQL 脚本，或运行 KES 数据库管理命令实施数据库管理等。

**KES Studio 图形化工具**

KES Studio 是图形化的 SQL 交互工具，功能类似 MySQL 的图形化工具 MySQL Workbench。它为用户提供可视化的数据库管理和 SQL 执行环境。

## 实施前提与限制：模式配置与版本要求

实现上述 MySQL 兼容性，必须启用 KES 的 'CM-MYSQL' 兼容模式。

**兼容模式要求**

KES 的 MySQL 兼容特性仅在启用 'CM-MYSQL' 兼容模式时生效。在该模式下，数据库支持 MySQL 兼容形态、视图以及上述列出的数据类型、函数和 SQL 语法。

**支持版本范围**

支持 MySQL 兼容模式的主要版本包括：

- V8R6C7B12
- V8R6C8B14
- V8R6C8B20
- V8R6C9B14
- V9R1C10
- V9R1C1B25
- V9R1C1B30
- V9R1C2B14
- V9R2C10
- V9R2C12
- V9R2C16
- V9R3C11
- V9R3C15
- V9R3C18
- V9R4C12

在这些版本中启用 'CM-MYSQL' 兼容模式，即可利用 KES 提供的 MySQL 兼容能力，实现从 MySQL 的低成本迁移。
