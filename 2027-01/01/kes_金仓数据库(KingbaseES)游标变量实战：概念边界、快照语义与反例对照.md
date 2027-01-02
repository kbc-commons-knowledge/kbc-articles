# 金仓数据库(KingbaseES)游标变量实战：概念边界、快照语义与反例对照

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/0ff6d8fa-9000-4242-b7a8-dd2add1aed49.webp)

在存储过程开发中，金仓数据库(KingbaseES)的游标变量常被用来处理“查询结构随业务条件变化”的结果集。很多开发者最初都会遇到类似困扰：如果按不同条件组合生成结果，是否要为每一种组合都定义一个显式游标？如果要在子程序之间传递结果集，普通显式游标又显得力不从心。问题往往不在语法本身，而在于对游标变量的动态绑定、类型约束和资源生命周期缺乏清晰认识。

游标变量并非没有边界的万能工具。过度依赖可能带来资源占用，混淆弱类型和强类型则容易把错误推迟到运行时。下面结合 [金仓](https://www.kingbase.com.cn/news/details_584_102940.html)数据库（KingbaseES）的实战视角，梳理游标变量的概念边界，并用反例对照说明常见误区。

## 一、概念边界：游标变量与显式游标的区别

显式游标在声明时就已经绑定 SQL 查询，查询内容基本固定，类似一张预先印好的车票；游标变量则保存的是指向结果集的引用，可以在 `OPEN ... FOR` 时动态指定查询。这种动态性让它在报表、动态过滤和 ETL 逻辑中很有价值，但也意味着开发者必须自己承担更多类型和资源管理责任。

在 [KingbaseES](https://www.kingbase.com.cn/product/details_726_371139.html) V9 中，游标变量通常声明为 `SYS_REFCURSOR`，也可以使用自定义的 `REF CURSOR` 类型。理解它，需要抓住三条边界。

### 1. 动态绑定与静态声明

显式游标是静态的：声明时就确定了查询。游标变量是动态的：必须在 `OPEN ... FOR` 语句中绑定查询。也就是说，游标变量提供的是“打开时决定查什么”的能力，而不是让一个已经打开的结果集自动跟随变量变化。

### 2. 弱游标与强游标

- **弱游标（Weak Cursor）**：例如 `SYS_REFCURSOR`，不指定返回类型。它可以关联不同结构的查询，灵活度高，但编译器无法检查返回列与接收变量是否匹配，错误可能在运行时才暴露。
- **强游标（Strong Cursor）**：定义时通过 `RETURN` 指定类型。它只能关联返回特定结构（如特定表行类型）的查询。编译器会做类型兼容性检查，安全性更高，但灵活性受限。

### 3. 作用域与生命周期

游标变量本身是局部变量，生命周期取决于声明它的存储程序块。程序块结束后，游标变量这个引用会失效，但它所指向的服务器端游标资源如果未被显式 `CLOSE`，仍可能造成资源占用。因此，**“谁打开，谁关闭”**是使用游标变量时必须遵守的规则。

在 KingbaseES 中，游标变量不能直接作为函数返回值返回给客户端（除非通过特定的输出参数或临时表机制）。它主要服务于[存储过程](https://bbs.kingbase.com.cn/forumDetail?articleId=a2b98069208b33a8fd63d680d05b7e03)内部的结果集流转，或者在子程序之间传递结果集引用。

## 二、快照语义：OPEN 时刻结果集已经确定

游标变量还有一个容易被忽略的行为：**结果集在 `OPEN` 时即已确定**。不少开发者会以为，打开游标变量后再修改查询中引用的变量，后续 `FETCH` 会读取最新值；实际情况并非如此。

### 反例：变量绑定不会自动刷新结果集

假设查询为 `SELECT score + num FROM stu_temp`，其中 `num` 是局部变量。常见错误认知是：在循环中不断修改 `num`，希望每次 `FETCH` 都得到 `score + 当前num`。但在执行 `OPEN cv FOR SELECT ...` 时，KingbaseES 会解析查询并捕获当时的变量值，生成固定的结果集快照。后续对 `num` 的修改不会影响已经打开的游标变量 `cv`。

从内核执行角度看，`OPEN FOR` 会触发查询计划生成和执行，并在内存中构建临时结果集结构。查询中引用的变量在 `OPEN` 瞬间被固化到执行计划中。如果业务确实需要根据变量变化调整结果集，就必须在循环内部重新 `OPEN cv FOR ...`。

下面的示例展示了变量修改后结果集不变的情况：

```sql
DECLARE
  score           student.score%TYPE;
  score_add_num   student.score%TYPE;
  num             INTEGER := 5;
  cv              SYS_REFCURSOR;
BEGIN
  -- 打开游标变量，此时 num=5 被固化
  OPEN cv FOR
    SELECT score, score + num
    FROM stu_temp
    WHERE id > 1000;

  LOOP
    FETCH cv INTO score, score_add_num;
    EXIT WHEN cv%NOTFOUND;

    -- 注意：尽管下面修改了 num，但结果集不会变
    RAISE NOTICE 'num = %, score = %, score_add_num = %', num, score, score_add_num;
    num := num + 1; 
  END LOOP;

  CLOSE cv;
END;
```

在这段代码中，`score_add_num` 始终等于 `score + 5`，即使 `num` 在循环中递增。若希望每次读取都反映新的 `num`，只能调整代码结构，例如在循环中重新打开游标：

```sql
  LOOP
    -- 动态重新打开，捕获最新的 num 值
    OPEN cv FOR
      SELECT score, score + num
      FROM stu_temp
      WHERE id > 1000;

    FETCH cv INTO score, score_add_num;
    EXIT WHEN cv%NOTFOUND;

    -- 处理数据
    num := num + 1;
    CLOSE cv; -- 每次循环关闭并重新打开，成本高但结果正确
  END LOOP;
```

这种“重新打开”策略在高并发或高频循环中会带来额外的 I/O 和 CPU 开销。因此，在决定是否使用游标变量之前，应先判断业务是否真的需要动态查询；如果结果集结构本可一次性确定，就不必为了动态性付出重复解析和执行的代价。

## 三、在金仓KES中安全使用游标变量

在实际项目中，游标变量常用于报表生成、动态数据过滤和复杂 ETL 逻辑。结合 KingbaseES V9 的使用场景，可以遵循以下实践。

### 1. 类型选择：优先强类型，慎用弱类型

- **返回结构固定时优先使用强游标**：例如定义 `TYPE strong_cursor IS REF CURSOR RETURN table_name%ROWTYPE;`，让编译器帮助检查类型错误，减少运行时崩溃。
- **仅在查询结构完全动态时使用弱游标**：例如用户自定义列选择等场景可以使用 `SYS_REFCURSOR`。此时必须在 `FETCH` 前严格核对返回列的数量和类型，确保与接收变量一致。

### 2. 资源管理：每次 OPEN 都要有对应的 CLOSE

游标变量本身是指针，但其指向的服务端游标资源受限制。KingbaseES 支持的最大并发游标数有限，因此不能依赖垃圾回收来释放。

操作上应做到：

- 每次 `OPEN` 后，确保在逻辑分支的每一个出口都执行 `CLOSE`，包括异常处理路径。
- 使用 `BEGIN...EXCEPTION...END` 块包裹游标操作，保证异常发生时游标资源能够被释放。

### 3. 子程序之间传递结果集引用

游标变量的一个高级用法是在子程序之间传递结果集引用，从而把“取数逻辑”和“消费逻辑”解耦。

示例：在存储过程中传递游标变量。

```sql
-- 定义子过程
CREATE OR REPLACE PROCEDURE fetch_data(p_cv OUT SYS_REFCURSOR)
LANGUAGE plpgsql AS BEGIN OPEN p_cv FOR SELECT id, name FROM employees WHERE dept_id = 10; END;;

-- 主过程调用
CREATE OR REPLACE PROCEDURE main_proc()
LANGUAGE plpgsql AS DECLARE emp_cv SYS_REFCURSOR; emp_id INT; emp_name TEXT; BEGIN -- 调用子过程打开游标 CALL fetch_data(emp_cv); -- 在主过程中遍历结果集 LOOP FETCH emp_cv INTO emp_id, emp_name; EXIT WHEN emp_cv%NOTFOUND; RAISE NOTICE 'ID: %, Name: %', emp_id, emp_name; END LOOP; CLOSE emp_cv; END;;
```

这种模式提升了代码复用性，但调用方仍需对游标变量的关闭负责，避免在子程序边界处遗漏资源释放。

## 四、概念边界与反例对照

为便于快速核对，下表汇总了游标变量使用中的常见误区与对应实践。

| 维度 | 常见误区/反例 | 正确实践/金仓KES行为 |
| --- | --- | --- |
| **变量动态性** | 认为 `OPEN` 后修改变量会影响结果集 | **结果集快照**：`OPEN` 时变量值被固化，后续修改无效，需要重新 `OPEN` |
| **类型兼容性** | 弱游标可以随意 `FETCH` 任意结构 | **强类型检查**：弱游标需手动保证列匹配；强游标在编译期检查，更安全 |
| **资源释放** | 依赖垃圾回收自动关闭游标 | **显式关闭**：必须手动 `CLOSE`，否则占用服务端游标资源 |
| **参数传递** | 将游标变量作为函数返回值直接返回 | **子程序参数**：通过 `INOUT` 或 `OUT` 参数在过程间传递引用 |
| **性能开销** | 在高频循环中频繁 `OPEN/CLOSE` | **批量处理**：尽量一次性 `OPEN` 大结果集，避免反复解析执行计划 |

## 结语

游标变量是 KingbaseES 中处理动态结果集的有力工具，但它的快照语义、强弱类型差异和资源生命周期要求开发者具备更严谨的编程习惯。先明确概念边界，再选择合适类型，并严格管理关闭动作，才能避免“看似能跑、实则埋雷”的问题。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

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
