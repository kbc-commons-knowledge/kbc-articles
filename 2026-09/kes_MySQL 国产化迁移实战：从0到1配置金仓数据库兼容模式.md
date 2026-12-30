# MySQL 国产化迁移实战：从0到1配置金仓数据库兼容模式

在信创与数据库国产化替代持续推进的背景下，金仓数据库在核心系统中的应用日益广泛，本文对此展开说明。

![文章示意图](http://192.168.0.139:8001/images/e0db76f0c3b0.png)


在数字化转型深入发展的当下，许多企业正面临将 MySQL 数据库平滑迁移至国产数据库的艰巨挑战。出于对数据安全与自主可控的严格要求，企业亟需一种能够无缝对接现有架构、降低迁移风险的解决方案。电科金仓（原人大金仓）推出的 KingbaseES MySQL 兼容版 V009R003C010 正是为此而生，该版本针对性能提升和高可用性保障做了优化，具备高度的 MySQL 兼容性，能够助力用户在迁移过程中对上层应用透明，实现低成本、低难度、低风险的平滑迁移。

本文将为你详细演示如何从零开始配置金仓数据库的 MySQL 兼容模式。通过本教程，你将掌握 KingbaseES 兼容模式的初始化、参数配置以及基础连接测试方法。操作完成后，你将拥有一个完全兼容 MySQL 语法的数据库环境，为后续的数据迁移和业务割接打下坚实基础，确保业务连续性不受影响。

## 第一部分：前置条件

在开始配置之前，请确保你的环境满足以下要求，这将帮助你避免后续操作中可能出现的兼容性问题。

1.  **操作系统环境**
    *   建议部署在主流 Linux 发行版上，如 CentOS 7、OpenEuler 或 KylinOS。
    *   确保系统内核版本符合要求，并已完成基础软件包的安装。

2.  **软件版本**
    *   已下载并安装 KingbaseES V9 数据库软件，特别是包含 MySQL 兼容特性的版本（如 V009R003C010 或更高版本）。
    *   确保安装介质完整，无损坏。

3.  **权限要求**
    *   需要拥有 Linux 系统的 `root` 权限，或具有 sudo 权限的普通用户，以便进行系统配置和文件操作。
    *   需要拥有数据库安装目录的读写权限，以便创建数据库实例。

4.  **网络与资源**
    *   确保服务器内存至少为 4GB，磁盘空间充足（建议预留 10GB 以上用于安装和初始数据）。
    *   确保防火墙已开放 KingbaseES 默认端口（通常为 54321 或自定义端口），以便后续连接测试。

## 第二部分：操作步骤

以下操作将以 Linux 系统为例，演示如何初始化一个兼容 MySQL 模式的 KingbaseES 实例。

### 步骤 1：创建数据库用户和组

为了遵循最小权限原则，我们不建议使用 root 用户运行数据库服务。

1.  使用 root 用户登录系统。
2.  创建数据库组 `kingbase`。
    ```bash
    groupadd kingbase
    ```
3.  创建数据库用户 `kingbase` 并加入该组。
    ```bash
    useradd -g kingbase -m kingbase
    ```
4.  设置用户密码（可选，但建议设置）。
    ```bash
    passwd kingbase
    ```

**预期结果**：系统中成功创建了 `kingbase` 组和用户，且用户主目录下生成了 `.bash_profile` 等配置文件。

### 步骤 2：安装 KingbaseES 软件

1.  将安装包上传至服务器，例如 `/opt/kingbase` 目录。
2.  赋予安装脚本执行权限。
    ```bash
    chmod +x /opt/kingbase/Install
    ```
3.  以 `kingbase` 用户身份执行安装脚本。
    ```bash
    su - kingbase
    /opt/kingbase/Install -i console
    ```
4.  在安装向导中，选择“数据库服务器”安装类型，并指定安装路径（如 `/opt/Kingbase/ES/V9`）。

**预期结果**：安装程序完成，KingbaseES 软件目录结构生成，包括 `bin`、`lib`、`data` 等目录。

### 步骤 3：初始化兼容 MySQL 模式的数据库实例

这是最关键的一步，需要指定兼容模式为 `mysql`。

1.  切换到 `kingbase` 用户。
    ```bash
    su - kingbase
    ```
2.  设置环境变量，指向 KingbaseES 的安装路径。
    ```bash
    export INSTALL_PATH=/opt/Kingbase/ES/V9
    export PATH=$INSTALL_PATH/Server/bin:$PATH
    export LD_LIBRARY_PATH=$INSTALL_PATH/Server/lib:$LD_LIBRARY_PATH
    ```
3.  使用 `sys_ctl` 或 `ksql` 相关的初始化命令创建新实例。假设实例目录为 `/opt/Kingbase/ES/V9/data/mysql_instance`。
    ```bash
    sys_ctl initdb -D /opt/Kingbase/ES/V9/data/mysql_instance -E UTF8 -X /opt/Kingbase/ES/V9/data/mysql_instance/pg_wal --compatibility_mode=mysql
    ```
    *注意：不同版本参数可能略有差异，请参照对应版本的官方文档。核心在于 `--compatibility_mode=mysql` 参数。*

**预期结果**：系统提示初始化成功，并在指定目录下生成 `kingbase.conf`、`postgresql.conf`（在兼容模式下可能表现为特定配置结构）、`pg_hba.conf` 等配置文件。

### 步骤 4：配置兼容模式参数

虽然初始化时指定了兼容模式，但建议显式检查 `kingbase.conf` 中的相关设置。

1.  编辑 `kingbase.conf` 文件。
    ```bash
    vi /opt/Kingbase/ES/V9/data/mysql_instance/kingbase.conf
    ```
2.  确保以下参数配置正确（具体参数名可能随版本更新，以官方文档为准）：
    *   确认兼容模式已开启。
    *   配置 `listen_addresses` 为 `*` 或具体 IP，以便远程连接。
    *   配置 `port` 为期望的端口号，如 `54321`。

**预期结果**：配置文件保存成功，无语法错误。

### 步骤 5：配置客户端认证与启动数据库

1.  编辑 `pg_hba.conf` 文件，允许本地或远程连接。
    ```bash
    vi /opt/Kingbase/ES/V9/data/mysql_instance/pg_hba.conf
    ```
2.  添加一行记录，允许特定网段或 IP 使用密码认证登录。
    ```text
    host all all 0.0.0.0/0 md5
    ```
3.  启动数据库实例。
    ```bash
    sys_ctl start -D /opt/Kingbase/ES/V9/data/mysql_instance -l logfile
    ```

**预期结果**：数据库服务启动成功，日志文件中无报错信息，进程正常运行。

## 第三部分：验证方法

配置完成后，你需要验证 MySQL 兼容模式是否生效。

1.  **连接测试**
    使用 `ksql` 工具连接数据库。
    ```bash
    ksql -U kingbase -d testdb -p 54321
    ```
    如果连接成功，你将看到 KingbaseES 的命令行提示符。

2.  **兼容性语法测试**
    在数据库中执行一些典型的 MySQL 语法，验证兼容层是否正常工作。
    ```sql
    -- 创建测试表，使用 MySQL 风格的语法
    CREATE TABLE test_mysql (
        id INT PRIMARY KEY,
        name VARCHAR(50)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;

    -- 插入数据
    INSERT INTO test_mysql VALUES (1, 'Kingbase');

    -- 查询数据
    SELECT * FROM test_mysql;
    ```

**预期结果**：
*   表创建成功，且存储引擎显示为兼容 MySQL 的格式。
*   数据插入和查询无报错，结果正确。
*   如果执行 `SHOW TABLE STATUS;` 或类似 MySQL 特有的命令能返回结果，则说明兼容模式配置非常成功。

## 第四部分：注意事项

在操作过程中，请注意以下关键点，以避免常见坑点。

> **注意：配置文件差异**
> 金仓目标环境按对应版本文档使用 `kingbase.conf`；源平台的 `postgresql.conf` 与代码示例按原环境保留，不全局替换。在配置兼容模式时，请务必编辑 `kingbase.conf`。

> **注意：系统前缀**
> 金仓目标环境按对应版本文档核对 `sys_`；源平台 `pg_` 标识及代码按实际语境保留，不全局替换。例如，初始化命令使用 `sys_ctl` 而非 `pg_ctl`。

> **注意：版本一致性**
> 金仓数据库只有 V8 和 V9 两个大版本。本教程基于 KingbaseES V9 编写。请确保你的软件版本与教程一致，不同版本的参数可能存在差异。严禁使用不存在的版本号（如 V10、X9 等）。

> **注意：兼容性边界**
> 虽然金仓数据库对 MySQL 的支持已从功能兼容阶段过渡到了强性能兼容、生态全面兼容阶段，但某些极端的、非标准的 MySQL 特性或特定版本独有的内部命令可能仍需少量调整。建议在迁移前使用金仓数据迁移评估工具 KES DMS 进行详细评估。

## 结语

通过上述步骤，你已经成功配置了一个兼容 MySQL 模式的 KingbaseES 实例。这只是国产化迁移的第一步。在实际生产中，你还需要考虑数据迁移、应用代码适配、性能调优等环节。

建议下一步：
1.  使用 KES DTS 或 KFS 进行数据迁移测试。
2.  对迁移后的系统进行全链路压测，确保性能满足业务需求。
3.  参考金仓官方文档，深入了解多模式兼容的其他特性，如 Oracle 或 SQL Server 兼容模式的配置。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准
