# 金仓数据库：2. 核心技术原理

在信创与数据库国产化替代持续推进的背景下，金仓数据库在核心系统中的应用日益广泛，本文对此展开说明。

## 1. 引言

在复杂业务场景中，标准SQL聚合函数（如`SUM`、`AVG`、`COUNT`等）往往难以满足特定的计算需求。例如，在金融风控系统中需要实现加权评分聚合，在医疗数据分析中需执行非线性指标融合，或在物联网平台中对时序数据进行滑动窗口统计——这些都超出了内置聚合函数的能力范围。

面对此类挑战，**金仓数据库**在PostgreSQL兼容模式下提供了强大的自定义聚合函数扩展能力。该功能允许开发人员通过定义状态转移函数和最终计算逻辑，构建高度灵活的聚合操作，从而在数据库层直接完成复杂的业务计算，避免将大量中间数据传输至应用层处理，显著提升系统性能与响应效率。

本文将从核心技术原理出发，结合真实业务场景案例，深入讲解如何在金仓数据库环境中创建并优化自定义聚合函数，帮助IT技术人员和数据库管理员掌握这一关键技能，为复杂数据分析提供高效、可维护的技术方案。

![金仓数据库平替MongoDB，支持自定义聚合函数扩展](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/1d/29/20251107/5020e443/07f48d26-b7b7-4ae4-9a4c-c0e2ba08d9771927611985.png?Expires=1762598183&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=kjQNAxpXDPpZp93EX72XhABs2nM%3D)

## 2. 核心技术原理

金仓数据库在PostgreSQL兼容模式下支持完整的用户自定义聚合函数机制，其核心依赖于四个关键组件：**状态类型（STYPE）、初始值（INITCOND）、状态转移函数（SFUNC）和最终处理函数（FINALFUNC）**。

### 2.1 聚合函数执行流程

一个典型的自定义聚合函数执行过程如下：

1. **初始化状态变量**：根据指定的初始条件设置聚合状态；
2. **逐行更新状态**：对每一条输入记录调用状态转移函数，更新当前聚合状态；
3. **返回最终结果**：所有行处理完成后，调用最终函数将内部状态转换为输出结果。

这种“分步累积+最终合成”的模式，使得聚合可以高效地在线性扫描过程中完成，适用于大规模数据集。

### 2.2 关键语法结构

使用 `CREATE AGGREGATE` 命令定义自定义聚合函数，基本语法如下：

```sql
CREATE AGGREGATE 自定义聚合名 (
    BASETYPE = 输入数据类型,
    SFUNC = 状态转移函数名,
    STYPE = 状态数据类型,
    INITCOND = 初始状态值,
    FINALFUNC = 最终处理函数名
);
```

其中：
- `BASETYPE`：输入参数的数据类型；
- `SFUNC`：每次输入值到来时用于更新状态的函数；
- `STYPE`：用于保存中间状态的数据类型，可以是基本类型或复合类型；
- `INITCOND`：聚合开始前的状态初值；
- `FINALFUNC`：将最终状态转化为输出结果的函数。

### 2.3 支持复合状态类型

对于涉及多维度统计的复杂场景（如同时计算均值与方差），可通过创建复合类型作为状态容器：

```sql
CREATE TYPE avg_state AS (
    sum   DOUBLE PRECISION,
    count INTEGER
);
```

随后在状态转移函数中维护该结构体，实现更精细的控制逻辑。

## 3. 实践案例：实现加权平均值聚合函数

假设某银行信贷系统需根据客户信用等级赋予不同权重，计算贷款申请的加权评分。原始表结构如下：

```sql
CREATE TABLE loan_applications (
    applicant_id INT,
    score      DOUBLE PRECISION,  -- 评分（0-100）
    weight     DOUBLE PRECISION   -- 权重（信用等级系数）
);
```

我们需要实现一个名为 `weighted_avg` 的聚合函数，计算公式为：

$$
\text{加权平均} = \frac{\sum (score_i \times weight_i)}{\sum weight_i}
$$

### 步骤一：定义状态类型

```sql
CREATE TYPE weighted_avg_state AS (
    weighted_sum DOUBLE PRECISION,  -- 分子：加权总和
    total_weight DOUBLE PRECISION   -- 分母：权重总和
);
```

### 步骤二：编写状态转移函数

```sql
CREATE OR REPLACE FUNCTION weighted_avg_sfunc(
    state weighted_avg_state,
    score DOUBLE PRECISION,
    weight DOUBLE PRECISION
) RETURNS weighted_avg_state AS $$
DECLARE
    new_state weighted_avg_state;
BEGIN
    IF state IS NULL THEN
        new_state.weighted_sum := COALESCE(score * weight, 0);
        new_state.total_weight := COALESCE(weight, 0);
    ELSE
        new_state.weighted_sum := state.weighted_sum + COALESCE(score * weight, 0);
        new_state.total_weight := state.total_weight + COALESCE(weight, 0);
    END IF;
    RETURN new_state;
END;
$$ LANGUAGE plpgsql;
```

### 步骤三：编写最终处理函数

```sql
CREATE OR REPLACE FUNCTION weighted_avg_ffunc(
    state weighted_avg_state
) RETURNS DOUBLE PRECISION AS $$
BEGIN
    IF state.total_weight = 0 THEN
        RETURN 0.0;
    ELSE
        RETURN state.weighted_sum / state.total_weight;
    END IF;
END;
$$ LANGUAGE plpgsql;
```

### 步骤四：创建自定义聚合函数

```sql
CREATE AGGREGATE weighted_avg (
    DOUBLE PRECISION,
    DOUBLE PRECISION
) (
    SFUNC = weighted_avg_sfunc,
    STYPE = weighted_avg_state,
    INITCOND = '(0,0)',
    FINALFUNC = weighted_avg_ffunc
);
```

### 步骤五：测试聚合函数

插入示例数据：

```sql
INSERT INTO loan_applications VALUES 
(1, 85.0, 1.2),
(2, 90.0, 1.5),
(3, 78.0, 1.0),
(4, 92.0, 1.8);
```

执行查询：

```sql
SELECT weighted_avg(score, weight) AS result FROM loan_applications;
```

预期输出结果约为 `87.65`，符合加权平均计算逻辑。

## 4. 高级应用场景：滑动窗口百分位数统计

在物联网监控系统中，常需实时分析传感器数据的分布情况，例如获取过去一小时内温度读数的第95百分位值。传统方法通常需将原始数据导出至外部系统处理，而利用自定义聚合函数可在数据库内高效完成。

### 4.1 定义状态类型

```sql
CREATE TYPE percentile_state AS (
    values DOUBLE PRECISION[],
    max_size INTEGER
);
```

### 4.2 状态转移函数（保留最近N个值）

```sql
CREATE OR REPLACE FUNCTION percentile_sfunc(
    state percentile_state,
    value DOUBLE PRECISION
) RETURNS percentile_state AS $$
DECLARE
    new_values DOUBLE PRECISION[];
BEGIN
    IF state IS NULL THEN
        RETURN ROW(ARRAY[value], 1000)::percentile_state;
    END IF;

    IF array_length(state.values, 1) < state.max_size THEN
        new_values := array_append(state.values, value);
    ELSE
        new_values := state.values[2:array_upper(state.values,1)];
        new_values := array_append(new_values, value);
    END IF;

    RETURN ROW(new_values, state.max_size)::percentile_state;
END;
$$ LANGUAGE plpgsql;
```

### 4.3 最终处理函数（计算百分位）

```sql
CREATE OR REPLACE FUNCTION percentile_ffunc(
    state percentile_state,
    p DOUBLE PRECISION DEFAULT 0.95
) RETURNS DOUBLE PRECISION AS $$
DECLARE
    sorted_vals DOUBLE PRECISION[];
    len INTEGER;
    index DOUBLE PRECISION;
    lower_val DOUBLE PRECISION;
    upper_val DOUBLE PRECISION;
BEGIN
    IF state IS NULL OR array_length(state.values, 1) = 0 THEN
        RETURN NULL;
    END IF;

    SELECT ARRAY(SELECT unnest(state.values) ORDER BY 1) INTO sorted_vals;
    len := array_length(sorted_vals, 1);
    index := (len - 1) * p + 1;

    IF index <= 1 THEN
        RETURN sorted_vals[1];
    ELSIF index >= len THEN
        RETURN sorted_vals[len];
    ELSE
        lower_val := sorted_vals[floor(index)];
        upper_val := sorted_vals[ceil(index)];
        RETURN lower_val + (index - floor(index)) * (upper_val - lower_val);
    END IF;
END;
$$ LANGUAGE plpgsql;
```

### 4.4 创建聚合函数

```sql
CREATE AGGREGATE percentile_agg (
    DOUBLE PRECISION,
    DOUBLE PRECISION
) (
    SFUNC = percentile_sfunc,
    STYPE = percentile_state,
    INITCOND = '(,1000)'
);
```

此函数可用于近似计算任意百分位数，适用于大规模流式数据的实时分析。

## 5. 性能优化建议

1. **合理选择状态类型**：尽量使用轻量级数据结构，避免过度占用内存。
2. **限制状态大小**：对于无限增长的状态（如数组），应设定最大容量或采用采样策略。
3. **索引配合使用**：在聚合字段上建立合适索引，提升扫描效率。
4. **并行化支持**：若数据库版本支持并行查询，确保聚合函数为不可变（IMMUTABLE）以启用并行执行。
5. **监控资源消耗**：定期检查自定义聚合函数的CPU与内存使用情况，防止异常增长。

## 6. 结语

金仓数据库在PostgreSQL兼容模式下的自定义聚合函数机制，为复杂业务逻辑的数据库内计算提供了强大支持。通过灵活定义状态转移与结果生成逻辑，开发者能够突破标准SQL函数的局限，实现高性能、低延迟的数据分析解决方案。

本文介绍的加权平均与百分位数案例仅是冰山一角，更多高级应用如指数平滑、趋势检测、异常评分等均可基于相同原理实现。建议在实际项目中结合具体业务需求，充分发挥数据库的计算潜力，构建更加智能、高效的数据处理体系。
