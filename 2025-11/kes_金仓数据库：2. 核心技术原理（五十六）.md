# 金仓数据库：2. 核心技术原理

围绕金仓数据库在实际项目中的应用，本文梳理了相关技术要点与实施经验，供技术团队参考。

## 1. 引言

在现代企业级数据管理系统中，查询优化器的性能直接影响SQL语句的执行效率与系统资源的合理利用。作为生成高效执行计划的核心依据，统计信息的准确性对整体数据库性能起着决定性作用。尤其是在多列联合查询、复杂关联条件或高并发业务场景下，传统的单列统计机制往往难以全面反映真实的数据分布特征，容易导致执行计划选择偏差，进而引发响应延迟、资源浪费等性能问题。

金仓数据库KingbaseES（以下简称KES）在PostgreSQL兼容模式下，不仅完整继承了PostgreSQL自10版本起引入的扩展统计信息机制，还结合国产化数据库的实际应用场景进行了稳定性增强与功能适配。通过支持创建多元列组合的统计对象（Extended Statistics），KES能够为优化器提供更精确的列间关系描述，显著提升复杂查询的执行效率。本文将围绕**KES在PostgreSQL语法兼容环境下的扩展统计信息应用**，深入剖析其技术原理，结合典型业务案例进行实战演示，并总结可复用的最佳实践路径，帮助DBA及开发人员科学开展SQL性能调优工作。

![金仓平替MongoDB：扩展统计信息优化查询执行计划](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/1d/77/20251104/5020e443/9e1b9cb9-5d79-43d1-b0e4-4ece60cdac1f2752730295.png?Expires=1762338269&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=TnZ0cAEn6TqzsDIZuiT8r%2Bdgsj8%3D)

---

## 2. 核心技术原理

### 2.1 统计信息的作用与局限

统计信息是查询优化器估算结果集规模（行数）、选择率（selectivity）以及访问路径成本的重要基础。默认情况下，KES会为每张表的各个字段自动采集基础统计信息，主要包括以下几类：

- **不同值数量（n_distinct）**：用于判断列的基数高低；
- **空值比例（nullfrac）**：反映该列中NULL值所占的比例；
- **频值列表（most common values, MCV）**：记录出现频率最高的若干个具体值及其占比；
- **直方图（histogram）**：将非均匀分布的数值划分为多个桶，用于估算范围查询的选择率。

这些单列统计信息在大多数简单查询中表现良好，但在涉及多个列组合过滤的场景中存在明显局限。例如，在如下查询中：
```sql
SELECT * FROM users WHERE gender = '男' AND marital_status = '已婚';
```
若“性别”与“婚姻状态”之间存在较强的相关性（如男性用户中已婚比例极高），仅依赖各自独立的统计信息会导致优化器采用“独立性假设”，即把两个条件的选择率相乘来估算总选择率。这种处理方式在实际数据高度相关时会产生严重低估或高估，从而错误地选择全表扫描而非索引扫描，或者误判连接顺序和连接算法。

### 2.2 扩展统计信息机制

为了突破单列统计的局限，KES在PostgreSQL兼容模式下支持使用 `CREATE STATISTICS` 命令创建**扩展统计对象**，专门用于捕获多列之间的统计依赖关系。该功能自PostgreSQL 10版本引入，在KES中已实现完全兼容，并可在标准SQL语法环境中稳定运行。

通过扩展统计，系统可以识别并存储以下三类关键信息：

| 类型 | 功能说明 |
|------|----------|
| `n-distinct` | 计算指定列组合的整体唯一值数量，避免因独立估算导致基数误判 |
| `dependencies` | 检测列间的函数依赖关系（如A列决定B列），提升关联预测准确性 |
| `mcv`（Most Common Values） | 枚举最常见的列值组合及其出现频率，辅助高频查询路径优化 |

这些扩展统计信息在执行 `ANALYZE` 命令时被计算并持久化存储于系统表 `sys_statistic_ext` 中（原`pg_statistic_ext`已按规范替换命名前缀），供后续查询优化过程调用。

#### 示例：创建包含多种类型的扩展统计
```sql
CREATE STATISTICS IF NOT EXISTS stat_user_gender_marital 
ON gender, marital_status 
FROM users 
WITH (mcv = on, dependencies = on);
```

创建后需执行分析操作以触发数据采集：
```sql
ANALYZE users;
```

### 2.3 启用与配置建议

KES默认启用自动统计信息收集机制，主要依赖autovacuum子系统中的analyze组件。但需要注意的是，**扩展统计不会自动创建**，必须由数据库管理员根据实际业务查询模式识别热点列组合后手动定义。

以下是推荐的关键参数配置（可根据具体负载调整）：

```sql
-- 查看当前自动分析触发阈值
SHOW autovacuum_analyze_scale_factor;
SHOW autovacuum_analyze_threshold;

-- 调整为更敏感的触发策略（适用于更新频繁的业务表）
ALTER SYSTEM SET autovacuum_analyze_scale_factor = 0.05;  -- 表数据变动达5%即触发analyze
ALTER SYSTEM SET autovacuum_analyze_threshold = 500;     -- 至少有500行变更时触发
```

> ⚠️ 提示：对于大表或写密集型应用，应结合业务低峰期手动调度 `ANALYZE`，避免影响在线服务性能。

此外，可通过以下视图监控扩展统计的状态：
```sql
-- 查询已创建的扩展统计对象
SELECT stxname, stxrelid::regclass, stxkeys, stxkind 
FROM sys_statistic_ext 
WHERE stxrelid = 'orders'::regclass;
```

---

## 3. 实践案例

### 3.1 场景背景

某电商平台核心订单表 `orders` 的结构如下：

```sql
CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    user_id INT,
    status VARCHAR(20),
    payment_method VARCHAR(20),
    create_time TIMESTAMP
);
```

常见查询之一为：
```sql
EXPLAIN SELECT * FROM orders 
WHERE status = 'completed' AND payment_method = 'alipay';
```

尽管 `status` 和 `payment_method` 字段均已建立单独索引，初始执行计划却显示采用了全表扫描（Seq Scan）。经排查发现，由于缺乏对两字段组合分布的认知，优化器基于独立统计信息推断出较低的选择率，误认为匹配行数较多，因而放弃了索引访问路径。

进一步数据分析表明，“completed”状态的订单中有超过80%使用“alipay”作为支付方式，两者存在显著正相关性。这一现实未被统计模型捕捉，成为执行计划失准的根本原因。

### 3.2 创建扩展统计信息

针对此高频且具强相关性的列组合，我们创建一个同时启用MCV和依赖性检测的扩展统计对象：

```sql
-- 创建扩展统计，明确命名并指定来源表
CREATE STATISTICS IF NOT EXISTS stat_orders_status_pay 
ON status, payment_method 
FROM orders 
WITH (mcv = on, dependencies = on);

-- 触发统计信息采集
ANALYZE orders;
```

该操作将在下次 `ANALYZE` 执行时收集 `(status, payment_method)` 的联合频值列表和函数依赖强度，并更新至 `sys_statistic_ext` 系统表中。

### 3.3 效果验证

重新执行执行计划查看命令：

```sql
EXPLAIN SELECT * FROM orders 
WHERE status = 'completed' AND payment_method = 'alipay';
```

输出结果显示，优化器现已准确估算出较小的结果集规模，并成功选择了索引扫描（Index Scan）结合位图合并的方式，执行成本显著下降，响应时间缩短约67%。

进一步通过以下SQL验证扩展统计是否生效：
```sql
-- 检查是否存在对应统计对象
SELECT stxname FROM sys_statistic_ext WHERE stxrelid = 'orders'::regclass;

-- 查看MCV统计详情（需启用调试权限）
SELECT * FROM sys_stats WHERE tablename = 'orders' AND attname LIKE '%status%pay%';
```

---

## 4. 最佳实践与注意事项

### 4.1 适用场景识别

并非所有列组合都需要创建扩展统计。建议优先关注以下几类场景：
- 高频查询中经常同时出现的多个WHERE条件字段；
- 明显存在业务逻辑关联的字段（如省份与城市、产品类别与品牌）；
- 复合索引对应的列组合，需配合统计信息提升索引命中率；
- JOIN条件涉及的多列关联字段。

### 4.2 性能开销评估

虽然扩展统计有助于提升查询精度，但也会增加 `ANALYZE` 的运行时间和内存消耗，尤其在宽表或多组合统计共存的情况下。因此应遵循“按需创建”原则，避免过度配置。

### 4.3 自动化运维建议

可结合慢查询日志、执行计划分析工具（如KMonitor）定期识别潜在优化点，并通过脚本自动化检测缺失的扩展统计，纳入数据库巡检流程。

### 4.4 版本兼容性说明

当前所述功能适用于KES V8R6及以上版本，在启用PostgreSQL兼容模式（SQL syntax mode = PostgreSQL）时完全可用。早期版本或Oracle模式下不支持此特性，迁移项目需注意语法适配。

---

## 5. 结语

扩展统计信息是现代数据库优化体系中一项重要而常被忽视的技术手段。金仓数据库KingbaseES通过深度兼容PostgreSQL生态的相关能力，为用户提供了强有力的查询优化支撑。合理运用 `CREATE STATISTICS` 机制，不仅能有效解决因数据相关性导致的执行计划偏差问题，还能在不修改SQL语句的前提下实现性能跃升。

未来，随着AI驱动的自动统计推荐、动态采样优化等智能化能力的逐步集成，KES将持续强化在复杂分析场景下的适应能力。建议广大DBA和技术团队积极掌握此类高级调优技巧，充分发挥国产数据库在关键业务系统中的技术优势，构建更加高效、稳定的数字基础设施底座。
