# 金仓数据库(KingbaseES) ROWNUM 伪列机制与分页写法辨析

在金仓数据库(KingbaseES)中编写分页查询时，不少开发者会遇到两个典型现象：给查询加上 `ORDER BY` 后，原本用于截取前 10 条的 `ROWNUM < 10` 似乎不再按预期生效；而尝试用 `ROWNUM > 1` 过滤数据时，结果集又为空。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/ab1f1514-e753-460e-ba74-4aa0ce4bec0a.webp)

这不是数据库的 Bug，而是 `ROWNUM` 伪列“即时生成”机制造成的。很多从 Oracle 迁移到金仓数据库的开发人员，因为误解这一机制而写出低效甚至逻辑错误的分页 SQL。要构建稳定高效的数据访问层，先要理解 `ROWNUM` 的本质。关于 [KingbaseES](https://bbs.kingbase.com.cn/knowledge/kes/SQL%E5%92%8C%E6%95%B0%E6%8D%AE%E5%AF%B9%E8%B1%A1/%E6%95%B0%E6%8D%AE%E5%BA%93%E5%AF%B9%E8%B1%A1/KingbaseES%E7%9A%84%E4%B8%B4%E6%97%B6%E8%A1%A8) 中临时表等数据库对象的使用，知识库中也有对应说明。

## 概念边界：伪列是查询期编号，不是存储列

要准确使用 `ROWNUM`，先要打破一个直觉误区：它不是表中真实存在的一列，而是一个“伪列”（Pseudo-column）。

伪列的行为与普通列相似，但它的值并不与表数据一起存储。用户可以在 `SELECT` 中选择伪列，却不能像更新普通列那样去 `UPDATE` 或 `INSERT` `ROWNUM` 的值。

更关键的区别在于，伪列与不带参数的函数十分相似，但无参函数的返回结果对结果集中的每条记录通常固定不变，而伪列对同一记录集在不同查询条件下可能返回不同结果。`ROWNUM` 返回一个数值，表示该条记录在 KingbaseES 从表取得或连接产生时的顺序：第一条被选择记录的 `ROWNUM` 为 1，第二条为 2，以此类推。

可以把它理解为数据库引擎扫描数据时给每行贴上的“临时标签”。这个标签不是数据落盘时生成的，而是在查询执行过程中随着数据行“浮现”动态分配。正是这种动态性，决定了 `ROWNUM` 的使用必须遵循严格的时序逻辑。

## 反例剖析：ROWNUM > 1 为什么总返回空集

这是 `ROWNUM` 最经典的陷阱。执行如下查询：

```sql
SELECT * FROM student WHERE rownum > 1;
```

结果返回空集。原因在于 `ROWNUM` 的分配“懒惰”且“即时”：

1. 数据库开始扫描第一行。
2. 此时 `ROWNUM` 被赋予 1。
3. 查询引擎检查条件 `1 > 1`，结果为 False。
4. 该行被丢弃。
5. 数据库继续扫描下一行，将其视为新的“第一行”。
6. `ROWNUM` 再次被赋予 1。
7. 条件 `1 > 1` 依然为 False。

因此，上面的查询没有任何结果返回。测试 `ROWNUM` 的值大于任何一个正数，返回结果都是 false。

这一机制对分页场景影响深远。如果直接用 `ROWNUM` 做范围过滤，必须把它放到外层查询，或通过子查询先分配编号，再在外层过滤。以金仓数据库为例，其 `ROWNUM` 实现方案严格遵循 Oracle 的语义标准。在 KingbaseES 中，`ROWNUM` 的生成时机与执行计划紧密耦合。如果查询涉及排序（`ORDER BY`），`ROWNUM` 的分配会在排序操作之后进行，这直接改变数据的“可见顺序”。理解这一点，是避免“分页错乱”和“性能回退”的关键。许多开发人员误以为 `ROWNUM` 是静态属性，从而在复杂查询中遇到不可预知的行为。

## 分页场景拆解：无序截断与排序后截断

实际项目中，`ROWNUM` 最核心的应用是“TOP-N”报表，即获取前 N 条记录。排序的存在让这里出现两个容易混淆的变体。

### 场景一：无序分页（简单限制）

如果只需要获取任意前 N 条记录，不要求特定顺序：

```sql
SELECT name FROM student WHERE rownum < 5;
```

这会返回物理存储顺序上的前 4 条记录。写法简单、高效，但结果不可预测。

### 场景二：有序分页（标准分页）

如果需要获取“学号最小的前 4 名学生”，直接写 `ORDER BY sno WHERE rownum < 5` 是错误的。查询语句中若使用 `ORDER BY` 排序，结果会被 `ORDER BY` 重新排列；最终结果将根据 KingbaseES 访问记录的顺序不同而改变。

正确做法是把 `ORDER BY` 嵌入子查询，并把 `ROWNUM` 条件放在上层查询中，强制 `ROWNUM` 条件在结果集排序后被应用。例如，下面的例子会返回四个最小的学号：

```sql
SELECT * FROM (
    SELECT * FROM student ORDER BY sno
) WHERE rownum < 5;
```

在上面的例子中，`ROWNUM` 的值属于上层 `SELECT` 语句，也就是说它们是在子查询对学号排序后生成的。这是实现标准分页的常见正确路径之一。

以 KingbaseES 的架构实现为例，查询优化器处理此类嵌套查询时，会先执行子查询的排序操作，生成有序结果集，再由外层查询应用 `ROWNUM` 过滤。这种“先排序、后编号”的机制，确保了分页结果的确定性和正确性。

## 对照表：常见误用与正确路径

**小规模验证 · 概念边界与反例对照表**

| 场景 | 错误写法 | 正确写法 | 原理辨析 |
| --- | --- | --- | --- |
| **获取前 N 条** | `SELECT * FROM t WHERE rownum < N ORDER BY col` | `SELECT * FROM (SELECT * FROM t ORDER BY col) WHERE rownum < N` | `ROWNUM` 在排序后分配，内层排序外层过滤 |
| **过滤大于 N** | `SELECT * FROM t WHERE rownum > N` | 无法直接实现，需借助子查询或 `OFFSET` | `ROWNUM` 从 1 开始递增，`1 > N` 恒假 |
| **唯一行标识** | `UPDATE t SET col = 1 WHERE rownum = 5` | 不支持修改伪列 | `ROWNUM` 非存储列，不可写 |
| **分页跳过** | `SELECT * FROM t WHERE rownum BETWEEN 10 AND 20` | 需嵌套子查询或改用 `OFFSET/FETCH` | `ROWNUM` 是连续分配的，不能跳跃过滤 |

## 在 KingbaseES 中的实践建议

在 KingbaseES 中，可以通过以下实践来确保 `ROWNUM` 的高效与正确。

### 1. 控制 ROWNUM 引发的全表扫描风险

熟悉 Oracle 的 DBA 对 `rownum` 伪列并不陌生。不恰当地使用 `rownum` 容易导致性能问题，包括影响子查询提升、索引使用、无法使用并行等。在 KingbaseES 中，不恰当使用也可能导致类似性能问题。

例如，如果在 `WHERE` 子句中直接用 `ROWNUM` 做复杂过滤，可能阻碍优化器选择高效的索引扫描路径，导致[全表扫描](https://bbs.kingbase.com.cn/knowledge/kes/%E6%80%A7%E8%83%BD%E8%AF%8A%E6%96%AD%E5%92%8C%E4%BC%98%E5%8C%96/SQL%E4%BC%98%E5%8C%96/%E8%AF%AD%E5%8F%A5%E4%BC%98%E5%8C%96/Rownum%E4%BC%AA%E5%88%97%E5%BC%95%E5%8F%91%E7%9A%84%E5%85%A8%E8%A1%A8%E6%89%AB%E6%8F%8F%E9%97%AE%E9%A2%98)。

### 2. 用 ROWNUM 优化嵌套循环连接

`ROWNUM` 条件用于限制返回结果集数据量。对于两表连接场景，如果没有 `rownum` 限制，则需要对两张表进行完整关联，返回所有行。

是否有 `ROWNUM`，对 `merge join` 影响不大（`hash join` 则视 `hash table` 的大小而定），而对采用 `nest loop` 的场景影响非常大。

如果 `rownum` 能与 `nest loop` 或索引相结合，可以有效提升 SQL 效率。在 KingbaseES 中，可以显式引导优化器使用 `NESTED LOOP` 连接，并通过 `ROWNUM` 限制驱动表的返回行数，从而大幅减少连接操作的次数。

### 3. 兼容性与迁移注意事项

`ROWNUM` 伪列是为了兼容 Oracle 数据库而添加的。这意味着从 Oracle 迁移至 KingbaseES 的过程中，涉及 `ROWNUM` 的分页逻辑通常无需修改代码，即可保持行为一致。

金仓数据库通过兼容 Oracle 模式，确保 `ROWNUM` 的语义与 Oracle 高度一致，为“去 O”迁移提供了便利，开发者无需重写复杂的数据访问层逻辑。

## 小结

`ROWNUM` 是一个动态生成的顺序编号，其分配时机紧随数据行的“浮现”。在分页场景中，务必遵循“先排序、后过滤”的原则，即通过子查询实现 `ORDER BY` 与 `ROWNUM` 的正确结合。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。

---

**💡 更多资源推荐**

如果您希望更深入地了解金仓数据库（KingbaseES）及其在各行业的应用实践，我们整理了以下官方资源，助您快速上手、高效开发与运维：

-   [金仓社区](https://bbs.kingbase.com.cn/)：技术交流、问题答疑、经验分享的一站式互动平台，与 DBA 和开发者同行共进。
-   [金仓解决方案](https://www.kingbase.com.cn/solution/details_522_491.html)：一站式全栈数据库迁移与云化解决方案，兼容多源异构数据平滑迁移，保障业务高可用、实时集成与持续高性能。
-   [金仓案例](https://www.kingbase.com.cn/category/case.html)：真实用户场景与落地成果，展现金仓数据库在高可用、高性能、信创适配等方面的卓越能力。
-   [金仓文档](https://docs.kingbase.com.cn/)：权威、详尽的产品手册与技术指南，涵盖安装部署、开发编程、运维管理等全生命周期内容。
-   [金仓知识库](https://bbs.kingbase.com.cn/knowledge)：结构化知识图谱与常见问题解答，快速定位技术要点。
-   [用户实践](https://bbs.kingbase.com.cn/blog)：汇聚用户真实心得与实践智慧，让你的数据库之旅有迹可循。
-   [免费在线体验](https://kesonline.kingbase.com.cn/)：无需安装，即开即用，快速感受 KingbaseES 核心功能。
-   [免费下载](https://www.kingbase.com.cn/download.html)：获取最新版安装包、驱动、工具及补丁，支持多平台与国产芯片环境。
-   [数字化建设百科](https://www.kingbase.com.cn/explore/)：涵盖数字化战略规划、数据集成、指标管理、数据库可视化应用等各个方面的应用，助力企业数字化转型。
-   [拾光速递](https://bbs.kingbase.com.cn/forumDetail?articleId=b90ac273f11d3a852cec2a41bcd9bffb)：每月社区精选，汇总热门活动、精华文章、热门问答等核心内容，助您一键掌握最新动态与技术热点。
-   [KingbaseFlySync实践探索](https://www.kingbase.com.cn/KingbaseFlySync/)：异构数据源之间的大规模数据流转与实时同步。
-   [金仓一体机建设百科](https://www.kingbase.com.cn/KXData-explorer/)：金仓数据库一体机建设百科，提供一体机相关的技术文档和实践指南。

**开源资源：**

-   [GitHub – Kingbase-docs](https://github.com/hgsandy/Kingbase-docs)：金仓数据库文档开源仓库，欢迎 Star 与贡献。
-   [Gitee – Kingbase-docs](https://gitee.com/hgsandy/kingbase-docs)：金仓数据库文档国内镜像仓库，访问更便捷。

欢迎访问以上资源，开启您的金仓数据库之旅！
