# 金仓数据库：KingbaseES 与 MySQL 兼容性对比

金仓数据库在实际业务中如何落地？本文结合具体场景，整理了关键逻辑、实施步骤与参考建议。

![文章示意图](http://192.168.0.139:8001/images/f2f7d9afa5ab.png)


KingbaseES 数据库（MySQL 模式）与原生 MySQL 数据库的兼容性对比，旨在明确 KingbaseES 在 MySQL 模式下对 MySQL 的兼容程度。KingbaseES 对 MySQL 的兼容性在功能层面实现了较高程度的兼容，旨在降低迁移过程中的应用改造成本与难度，助力平滑迁移。

在基础能力方面，KingbaseES 兼容 SQL 语法及 PL/SQL 过程化语言的语法基础，完成了对数据类型、常用表达式和条件、系统视图、内置函数、DML、DQL 语句，以及控制语句、存储过程、函数、触发器、游标，静态 SQL、动态 SQL 等各方面的兼容。在高级能力方面，KingbaseES 支持 BIT、ENUM 类型，SET 类型等特殊类型，支持 INTERVAL 表达式，MySQL 的用户变量，REPLACE，INSERT ON DUPLICATE KEY 子句，INSERT IGNORE INTO 子句，DELETE 和 UPDATE 语句支持 LIMIT 子句，建表兼容 CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP 子句，COMMENT 子句，多表更新等能力。

## 数据类型与特殊类型支持对比

数据类型是描述数据库系统底层信息资源模式的常用手段。通常，两个数据库系统数据类型的兼容好坏直接影响迁移的难易程度。KingbaseES 对 MySQL 的基本数据类型如数值类型（整型、浮点型、定点数类型）、文本字符串类型（CHAR、VARCHAR、TINYTEXT、MEDIUMTEXT、LONGTEXT）、位类型、日期时间类型（YEAR、TIME、DATE、DATETIME、TIMESTAMP）、枚举类型 ENUM、集合类型 SET、二进制类型（BINARY、VARBINARY、BLOB）、空间类型（GEOMETRY、POINT、LINESTRING、POLYGON）、JSON 类型（JSON 对象、JSON 数组）可以原生支持，或者通过转换进行支持。

KingbaseES 支持 MySQL 所有操作符，以及数据类型转换。

KingbaseES 明确支持 BIT、ENUM、SET 类型及 INTERVAL 表达式。

| 数据类型类别 | 支持情况 | 说明 |
| :--- | :--- | :--- |
| 数值类型 | 原生支持 | 整型、浮点型、定点数类型 |
| 文本字符串 | 原生支持 | CHAR, VARCHAR, TINYTEXT, MEDIUMTEXT, LONGTEXT |
| 位类型 | 原生支持 | 位类型 |
| 日期时间 | 原生支持 | YEAR, TIME, DATE, DATETIME, TIMESTAMP |
| 枚举类型 | 原生支持 | ENUM |
| 集合类型 | 原生支持 | SET |
| 二进制类型 | 原生支持 | BINARY, VARBINARY, BLOB |
| 空间类型 | 原生支持 | GEOMETRY, POINT, LINESTRING, POLYGON |
| JSON 类型 | 原生支持 | JSON 对象, JSON 数组 |
| BIT 类型 | 原生支持 | MySQL 特有类型 |
| INTERVAL 表达式 | 原生支持 | MySQL 特有表达式 |

具体请参阅 [KingbaseES 与 MySQL 数据类型兼容性说明](/docs/application/application-develop-guide/kes-vs-mysql/kes-vs-mysql-1#数据类型（MySQL模式）)。

## SQL 语法与语句兼容性详解

KingbaseES 支持大部分 MySQL 常用 SQL 语句，这使得将应用从 MySQL 数据库迁移到 KingbaseES 数据库只需做很少的代码修改。

KingbaseES 主要兼容如下 MySQL 的 SQL 语句：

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

此外，KingbaseES 还支持 MySQL 特有语法，包括 INSERT ON DUPLICATE KEY、DELETE/UPDATE LIMIT、CURRENT_TIMESTAMP ON UPDATE、COMMENT 子句。

具体请参阅 [KingbaseES 与 MySQL 的 SQL 语法兼容性说明](/docs/application/application-develop-guide/kes-vs-mysql/kes-vs-mysql-4#SQL（MySQL模式）)。

## 内置函数与系统视图兼容矩阵

KingbaseES 兼容大部分 MySQL 数据库中支持的内置函数。

- 兼容 MySQL 常用的日期时间函数
- 兼容数值函数，如：ACOS、CEIL、CEILING 等
- 兼容 BIT_LENGTH、CHAR_LENGTH、CONCAT、FIND_IN_SET、OCTET_LENGTH 等字符函数
- 兼容 AVG、BIT_AND、BIT_OR、GROUP_CONCAT、STDDEV_POP 等聚集函数
- 兼容 CUME_DIST、DENSE_RANK、FIRST_VALUE、LAST_VALUE 等窗口函数
- 兼容 JSON 函数
- 兼容和 base64 的转换函数：to_base64、from_base64 等

KingbaseES 数据库兼容大部分 MySQL 数据库中支持的系统视图。

具体请参阅 [KingbaseES 与 MySQL 常用函数兼容性说明](/docs/application/application-develop-guide/kes-vs-mysql/kes-vs-mysql-2#常用函数（MySQL模式）) 和 [系统视图](/docs/application/application-develop-guide/kes-vs-mysql/kes-vs-mysql-3#系统视图（MySQL模式）)。

## 客户端工具与交互体验对标

在实际应用中，通常客户导出的 DDL 语句和脚本是通过 SQL 交互工具执行的。对标 MySQL，KingbaseES 也提供了如下 SQL 交互工具：

- ksql：命令行的 SQL 交互工具，类似 MySQL 的命令行 mysql。
- KES Studio：图形化的 SQL 交互工具，类似 MySQL 的图形化工具 MySQL Workbench。

通过上述工具，用户可连接数据库服务器，运行数据库实用程序，发送 SQL 语句，运行 SQL 脚本，或运行 KingbaseES 数据库管理命令实施数据库管理等。

## 迁移实施关键注意点

KingbaseES 对 MySQL 的兼容性在功能层面实现了较高程度的兼容，旨在降低迁移过程中的应用改造成本与难度，助力平滑迁移。

迁移时的核心优势在于代码修改少、应用透明。实施人员需参考以下详细文档链接，以定位具体差异：

- [KingbaseES 与 MySQL 数据类型兼容性说明](/docs/application/application-develop-guide/kes-vs-mysql/kes-vs-mysql-1#数据类型（MySQL模式）)
- [KingbaseES 与 MySQL 常用函数兼容性说明](/docs/application/application-develop-guide/kes-vs-mysql/kes-vs-mysql-2#常用函数（MySQL模式）)
- [系统视图](/docs/application/application-develop-guide/kes-vs-mysql/kes-vs-mysql-3#系统视图（MySQL模式）)
- [KingbaseES 与 MySQL 的 SQL 语法兼容性说明](/docs/application/application-develop-guide/kes-vs-mysql/kes-vs-mysql-4#SQL（MySQL模式）)
