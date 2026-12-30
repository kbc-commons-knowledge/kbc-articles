# 金仓数据库：KES表膨胀监控：通过视图查询排查与优化实战

本文以金仓数据库为背景，围绕常见业务场景梳理技术思路、实施路径与注意事项。

![文章示意图](http://192.168.0.139:8001/images/793d03e1432a.png)


在进行KingbaseES V9数据库的日常运维中，表膨胀（Table Bloat）是导致查询性能下降和存储资源浪费的常见隐患。当数据库长期运行，频繁的INSERT、UPDATE和DELETE操作会产生大量不可见的“死元组”，这些垃圾数据并未立即从物理文件中移除，导致表文件体积远超实际数据所需大小。这种膨胀不仅占用宝贵的磁盘空间，还会拖慢全表扫描和索引维护的速度。本教程旨在帮助DBA和运维人员掌握一套标准化的监控与清理流程，通过视图查询精准定位膨胀源头，并利用内置工具进行优化。

完成本教程后，你将能够独立搭建基于Prometheus的监控环境，实时观察数据库膨胀指标；学会使用系统视图快速识别高膨胀率的表对象；并掌握使用标准清理命令对表进行安全、高效的物理清理，从而恢复数据库性能，确保存储资源的高效利用。

## 第一部分：前置条件

在开始执行监控与优化操作之前，请确保你的环境满足以下要求，这些是确保操作顺利进行的基础：

1.  **环境准备**：
    *   已部署并正常运行KingbaseES V9数据库实例。
    *   服务器操作系统为Linux，且已安装Prometheus监控组件及`kingbase-exporter`插件。
    *   确保Prometheus服务已启动，并可通过9090端口访问。

2.  **权限要求**：
    *   你需要拥有数据库的超级用户权限或具备`CREATEDB`和`CREATE EXTENSION`权限的管理员账号，以便创建扩展插件和管理表结构。
    *   对于监控指标查看，具备只读权限即可。

3.  **知识储备**：
    *   了解基本的SQL查询语句编写。
    *   熟悉Linux命令行操作，特别是systemctl服务管理命令。

## 第二部分：操作步骤

本部分将分为“监控搭建”和“视图排查与清理”两个阶段，带你从零开始建立表膨胀的可视化管理能力。

### 步骤 1：验证监控组件状态

首先，我们需要确认Prometheus和Kingbase Exporter是否正常工作，这是获取监控数据的前提。

1.  **检查防火墙状态**：确保服务器防火墙未阻止9090端口。
    ```bash
    [kingbase@node1 ~]$ systemctl status firewalld.service
    ```
    预期结果：如果显示 `Active: inactive (dead)` 或 `Active: active (running)` 且端口开放，则条件满足。若防火墙阻止，需配置放行策略。

2.  **访问Prometheus Targets**：
    在浏览器中访问 `http://<Prometheus_IP>:9090/targets`。
    预期结果：在Targets页面中，应能看到名为 `kingbase-exporter` 的Endpoint状态为 `UP`。这表示监控插件已成功采集到KingbaseES数据库的指标数据。

3.  **查看监控指标详情**：
    点击 `kingbase-exporter` 对应的Endpoint地址链接。
    预期结果：你将进入Metrics页面，这里列出了所有由Exporter采集的KingbaseES数据库指标，包括表大小、元组数量、膨胀率等关键数据。

### 步骤 2：初始化清理环境并创建测试数据

为了演示如何排查和清理表膨胀，我们需要在数据库中创建一个测试环境，模拟数据更新产生的膨胀场景。

1.  **创建测试表并插入数据**：
    创建一张包含主键的测试表，并插入大量数据以模拟生产环境的数据量。
    ```sql
    CREATE TABLE test_bloat_table (
        id SERIAL PRIMARY KEY,
        name VARCHAR(100),
        data TEXT
    );

    INSERT INTO test_bloat_table (name, data)
    SELECT 'test_name_' || i, repeat('x', 1000)
    FROM generate_series(1, 10000) AS i;
    ```
    预期结果：表创建成功，且插入了10000条记录。此时表结构已就绪，后续将对其进行更新操作以制造膨胀。

2.  **模拟数据更新产生死元组**：
    对部分数据进行更新，这会生成新的数据版本，而旧版本成为“死元组”，导致表膨胀。
    ```sql
    UPDATE test_bloat_table
    SET name = 'updated_name_' || id
    WHERE id % 2 = 0;
    ```
    预期结果：约5000条记录被更新。此时，虽然物理行数未变，但逻辑上的旧数据已堆积，表文件体积开始大于实际有效数据体积。

### 步骤 3：通过视图查询排查表膨胀

现在，我们通过查询系统视图来量化表的膨胀程度。KingbaseES提供了丰富的系统视图来辅助DBA进行诊断。

1.  **查询表膨胀率**：
    执行以下SQL语句，查看测试表的当前大小、死元组数量、活元组数量以及估算的膨胀率。
    ```sql
    SELECT
        schemaname || '.' || relname as table_name,
        pg_size_pretty(pg_relation_size(schemaname || '.' || relname)) as table_size,
        n_dead_tup,
        n_live_tup,
        round(n_dead_tup * 100 / (n_live_tup + n_dead_tup), 2) AS bloat_rate_percent
    FROM pg_stat_user_tables
    WHERE relname = 'test_bloat_table';
    ```
    预期结果：
    *   `table_size`：显示表占用的磁盘空间（如 1MB）。
    *   `n_dead_tup`：显示死元组数量（应大于0，因为我们执行了UPDATE）。
    *   `bloat_rate_percent`：显示膨胀率百分比。如果此值较高，则表明该表存在明显的膨胀问题，需要优化。

2.  **分析结果**：
    根据查询结果，你可以直观地看到 `test_bloat_table` 的膨胀情况。`n_dead_tup` 的存在证明了旧版本元组的堆积。

## 第三部分：验证方法

执行优化操作后，必须验证清理效果，确保操作成功且数据完整性未受损。

1.  **执行清理操作**：
    使用标准清理命令对测试表进行物理清理。
    ```sql
    VACUUM FULL test_bloat_table;
    ```
    预期结果：执行成功。此操作会重写表文件，移除死元组占用的空间。

2.  **再次查询验证**：
    重复步骤3中的查询语句，再次查看表的统计信息。
    ```sql
    SELECT
        schemaname || '.' || relname as table_name,
        pg_size_pretty(pg_relation_size(schemaname || '.' || relname)) as table_size,
        n_dead_tup,
        n_live_tup,
        round(n_dead_tup * 100 / (n_live_tup + n_dead_tup), 2) AS bloat_rate_percent
    FROM pg_stat_user_tables
    WHERE relname = 'test_bloat_table';
    ```
    预期结果：
    *   `table_size`：应明显小于清理前的数值，说明物理空间已回收。
    *   `n_dead_tup`：应变为0或接近0，说明死元组已被清除。
    *   `bloat_rate_percent`：应显著降低，接近0%。

3.  **业务功能验证**：
    对清理后的表进行一次简单的SELECT查询，确保数据可读且无丢失。
    ```sql
    SELECT count(*) FROM test_bloat_table;
    ```
    预期结果：返回的记录数应与清理前一致（10000条），证明数据完整性完好。

## 第四部分：注意事项

在操作过程中，请注意以下关键事项，以避免潜在风险：

> **⚠️ 锁表风险**：表膨胀清理操作（如 `VACUUM FULL`）通常需要对表加排他锁或共享锁。在生产环境中，大规模表的清理可能会短暂影响并发写入性能。建议在业务低峰期执行，并监控锁等待情况。

> **⚠️ 监控阈值设定**：并非所有膨胀都需要立即清理。通常建议当膨胀率较高时再考虑主动清理。对于低膨胀率的表，频繁的清理操作反而会增加系统I/O负担。

> **⚠️ 备份建议**：在执行任何可能改变表物理结构的维护操作前，建议对重要数据进行备份，以防误操作导致数据异常。

## 结语

通过本教程，你已经掌握了KingbaseES V9中表膨胀的监控、排查与优化实战技能。从搭建Prometheus监控面板到使用视图精准定位问题表，再到使用标准清理命令进行安全清理，形成了一套完整的运维闭环。

**下一步建议**：
1.  **自动化监控**：将上述SQL查询集成到KES OPS或KEMCC等集中运维平台中，设置自动告警阈值，实现膨胀问题的早发现、早处理。
2.  **定期维护策略**：结合业务高峰低谷期，制定定期的 `VACUUM` 维护计划，防止膨胀累积。
3.  **索引优化**：表膨胀往往伴随着索引膨胀，建议在清理表的同时，检查并重建相关索引，以获得最佳的性能提升。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准
