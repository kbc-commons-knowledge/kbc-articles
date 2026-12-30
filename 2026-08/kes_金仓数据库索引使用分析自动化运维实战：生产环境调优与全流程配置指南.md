# 金仓数据库索引使用分析自动化运维实战：生产环境调优与全流程配置指南

![金仓数据库索引使用分析自动化运维实战配图](https://dashscope-a717.oss-accelerate.aliyuncs.com/1d/8e/20260818/b2c23dbd/30616851-qyEHd7vG_aebe05020753.png?Expires=1787092231&OSSAccessKeyId=LTAI5tPxpiCM2hjmWrFXrym1&Signature=6Dib86MNjDVam2rrpjEmeuA%2BmGQ%3D)

在生产环境中，索引策略的优劣直接决定了数据库的查询响应时间与系统整体吞吐量。本指南旨在帮助 DBA 和运维人员建立一套基于电科金仓数据库（KingbaseES）的索引使用分析自动化运维体系，参考[金仓数据库助力上海港引航站生产系统](https://www.kingbase.com.cn/news/details_584_30734.html)等核心业务场景的最佳实践，将能更有效地保障业务连续性。在开始操作前，请确保你已具备 KingbaseES 数据库的超级管理员权限（如 sysdba 或 system），且服务器操作系统环境已准备好必要的监控脚本执行权限。通过本教程，你将掌握如何利用电科金仓数据库自带的系统视图与外部分析工具，自动识别低效、冗余及缺失的索引，并实现从分析到调优的全流程闭环，最终达成提升查询性能、降低资源消耗的目标。

本方案的核心价值在于将原本依赖人工经验判断的索引优化工作，转化为可量化、可复现的自动化流程。你将不再需要花费大量时间手动扫描慢查询日志或猜测索引使用情况，而是通过配置自动化脚本，每日生成详细的索引健康报告。操作完成后，你将获得一份清晰的索引优化清单，明确哪些索引需要重建、哪些可以安全删除，从而让数据库保持在良好运行状态。

## 第一部分：前置条件与环境准备

在深入具体的操作步骤之前，必须确保基础环境满足自动化分析的要求。电科金仓数据库的索引分析功能依赖于系统视图的统计信息准确性以及操作系统层面的脚本执行能力。

**1. 数据库版本与权限**-**版本要求**：本指南基于 **KingbaseES** 版本进行编写。请确保系统视图统计功能已开启，以满足自动化运维场景需求。
- **账号权限**：执行索引分析操作需要使用具有超级管理员权限（如 sysdba 或 system）的账号。需具备相应权限方可访问 `sys_stat_user_index` 等核心系统视图。
- **统计信息更新**：确保数据库已开启自动统计信息收集功能，或已配置定期的 `VACUUM ANALYZE` 任务。若统计信息过期，索引使用分析结果可能影响分析结果的准确性。

**2. 操作系统与工具准备**-**操作系统**：Linux 环境（如麒麟、CentOS 等），需具备 `bash` 或 `zsh` 脚本执行环境。
- **连接工具**：准备电科金仓数据库客户端工具，用于在脚本中执行 SQL 分析语句。
- **日志目录**：在数据库服务器规划专门的目录（如 `/opt/kes/ops/index_audit`）用于存放生成的分析报告和脚本，确保该目录对执行脚本的操作系统用户具有读写权限。
- **调度工具**：建议配置 `crontab` 或金仓数据库自带的运维管理平台（如 KOPS），亦可结合[金仓KEMCC统一管控运维平台](https://www.kingbase.com.cn/news/details_584_262718.html)实现更高效的资源调度与任务编排。

> **注意**：在正式环境运行分析脚本前，请务必在测试环境验证脚本逻辑，避免在生产高峰期执行可能产生额外 I/O 的操作。

## 第二部分：自动化索引分析操作流程

本部分将分步骤演示如何构建并执行索引分析脚本。我们将通过编写 Shell 脚本结合 SQL 查询，自动提取索引使用情况数据。

### 步骤 1：构建索引使用情况分析 SQL 脚本

首先，我们需要编写一个 SQL 脚本，用于查询当前数据库中所有表的索引使用情况，包括扫描次数、行数、索引大小以及是否被使用等关键指标。

在终端中创建文件 `index_analysis.sql`，内容如下：

```sql
-- index_analysis.sql
-- 获取索引使用详细统计信息
SELECT
    schemaname,
    relname AS table_name,
    indexrelname AS index_name,
    idx_scan AS index_scans,
    idx_tup_read AS tuples_read,
    idx_tup_fetch AS tuples_fetched,
    pg_size_pretty(pg_relation_size(indexrelid)) AS index_size,
    pg_size_pretty(pg_relation_size(relid)) AS table_size,
    CASE
        WHEN idx_scan = 0 THEN '未使用'
        ELSE '已使用'
    END AS usage_status,
    CASE
        WHEN idx_scan = 0 AND pg_relation_size(indexrelid) > 1048576 THEN '建议删除(大于1MB，需人工复核)'
        ELSE '正常'
    END AS recommendation
FROM sys_stat_user_index
WHERE schemaname NOT IN ('sys_catalog', 'sys_information_schema')
ORDER BY pg_relation_size(indexrelid) DESC;
```

**预期结果**：
执行该 SQL 后，你将获得一个包含所有用户索引的详细列表。重点关注 `idx_scan` 为 0 且 `recommendation` 标记为“建议删除”的记录，这些通常是造成存储浪费的冗余索引。

### 步骤 2：编写自动化 Shell 分析脚本

接下来，编写 Shell 脚本调用上述 SQL 并生成报告。创建文件 `auto_index_audit.sh`：

```bash
#!/bin/bash
# auto_index_audit.sh

# 配置变量
DB_HOST="127.0.0.1"
DB_PORT="54321"
DB_NAME="mydb"
DB_USER="sysdba"
OUTPUT_DIR="/opt/kes/ops/index_audit"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
REPORT_FILE="${OUTPUT_DIR}/index_report_${TIMESTAMP}.txt"
SQL_FILE="/opt/kes/ops/index_analysis.sql"

# 确保输出目录存在
mkdir -p ${OUTPUT_DIR}

# 执行 SQL 并生成报告
echo "开始执行索引分析任务..." | tee -a ${REPORT_FILE}

sys_ksql -h ${DB_HOST} -p ${DB_PORT} -U ${DB_USER} -d ${DB_NAME} -f ${SQL_FILE} >> ${REPORT_FILE} 2>&1

# 添加分析摘要
echo "" | tee -a ${REPORT_FILE}
echo "分析完成时间：$(date)" | tee -a ${REPORT_FILE}
echo "报告生成路径：${REPORT_FILE}" | tee -a ${REPORT_FILE}

# 检查是否有未使用的索引
UNUSED_COUNT=$(sys_ksql -h ${DB_HOST} -p ${DB_PORT} -U ${DB_USER} -d ${DB_NAME} -t -c "SELECT count(*) FROM sys_stat_user_index WHERE idx_scan = 0 AND schemaname NOT IN ('sys_catalog', 'sys_information_schema');")

if [ ${UNUSED_COUNT} -gt 0 ]; then
    echo "警告：检测到 ${UNUSED_COUNT} 个未使用的索引，请检查报告详情。" | tee -a ${REPORT_FILE}
else
    echo "状态良好：未检测到未使用的索引。" | tee -a ${REPORT_FILE}
fi

echo "任务结束。"
```

赋予脚本执行权限并运行：
```bash
chmod +x auto_index_audit.sh
./auto_index_audit.sh
```

**预期结果**：
脚本执行完毕后，在 `/opt/kes/ops/index_audit/` 目录下会生成以时间戳命名的报告文件。报告中会列出所有索引的统计信息，并在末尾给出明确的警告或状态提示。

### 步骤 3：配置定时任务实现自动化

为了确保持续监控，需要将脚本添加到系统的定时任务中。

1.  编辑 crontab：`crontab -e`
2.  添加以下行，设置为每天凌晨 2 点执行：
    ```bash
    0 2 * * * /opt/kes/ops/auto_index_audit.sh >> /var/log/index_audit.log 2>&1
    ```

**预期结果**：
系统将在每天指定时间自动运行分析脚本，并将结果累积保存。运维人员只需定期检查最新报告或配置邮件告警即可。

## 第三部分：验证操作是否成功

完成配置后，必须通过以下方式验证自动化流程的有效性：

1.  **检查报告生成**：
    进入 `/opt/kes/ops/index_audit/` 目录，确认是否存在最新时间戳的报告文件。打开文件，检查内容是否包含完整的索引列表和统计数值。
    - **成功标志**：文件存在，内容无乱码，包含预期的列名和数据。

2.  **验证 SQL 查询准确性**：
    手动在客户端中执行 `SELECT * FROM sys_stat_user_index LIMIT 5;`，对比手动查询结果与脚本报告中的前几行数据。
    - **成功标志**：手动查询结果与报告中的索引扫描次数、大小等数据完全一致。

3.  **确认定时任务触发**：
    查看 `/var/log/index_audit.log` 或系统日志，确认 cron 任务是否按计划触发。
    - **成功标志**：日志中显示“开始执行索引分析任务..."且无报错信息。

4.  **异常场景测试**：
    模拟一个长时间未使用的索引（通过创建索引后不执行相关查询），运行脚本后观察报告是否将其标记为“建议删除”。
    - **成功标志**：脚本能正确识别未访问的索引并给出相应建议。

## 第四部分：操作过程中的关键注意事项

在实施自动化索引分析的过程中，有几个关键点需要特别注意，以避免误操作或性能波动。

> **关键提示 1：统计信息时效性**
> 索引分析依赖 `sys_stat_user_index` 视图中的统计数据。如果数据库近期进行了大量的 DML 操作（插入、更新、删除）但尚未执行 `VACUUM ANALYZE`，统计信息将滞后，导致分析结果不准确。建议在自动化脚本执行前，先添加一条 `ANALYZE` 命令，或确保数据库的自动统计收集机制处于开启状态。

> **关键提示 2：生产环境执行时机**
> 虽然 `sys_stat_user_index` 的查询本身开销极小，但生成报告时的全量扫描在超大规模表下仍可能占用少量资源。务必将定时任务设置在业务低峰期（如凌晨），建议避开业务高峰期触发。

> **关键提示 3：谨慎删除索引**
> 自动化脚本生成的“建议删除”列表仅供参考。**严禁直接在生产环境执行自动删除命令**。任何索引的删除操作都必须经过人工复核，确认该索引确实无业务查询依赖，且不会影响主键或唯一约束的维护。

> **关键提示 4：系统视图的权限控制**
> 确保执行脚本的数据库用户拥有访问 `sys_stat_user_index` 的权限。如果使用了多租户或权限隔离环境，需提前确认 `PUBLIC` 权限或特定角色的授予情况。

## 结语

通过上述步骤，你已经成功构建了电科金仓数据库的索引使用分析自动化运维体系。这不仅解决了人工排查效率低下的痛点，更为生产环境的持续调优提供了数据支撑。

**下一步建议**：
1.  **建立告警机制**：将自动化脚本的输出集成到监控平台（如 KOPS 或第三方监控工具），参考[接入网监控运维系统数据库实践](https://www.kingbase.com.cn/case1/details_569_30163.html)的告警联动机制，当检测到大量未使用索引或索引空间异常增长时，自动发送告警通知。
2.  **定期深度复盘**：每月对生成的报告进行一次人工深度复盘，结合业务变更情况，制定长期的索引优化规划。
3.  **扩展分析维度**：在基础分析稳定后，可进一步结合慢查询日志（Slow Query Log）分析，将索引优化与具体 SQL 语句的改写相结合，实现更深层次的性能调优。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。实际操作请根据具体生产环境配置进行调整。
