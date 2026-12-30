# 金仓数据库：核心技术原理：从AWR/KWR到SQL执行追踪

在某金融机构核心系统由 SQL Server 向金仓数据库（KingbaseES，简称 KES）迁移过程中，我们团队遇到了一个极具代表性的运维挑战：**原系统依赖的“查询存储（Query Store）”功能在新环境中失效，导致慢查询无法追溯、执行计划变化难以追踪，性能调优失去数据支撑**。系统上线后，业务响应延迟一度超过30%，而DBA却像在“黑盒”中排查问题——没有历史执行统计、无法对比SQL性能波动。

作为该项目的初级DBA，我深刻体会到：数据库迁移不仅是数据的搬移，更是运维能力的延续与重构。尤其对于金融类7×24小时运行的核心系统而言，缺乏有效的性能诊断手段将直接影响系统的稳定运行。幸运的是，金仓数据库提供了兼容性强、机制完善的**KWR（Workload Repository）性能诊断体系**，结合其内置的SQL执行监控能力，成功填补了这一关键空白，实现了从“无据可依”到“精准定位”的转变。

本文将围绕这一典型场景，深入解析金仓数据库如何通过技术能力复现并增强SQL Server的查询存储价值，助力企业实现平滑迁移与高效运维。

## 核心技术原理：从AWR/KWR到SQL执行追踪

### 查询存储的本质需求

SQL Server 的 Query Store 是一种自动捕获查询文本、执行计划和运行时统计信息的功能模块，核心价值在于：
- **历史回溯**：记录每条SQL的历史执行性能。
- **趋势分析**：识别性能退化或突变的语句。
- **执行计划比较**：分析同一SQL不同执行计划的成本差异。
- **强制执行计划**：干预优化器选择，稳定性能。

当迁移到金仓数据库时，若这些能力缺失，则意味着失去了性能治理的“眼睛”。

### 金仓数据库的应对方案：KWR + 动态性能视图

金仓数据库并未直接提供名为“Query Store”的功能，但通过其**KWR（Workload Repository）机制**与**动态性能视图（如 `sys_stat_statements`）** 构建了一套等效甚至更灵活的性能诊断体系。

#### （1）KWR：工作负载快照采集
KWR 类似于 Oracle 的 AWR，定期采集数据库级性能指标快照，包括：
- 等待事件统计
- SQL执行次数、耗时、I/O消耗
- 缓冲区命中率、锁等待等全局状态

启用KWR需配置参数：

```sql
-- 开启KWR自动快照采集（默认周期为60分钟）
ALTER SYSTEM SET kwr_snapshot_interval = '60min';
ALTER SYSTEM SET kwr_retention_days = 7; -- 保留7天数据
SELECT sys_reload_conf(); -- 重载配置
```

可通过以下命令手动触发快照：

```sql
SELECT sys_kwr_create_snapshot();
```

查看最近快照列表：

```sql
SELECT snap_id, begin_time, end_time 
FROM sys_kwr_snapshots 
ORDER BY snap_id DESC LIMIT 5;
```

![金仓数据库KWR快照管理界面展示](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/1d/27/20251104/5020e443/e8858092-01c5-474c-870f-6bcb09f15cf91355601796.png?Expires=1762309676&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=3EUnu0y%2FwgTZB%2BkUZS3e5mvoGsQ%3D)

#### （2）sys_stat_statements：细粒度SQL监控

该扩展模块可实时统计所有SQL的执行情况，是实现“查询存储”功能的核心组件。

安装并启用：

```sql
-- 安装扩展
CREATE EXTENSION sys_stat_statements;

-- 配置参数（postgresql.conf）
shared_preload_libraries = 'sys_stat_statements'
sys_stat_statements.track = all
track_io_timing = on
```

重启数据库后即可使用。常用查询示例如下：

```sql
-- 查看最耗时的前10条SQL
SELECT 
    query,
    calls,
    total_time,
    mean_time,
    rows,
    shared_blks_read + shared_blks_written AS io_total
FROM sys_stat_statements 
ORDER BY total_time DESC 
LIMIT 10;
```

```sql
-- 查找执行时间波动大的SQL（疑似执行计划变更）
SELECT 
    query,
    max_time - min_time AS time_diff
FROM sys_stat_statements 
WHERE calls > 10 AND (max_time - min_time) > 1000  -- 波动超1秒
ORDER BY time_diff DESC;
```

> ✅ **优势说明**：相比SQL Server Query Store，`sys_stat_statements` 更轻量、可控性强，且支持按数据库、用户维度过滤，便于多租户环境下的精细化管理。

## 实践案例：某金融交易系统迁移实战

在本次迁移项目中，目标系统为一家大型商业银行的核心交易系统，日均交易量达千万级，对数据库性能与稳定性要求极高。原系统基于 SQL Server 2019，并长期依赖 Query Store 进行性能监控与故障回溯。迁移至金仓数据库 KingbaseES V8R6 后，初期面临三大突出问题：

1. 慢查询无法定位源头；
2. 执行计划频繁切换导致响应时间不稳定；
3. 缺乏历史数据支撑容量规划与性能压测验证。

为此，我们制定了以 KWR 和 `sys_stat_statements` 为核心的性能监控体系建设方案。

### 监控架构部署

首先，在测试环境中完成监控组件的部署与验证：

- 启用 `sys_stat_statements` 扩展，确保所有SQL语句的执行频次、耗时、I/O等指标被准确记录；
- 配置 KWR 快照周期为每30分钟一次，满足高频率性能采样需求；
- 建立自动化脚本，每日生成性能报告，包含TOP N慢SQL、执行计划变动预警、资源瓶颈分析等内容。

同时，为了避免监控本身带来额外开销，我们对 `sys_stat_statements` 设置了合理的跟踪范围，仅针对生产库的关键业务模式进行重点监控，避免全量采集带来的内存压力。

### 性能问题定位实例

某日生产系统出现间歇性卡顿，部分交易接口平均响应时间上升至800ms以上（正常值约120ms）。通过传统方式难以快速锁定问题SQL。

我们立即执行以下操作：

```sql
-- 提取最近一小时内执行时间波动较大的SQL
SELECT 
    substr(query, 1, 100) AS sql_sample,
    calls,
    mean_time,
    max_time,
    min_time,
    (max_time - min_time) AS fluctuation
FROM sys_stat_statements 
WHERE calls > 50 
  AND mean_time > 50 
  AND (max_time - min_time) > 500
ORDER BY fluctuation DESC 
LIMIT 5;
```

结果发现一条订单查询语句存在显著性能波动，进一步结合 `EXPLAIN ANALYZE` 分析其执行计划变化，确认由于统计信息未及时更新，导致优化器选择了全表扫描而非索引扫描。

解决方案如下：
- 手动触发统计信息收集：`ANALYZE orders_table;`
- 对该SQL设置执行计划绑定（使用金仓提供的执行计划管理功能）；
- 将该类高频关键SQL纳入定期统计信息刷新任务。

调整后，该语句平均执行时间恢复至150ms以内，系统整体响应恢复正常。

### 构建长期性能基线

为进一步提升运维主动性，我们在KWR基础上构建了性能基线模型：

- 利用 `sys_kwr_generate_report()` 生成每日/每周性能对比报告；
- 提取关键指标如TPS、QPS、缓冲命中率、锁等待时间等，绘制趋势图；
- 设定阈值告警机制，当某项指标偏离基线超过20%时自动通知DBA团队。

此外，还开发了一个简易的Web可视化平台，集成慢SQL排行榜、执行计划变更历史、热点对象访问统计等功能，极大提升了团队协作效率。

## 方案总结与最佳实践建议

通过本次迁移实践，我们验证了金仓数据库在替代 SQL Server Query Store 场景下的可行性与优越性。虽然名称不同、架构有别，但 KWR 与 `sys_stat_stat_statements` 的组合完全能够覆盖原有功能，并具备更高的灵活性和可定制性。

以下是我们在实践中总结出的最佳实践建议：

1. **优先启用 `sys_stat_statements`**：作为SQL级监控的基础工具，应在系统上线前完成配置并纳入标准化流程。
2. **合理设置KWR采集频率**：对于高负载系统，建议将快照间隔调整为30分钟；低负载系统可维持60分钟。
3. **结合外部监控工具联动**：可将KWR输出报告接入Zabbix、Prometheus等通用监控平台，实现统一告警。
4. **建立SQL准入机制**：在应用发布流程中加入SQL审查环节，利用 `sys_stat_statements` 数据反向推动代码优化。
5. **定期归档与清理历史数据**：避免 `sys_stat_statements` 表过大影响性能，建议每月清理非关键库的统计信息。

## 结语

数据库迁移不仅仅是数据的物理转移，更是一次运维体系的重建过程。面对SQL Server特有功能缺失的挑战，不应简单视为短板，而应视作升级现有监控能力的机会。金仓数据库凭借其开放的架构设计和丰富的诊断工具链，为企业提供了坚实的技术底座。

未来，随着智能化运维的发展，我们计划进一步探索基于机器学习的异常检测算法，结合KWR与 `sys_stat_statements` 的历史数据，实现真正的“预测式”性能管理。这不仅有助于提升系统可用性，也为金融行业的数字化转型提供了有力支撑。
