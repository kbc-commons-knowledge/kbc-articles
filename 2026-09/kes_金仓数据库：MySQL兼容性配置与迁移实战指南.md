# 金仓数据库：MySQL兼容性配置与迁移实战指南

结合金仓数据库的落地实践，本文对核心概念、操作步骤与验证方法进行了系统整理。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


在数字化转型的浪潮中，许多企业仍保留着基于 MySQL 构建的核心业务系统。随着对数据库自主可控、高可用性及性能稳定性要求的提升，将业务平滑迁移至电科金仓的 KingbaseES 成为常见选择。[KingbaseES 提供了深度的 MySQL 兼容能力](https://docs.kingbase.com.cn/cn/KES-V9R1C10/application/application-develop-guide/kes-vs-mysql/)，能够大幅降低异构数据库迁移的语法适配成本。本文将指导你如何配置金仓数据库的兼容模式，并阐述从 MySQL 向 KingbaseES 迁移的关键实操步骤。

完成本指南的操作后，你将成功在一个独立的 KingbaseES 实例上激活 MySQL 兼容工作模式，并能够使用标准的 MySQL 客户端工具连接该数据库。你将获得一个能够识别 MySQL 特有语法（如 `AUTO_INCREMENT`、`ENUM` 类型等）的目标环境，为后续的数据迁移和应用改造奠定坚实基础。

## 第一部分：前置条件与环境准备

在开始配置之前，请确保你的操作环境满足以下要求。这些准备工作是确保迁移过程顺利进行的基石。

1.  **操作系统环境**
    *   建议安装 Linux 操作系统（如 CentOS 7.9、Rocky Linux 8 或麒麟 V10 等主流发行版）。
    *   确保系统内核版本兼容 KingbaseES 的安装要求。

2.  **软件安装包**
    *   下载 KingbaseES 的安装包（通常包含服务端和客户端工具）。
    *   确认已安装 MySQL 客户端工具（如 `mysql` 命令行工具），用于后续的连通性测试和迁移验证。

3.  **权限要求**
    *   你需要拥有操作系统的 `root` 权限或具有 `sudo` 权限的普通用户，以便进行数据库集群的初始化和启动服务。
    *   数据库安装目录需有完整的读写权限。

4.  **网络与端口**
    *   确保目标服务器端口（默认 54321 或自定义端口）未被占用，且防火墙允许外部客户端连接。

## 第二部分：操作步骤

本部分将详细演示如何初始化一个支持 MySQL 兼容模式的 KingbaseES 集群，并创建测试数据库。

### 步骤 1：初始化 MySQL 兼容模式的数据库集群

KingbaseES 支持多种工作模式，包括 `pg`、`oracle` 和 `mysql`。要启用 MySQL 兼容，需在初始化集群后配置兼容模式。

**操作命令：**

```bash
# 假设安装路径为 /opt/kingbase/ES/V9/Server/bin
# 使用 sys_ctl 工具初始化数据目录 ../data，指定超级用户 SYSTEM

./sys_ctl init -D ../data -U SYSTEM --enable-collation
```

**预期结果：**
系统输出初始化成功的日志，数据目录 `../data` 中生成配置文件（如 `kingbase.conf`）和系统表空间。此时，集群已具备基础能力。

### 步骤 2：配置 MySQL 兼容模式

初始化完成后，需要在配置文件中指定兼容模式，并启动数据库服务。

**操作命令：**

```bash
# 编辑 kingbase.conf 配置文件
# 设置 compatibility_mode 为 mysql

vi ../data/kingbase.conf
# 添加或修改以下行：
compatibility_mode = 'mysql'
```

**操作命令：**

```bash
# 启动数据库服务，指定数据目录 ../data

./kingbase -D ../data &
```

**预期结果：**
终端显示数据库服务启动成功的提示信息，进程在后台运行。你可以通过检查进程列表确认服务状态：
```bash
ps -ef | grep kingbase
```

### 步骤 3：创建兼容 MySQL 语法的测试数据库

在 MySQL 兼容模式下，你可以使用标准的 SQL 或 MySQL 特有的语法来创建数据库。

**操作命令：**

```bash
# 使用 createdb 工具创建名为 userbase 的数据库
# 指定用户 SYSTEM，端口 54321（请根据实际配置修改）

createdb -U SYSTEM -p 54321 userbase
```

**预期结果：**
命令行返回成功创建的提示。此时，`userbase` 数据库已就绪，支持 MySQL 兼容模式下的对象定义。

### 步骤 4：验证 MySQL 兼容模式连接

使用 MySQL 客户端工具连接 KingbaseES，验证连接是否正确识别了 MySQL 模式。

**操作命令：**

```bash
# 使用 mysql 客户端连接
mysql -h 127.0.0.1 -P 54321 -u SYSTEM -p userbase
```

输入密码后，如果连接成功，你将看到欢迎信息。在 MySQL 兼容模式下，KingbaseES 会根据服务器端配置的兼容模式，使客户端表现为相应的数据库类型。

**预期结果：**
成功进入 MySQL 命令行界面（`mysql>` 提示符）。

## 第三部分：验证方法

配置完成后，需要通过具体的 SQL 语句验证 KingbaseES 对 MySQL 语法的兼容程度。金仓数据库在数据类型、SQL 语言、PL/SQL 语言等方面进行了大量的对齐处理。

### 1. 验证数据类型兼容性

MySQL 特有的一些数据类型在 KingbaseES 中应能被正确识别。

**测试语句：**

```sql
-- 创建包含 ENUM 和 SET 类型的表，这是 MySQL 常见而 PG 原生不支持的类型
CREATE TABLE test_types (
    id INT AUTO_INCREMENT PRIMARY KEY,
    status ENUM('active', 'inactive') NOT NULL,
    tags SET('tag1', 'tag2')
);

-- 插入数据
INSERT INTO test_types (status, tags) VALUES ('active', 'tag1,tag2');
```

**预期结果：**
语句执行成功，无语法报错。这表明 KingbaseES 成功解析并处理了 `ENUM` 和 `SET` 类型。

### 2. 验证 DDL 语句兼容性

验证表结构定义相关的语句，如 `AUTO_INCREMENT`、`COMMENT` 等。

**测试语句：**

```sql
-- 创建带注释和默认值的表
CREATE TABLE test_ddl (
    col1 INT DEFAULT 1,
    col2 VARCHAR(50) COMMENT '这是一个测试列'
);

-- 查看表结构
DESCRIBE test_ddl;
```

**预期结果：**
表创建成功，`DESCRIBE` 命令能正确显示列信息，包括默认值和注释。这证明 `DEFAULT`、`COMMENT` 子句在 MySQL 兼容模式下工作正常。

### 3. 验证存储过程与函数属性

检查是否支持 MySQL 存储过程的常见属性，如 `DEFINER`、`SQL SECURITY` 等。

**测试语句：**

```sql
DELIMITER //
CREATE PROCEDURE test_proc()
BEGIN
    SELECT 'Hello KingbaseES';
END //

-- 调用存储过程
CALL test_proc();
DELIMITER ;
```

**预期结果：**
存储过程创建成功，调用后返回 'Hello KingbaseES'。这验证了过程控制语言在兼容模式下的可用性。

## 第四部分：注意事项

在执行 MySQL 兼容性配置与迁移时，以下关键点需要特别注意，以避免潜在风险。

> **⚠️ 模式切换限制**
> KingbaseES 的工作模式（`pg`、`oracle`、`mysql`）是在**初始化集群时**确定的。一旦集群初始化完成，**无法直接切换**工作模式。如果需要从 PG 模式切换为 MySQL 模式，必须重新初始化集群并迁移数据。请在规划初期明确目标模式。

> **⚠️ 语法细微差异**
> 虽然 KingbaseES 提供了深度的 MySQL 兼容，但并非 100% 等同于原生 MySQL。
> *   **标识符引用**：MySQL 默认允许使用反引号 `` ` `` 引用标识符，KingbaseES 在兼容模式下通常也支持，但建议遵循 SQL 标准使用双引号 `"` 或不用引号，以提高代码可移植性。
> *   **大小写敏感**：MySQL 在 Linux 下表名默认区分大小写（取决于文件系统），而 KingbaseES 默认不区分。在迁移应用时，需注意表名的大小写一致性，避免在查询未加引号的表名时出现找不到表的情况。
> *   **自增主键**：`AUTO_INCREMENT` 在 KingbaseES 中由内部序列机制支持，行为应与 MySQL 一致，但在涉及主从复制或多节点写入时，需确认自增步长和偏移量的配置。

> **⚠️ 客户端驱动选择**
> 在应用连接时，如果使用 ODBC 驱动，确保驱动版本与 KingbaseES 服务端版本匹配。连接字符串中通常不需要额外指定模式，KingbaseES 服务端会根据 `kingbase.conf` 中的模式配置自动响应客户端的模式查询请求。

> **⚠️ 数据迁移工具推荐**
> 对于全量数据迁移，建议使用金仓自主研发的 **KES DTS** 或 **金仓数据迁移工具**。KES DTS 支持并行执行、断点续传和数据校验，能显著降低异构数据库迁移的工作量，实现从评估到迁移的一站式服务。

## 结语

通过上述步骤，你已经成功配置了 KingbaseES 的 MySQL 兼容模式，并验证了核心语法的支持情况。这为后续的业务迁移铺平了道路。

**下一步建议：**
1.  **全面评估**：使用 **金仓数据迁移工具** 对你的 MySQL 源库进行全面的兼容性扫描，生成详细的差异报告。
2.  **应用改造**：根据评估报告，调整应用程序中的 SQL 语句和 ORM 配置，重点处理数据类型映射和存储过程重写。
3.  **数据迁移**：使用 **KES DTS** 执行全量和增量数据迁移，并在迁移后进行严格的数据一致性校验。
4.  **性能调优**：迁移完成后，根据实际负载对 KingbaseES 进行参数调优，充分发挥其在高并发场景下的性能优势。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准
