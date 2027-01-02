# 金仓数据库(KingbaseES)窗口函数实战：三步完成排名与累计分析

面对报表中的月度排名、部门内累计占比等需求，金仓数据库(KingbaseES)提供的窗口函数可以把原本冗长的自连接和关联子查询改写成更直观的分析 SQL。本文围绕排名、累计、前后行对比和分布统计四类场景，梳理窗口函数的适用边界、执行机制、三步写法以及性能优化建议。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/4a75b971-8dec-4420-83cc-93f7e78aac68.webp)

很多开发者遇到“每个部门工资前三名”“某员工工资相对同部门平均值的偏差”这类问题时，会先想到嵌套查询。数据量达到百万级甚至千万级后，自连接和子查询会让执行计划变复杂，性能瓶颈也会变得明显。窗口函数（Window Functions）是数据库内核提供的分析能力，在 [KingbaseES](https://docs.kingbase.com.cn/cn/KES-V9R1C10/safe/) V9 中，它不仅能简化 SQL 逻辑，也能提升复杂分析场景下的执行效率。

## 先厘清边界：窗口函数不是分组聚合

理解窗口函数前，需要先把它与聚合函数区分开。窗口函数会在结果集的每一行上执行计算，但不会减少结果集的行数；聚合函数则通常配合 `GROUP BY` 把多行压缩成一行。

下面这份对照表可以帮助快速判断适用场景。窗口函数适合“多行聚合”或“行间计算”，而不是只返回分组统计结果。

| 场景 | 常见诉求 | 传统 SQL 的难点 | 窗口函数做法 |
| --- | --- | --- | --- |
| **数据排名** | 获取每个部门工资前三名的员工 | 需要多次自连接或子查询，逻辑复杂 | 使用 `RANK()` 或 `DENSE_RANK()` 一步完成 |
| **累计计算** | 计算某员工相对于同部门平均工资的偏差 | 需要关联子查询计算部门平均值 | 使用 `AVG() OVER(PARTITION BY ...)` 直接计算 |
| **前后行对比** | 比较当前行数据与前一行数据的差值 | 需要自连接匹配 `id-1`，效率较低 | 使用 `LAG()` 或 `LEAD()` 轻松实现 |
| **分布统计** | 计算销售额在全公司中的累积百分比 | 需要复杂子查询统计总数和累计值 | 使用 `CUME_DIST()` 或 `PERCENT_RANK()` |

从表中可以看出，窗口函数的核心价值是**在保留行明细的同时完成聚合计算**。如果只需要分组后的统计结果，例如每个部门的总销售额，使用 `GROUP BY` 即可；如果既要保留每笔交易明细，又要计算该交易在部门内的排名或累计占比，窗口函数会更高效。

## 执行机制：分区与排序如何配合

窗口函数的执行并不只是“扫描后计算”，其背后涉及**分区（Partitioning）**和**排序（Ordering）**两个关键环节。

以 `SELECT SUM(sales) OVER(PARTITION BY region) FROM orders` 为例，[金仓](https://www.kingbase.com.cn/news/details_584_158381.html)数据库内核会先对数据做物理或逻辑上的分区，把数据切分成多个互不干扰的窗口。`PARTITION BY region` 会把数据按区域划分为华东、华北等独立处理块。

随后，内核会在每个分区内部执行排序。如果查询中包含 `ORDER BY date`，数据库会在各分区内确定当前行的前后关系；这正是 `LAG()`、`LEAD()` 等函数能够访问上一行或下一行数据、而无需自连接的原因。排序也是窗口函数性能的关键点。

在 KingbaseES V9 中，分区和排序操作经过了优化，引擎会尽量利用内存中的排序缓冲区来减少磁盘 I/O。面对大规模数据时，理解这一机制有助于优化 SQL：例如确保 `PARTITION BY` 和 `ORDER BY` 的列上有合适索引，或者在数据量极大时考虑使用临时表预先排序。

还需要注意，窗口函数的计算发生在查询的后期阶段，因此它可以与 `SUM`、`AVG` 等聚合函数结合使用，聚合函数本身也可以作为窗口函数的一部分，形成“聚合窗口函数”。这种灵活性是传统 SQL 较难提供的。

## 实践路径：三步完成排名与累计

在 KingbaseES V9 中，复杂的排名和累计计算可以归纳为三个步骤：**定义分区**、**定义排序**、**应用函数**。下面结合一个销售场景说明。

假设有一张销售表 `sales_data`，包含 `employee_id`、`department`、`sales_amount` 和 `sale_date`。目标是找出每个部门中销售额最高的前3名员工，并计算他们的销售额占本部门总销售额的百分比。

### 第一步：定义分区（PARTITION BY）

按部门分组计算，同时保留明细行。

```sql
SELECT 
    employee_id,
    department,
    sales_amount,
    SUM(sales_amount) OVER(PARTITION BY department) as dept_total_sales
FROM sales_data;
```

这里的 `PARTITION BY department` 表示计算总和时只考虑同部门数据，但结果中仍然保留所有员工行。

### 第二步：定义排序（ORDER BY）

接着在每个部门内部按销售额降序排列，以便确定排名。

```sql
SELECT 
    employee_id,
    department,
    sales_amount,
    RANK() OVER(PARTITION BY department ORDER BY sales_amount DESC) as sales_rank
FROM sales_data;
```

`ORDER BY sales_amount DESC` 让 `RANK()` 能够正确识别“最高”“次高”等排名。

### 第三步：应用函数并过滤

最后把排名函数与百分比计算结合起来，并筛选出前3名。

```sql
SELECT * FROM (
    SELECT 
        employee_id,
        department,
        sales_amount,
        RANK() OVER(PARTITION BY department ORDER BY sales_amount DESC) as sales_rank,
        ROUND(sales_amount * 100.0 / SUM(sales_amount) OVER(PARTITION BY department), 2) as pct_of_dept
    FROM sales_data
) sub
WHERE sales_rank <= 3;
```

在 KingbaseES V9 中，这类嵌套查询的执行效率较高，因为优化器可以识别窗口函数的重复计算并优化执行计划。可以直接运行上述 SQL，查看结果是否符合预期。

## 性能优化与落地建议

窗口函数功能强大，但在大数据量场景下如果使用不当，也可能带来性能问题。结合 KingbaseES 的架构，有几点实践建议。

1. **索引策略很关键**

   窗口函数的 `ORDER BY` 子句往往是性能瓶颈。如果 `PARTITION BY` 和 `ORDER BY` 涉及的列上有合适索引，数据库可以避免全表排序，直接利用索引顺序扫描。例如为 `sales_data(department, sales_amount DESC)` 创建复合索引，可以提升 `RANK()` 或 `SUM() OVER()` 的执行速度。

2. **避免不必要的分区**

   如果数据量极大，且 `PARTITION BY` 列的基数（唯一值数量）过高，会产生大量小分区，增加内存管理和排序开销。此时可以考虑先做数据预聚合，或者使用 `DISTINCT` 减少分区数量。

3. **关注执行计划**

   在 KingbaseES 中，可以使用 `EXPLAIN ANALYZE` 查看窗口函数的执行计划，重点关注窗口函数节点的执行时间和内存使用情况。如果出现大量磁盘排序（Disk Sort），通常说明需要优化索引或调整 `work_mem` 参数。

4. **结合 KingbaseES 智能运维**

   对于生产环境中的复杂窗口查询，建议结合金仓的 KES OPS 或 KES Studio 进行性能监控。这些工具可以自动识别慢 SQL 并提供优化建议。例如，KES OPS 可以实时展示[窗口函数](https://docs.kingbase.com.cn/cn/KES-V9R3C15/application/application-develop-guide/reference/mysql/functions_operators/window_functions)的执行耗时，帮助 DBA 快速定位性能热点。

## 结语

窗口函数通过分区和排序机制，让数据排名和累计计算变得更简单、更高效。在 KingbaseES V9 中，这一能力得到了深度优化，可以应对大规模数据的复杂分析需求。掌握其核心原理和最佳实践，有助于提升日常数据处理效率。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。

* * *

**💡 更多资源推荐**

如果您希望更深入地了解金仓数据库（KingbaseES）及其在各行业的应用实践，我们为您整理了以下官方资源，助您快速上手、高效开发与运维：

-   [金仓社区](https://bbs.kingbase.com.cn/)：技术交流、问题答疑、经验分享的一站式互动平台，与DBA和开发者同行共进。
-   [金仓解决方案](https://www.kingbase.com.cn/solution/details_522_491.html)：一站式全栈数据库迁移与云化解决方案，兼容多源异构数据平滑迁移，保障业务高可用、实时集成与持续高性能。
-   [金仓案例](https://www.kingbase.com.cn/category/case.html)：真实用户场景与落地成果，展现金仓数据库在高可用、高性能、信创适配等方面的卓越能力。
-   [金仓文档](https://docs.kingbase.com.cn/)：权威、详尽的产品手册与技术指南，涵盖安装部署、开发编程、运维管理等全生命周期内容。
-   [金仓知识库](https://bbs.kingbase.com.cn/knowledge)：结构化知识图谱与常见问题解答，快速定位技术要点。
-   [用户实践](https://bbs.kingbase.com.cn/blog)：汇聚用户真实心得与实践智慧，让你的数据库之旅有迹可循。
-   [免费在线体验](https://kesonline.kingbase.com.cn/)：无需安装，即开即用，快速感受KingbaseES核心功能。
-   [免费下载](https://www.kingbase.com.cn/download.html)：获取最新版安装包、驱动、工具及补丁，支持多平台与国产芯片环境。
-   [数字化建设百科](https://www.kingbase.com.cn/explore/)：涵盖数字化战略规划、数据集成、指标管理、数据库可视化应用等各个方面的应用，助力企业数字化转型。
-   [拾光速递](https://bbs.kingbase.com.cn/forumDetail?articleId=b90ac273f11d3a852cec2a41bcd9bffb)：每月社区精选，汇总热门活动、精华文章、热门问答等核心内容，助您一键掌握最新动态与技术热点。
-   [KingbaseFlySync实践探索](https://www.kingbase.com.cn/KingbaseFlySync/)：异构数据源之间的大规模数据流转与实时同步
-   [金仓一体机建设百科](https://www.kingbase.com.cn/KXData-explorer/)：金仓数据库一体机建设百科，提供一体机相关的技术文档和实践指南。

**开源资源：**

-   [GitHub – Kingbase-docs](https://github.com/hgsandy/Kingbase-docs)：金仓数据库文档开源仓库，欢迎 Star 与贡献。
-   [Gitee – Kingbase-docs](https://gitee.com/hgsandy/kingbase-docs)：金仓数据库文档国内镜像仓库，访问更便捷。

欢迎访问以上资源，开启您的金仓数据库之旅！
