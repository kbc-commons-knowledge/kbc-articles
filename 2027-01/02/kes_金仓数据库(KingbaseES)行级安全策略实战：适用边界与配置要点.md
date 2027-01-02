# 金仓数据库(KingbaseES)行级安全策略实战：适用边界与配置要点

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/028ebe83-7485-45ee-958c-333f9119b462.png)

在多租户隔离与内部数据权限日益精细化的背景下，金仓数据库(KingbaseES)的行级安全策略（Row Level Security，RLS）提供了一种内核级的数据可见性控制方式。它不靠应用层拼接视图，也不依赖业务代码里的条件判断，而是让数据库在查询执行阶段自动判断“当前会话用户能看见哪些行”。本文围绕适用边界、内核机制、配置步骤和落地限制展开，帮助技术决策者判断 RLS 是否适合自身业务，并掌握正确的启用方式。相关机制可参考 [KingbaseES 行级安全策略](https://bbs.kingbase.com.cn/knowledge/kes/%E5%AE%89%E5%85%A8%E4%B8%8E%E6%9D%83%E9%99%90/%E8%AE%BF%E9%97%AE%E6%8E%A7%E5%88%B6/KingbaseES%E8%A1%8C%E7%BA%A7%E5%AE%89%E5%85%A8%E7%AD%96%E7%95%A5)。

## 先厘清 RLS 的适用边界

传统权限模型通常把控制点放在表或列上：授予 `SELECT`、`INSERT`、`UPDATE` 后，用户就能访问整张表或指定列。这种方式适合部门级隔离或隐藏敏感字段，却难以回答“同一张表里，不同员工只能看到哪些行”的问题。RLS 的核心是“基于上下文的数据可见性控制”：默认情况下，拥有表访问权限的用户可以看到所有行；启用 RLS 后，每一行的可见性由当前会话用户、角色属性以及策略表达式共同决定。

为便于判断适用场景，可参考下面的对照表：

| 机制类型 | 控制粒度 | 适用场景 | 典型反例（RLS 不擅长） |
| --- | --- | --- | --- |
| **表级权限** | 整个表 | 部门级数据隔离，所有用户看全部数据 | 同一部门内不同员工看不同数据 |
| **列级权限** | 特定列 | 隐藏敏感字段（如薪资、身份证） | 隐藏特定行数据（如隐藏已离职员工记录） |
| **视图过滤** | 应用层/SQL层 | 简单的数据过滤，业务逻辑简单 | 动态用户身份变化频繁，需维护大量视图 |
| **行级安全(RLS)** | **特定行** | **动态数据隔离，基于用户身份/属性** | **需要高性能批量全表操作（如 [TRUNCATE](https://bbs.kingbase.com.cn/forumDetail?articleId=5432b028eece4b413e062cd435516ffc)）** |

从对照表可以看出，RLS 更适合多租户 SaaS 应用和内部管理系统：前者按租户隔离数据，后者让员工只看到自己创建或负责的记录。如果需求是隐藏某几列，应优先考虑列级权限；如果只是静态、简单的过滤，视图可能更轻量。RLS 的价值在于动态性和策略集中管理，但边界也很明确：它不影响超级用户（除非强制启用），也不影响 `TRUNCATE`、`REFERENCES` 等全表操作。

## 内核如何完成动态过滤

在执行 `SELECT` 语句时，[金仓](https://www.kingbase.com.cn/news/details_584_102940.html)数据库的查询优化器会把安全策略的检查逻辑动态注入执行计划。应用 SQL 不需要改写，数据库会在底层将当前用户身份与策略定义中的 `USING` 子句进行比对。其实现依赖以下机制：

1. **策略定义与绑定**：通过 `CREATE POLICY` 为表定义策略，策略包含名称、适用命令（SELECT/INSERT/UPDATE/DELETE）、适用角色（TO）以及核心过滤条件（USING 或 WITH CHECK）。策略名称是针对每个表的，因此同一个策略名可以用于不同的表，只要定义适合该表即可。
2. **强制生效机制**：仅创建策略还不够，必须通过 `ALTER TABLE ... ENABLE ROW LEVEL SECURITY` 在表上启用行级安全性。默认情况下，表所有者不受策略限制；通过 `FORCE ROW LEVEL SECURITY` 可以强制表所有者也受策略约束，这在某些严格安全场景下很有用。
3. **默认否定原则**：表启用 RLS 后，如果没有匹配到适用于当前用户和命令的策略，数据库会采用“默认否定”策略，任何行都不可见、不可更新。这体现了最小权限原则：未明确允许的行为一律禁止。
4. **角色继承与成员关系**：策略可以分配给多个角色，通常的角色成员关系和继承规则同样适用。如果策略赋给 `GROUP_A`，而 `user1` 是 `GROUP_A` 的成员，那么 `user1` 也会受到该策略影响。

金仓数据库对这一机制进行了优化，可以处理复杂的多条件过滤。例如，定义策略允许用户只查看 `owner_id = CURRENT_USER` 的记录时，数据库会在执行查询时把 `CURRENT_USER` 替换为当前会话的实际用户，从而实现动态数据隔离。

## 从建表到验证的配置流程

理论清楚后，下面以 `policydemo` 表为例，按步骤完成配置。整个流程包括环境准备、启用 RLS、创建策略和验证结果。

**第一步：环境准备与表创建**

先创建测试表，并为相关用户授予 DML 权限。

```sql
-- 创建测试表
CREATE TABLE policydemo(id int, name varchar(10), partid varchar(10));

-- 赋予用户权限（假设已有 user1, user2, user3）
GRANT ALL ON policydemo TO user1;
GRANT ALL ON policydemo TO user2;
GRANT ALL ON policydemo TO user3;

-- 撤销 TRUNCATE 权限（RLS 对 TRUNCATE 无效，但建议最小化权限）
REVOKE TRUNCATE ON TABLE policydemo FROM user1;
REVOKE TRUNCATE ON TABLE policydemo FROM user2;
```

**第二步：启用行级安全性并创建策略**

这是关键步骤：必须显式启用 RLS，并创建具体的过滤策略。

```sql
-- 启用行级安全性
ALTER TABLE policydemo ENABLE ROW LEVEL SECURITY;

-- 强制表所有者也受策略约束（可选，但推荐用于严格测试）
ALTER TABLE policydemo FORCE ROW LEVEL SECURITY;

-- 创建策略：用户只能操作或查看与自己名字匹配的行
-- 注意：策略名称是 per-table 的，但定义可以复用
CREATE POLICY user_select_policy ON policydemo
    FOR SELECT
    TO user1, user2, user3
    USING (partid = CURRENT_USER);
```

**第三步：验证策略生效**

插入数据后，分别以不同用户身份查询，观察可见行是否符合策略。

```sql
-- user1 插入数据
INSERT INTO policydemo(id, name, partid) VALUES(1, 'a', 'user1');
-- user1 尝试插入 partid 为 'user2' 的数据，会失败，因为违背了策略
-- ERROR: 新行违背了表"policydemo"的行级安全策略

-- 验证查询
\c - user1
SELECT * FROM policydemo; 
-- 结果：只返回 partid = 'user1' 的行

\c - user2
SELECT * FROM policydemo;
-- 结果：返回空集，因为 user2 看不到 userid 为 'user1' 的行
```

完成上述步骤后，RLS 的效果就体现出来了：应用层无需改动，数据库内核自动完成动态过滤。在 KingbaseES 中，还可以通过 `CREATE POLICY` 命令以及图形界面的“应用行级策略”功能管理策略，批量管理多表策略时会更高效。

## 哪些业务适合启用 RLS

1. **多租户 SaaS 应用**：这是 RLS 最典型的场景。各租户数据存放在同一张表中，通过 `tenant_id` 字段区分。RLS 能保证租户 A 的用户无法查询租户 B 的数据，即使其拥有表的 `SELECT` 权限。
2. **内部业务系统**：在 CRM 或 ERP 系统中，销售只能看到自己负责的客户，经理可以看到整个团队的数据。RLS 可以依据 `CURRENT_USER` 或角色属性动态过滤，减少维护大量复杂视图的负担。
3. **合规与审计**：对需要严格数据隔离的金融或医疗数据，RLS 提供了内核级安全保障。即使应用层出现漏洞，数据库内核的策略检查仍可作为最后一道防线。

## 落地时的限制与注意事项

1. **性能影响**：RLS 会在每条查询中注入额外的过滤条件，在大数据量和高并发场景下可能带来性能开销。启用后应对关键查询做性能测试。
2. **超级用户豁免**：默认情况下，超级用户（如 `postgres`）不受 RLS 限制；如果需要严格管控，必须使用 `FORCE ROW LEVEL SECURITY`。
3. **全表操作无效**：`TRUNCATE`、`REFERENCES` 等全表操作不受 RLS 影响。如果策略设计不当，管理员仍可能通过 `TRUNCATE` 清空所有数据。
4. **策略冲突风险**：生产环境中策略之间不应冲突。如果多个策略对同一行数据给出不同的可见性定义，可能导致不可预知的结果。建议先在测试环境充分验证策略逻辑。

## 小结

行级安全策略是金仓数据库提供的一种细粒度数据访问控制机制，通过内核级策略引擎实现基于用户身份和上下文的数据动态过滤。对技术决策者来说，RLS 是多租户隔离和内部数据权限管理的有力工具，但性能开销和配置复杂性需要在架构设计阶段充分考虑。理解边界、合理配置策略，才能让它发挥应有价值。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考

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
