# 金仓数据库(KingbaseES)容器安全策略：行级安全边界与排查路径

在金仓数据库(KingbaseES)的容器化部署中，业务遇到高权限用户被拦截，或 KEMCC 纳管实例时提示“连接失败”“实例无法识别”，问题未必来自网络。很多时候，这是数据库内核中的行级安全策略（Row Level Security，RLS）在按会话上下文过滤数据。下面围绕这类容器安全策略，梳理它和容器网络隔离的区别、受控对象以及排查路径。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/229725ec-c15d-44e8-961f-ebbf93238e2f.webp)

## 概念边界：RLS 管什么，不管什么

行级安全策略是[KingbaseES](https://docs.kingbase.com.cn/cn/KES-V9R1C10/administration/troubleshooting/%E6%95%B0%E6%8D%AE%E5%AE%89%E5%85%A8)提供的细粒度访问控制机制，相关概念可参考[行级安全策略](https://bbs.kingbase.com.cn/knowledge/kes/%E5%AE%89%E5%85%A8%E4%B8%8E%E6%9D%83%E9%99%90/%E8%AE%BF%E9%97%AE%E6%8E%A7%E5%88%B6/KingbaseES%E8%A1%8C%E7%BA%A7%E5%AE%89%E5%85%A8%E7%AD%96%E7%95%A5)。它和按用户、角色授予的表级权限不同：RLS 可以依据当前登录用户、会话属性或数据内容，动态判断某一行是否可见、是否允许写入。

这里的“容器安全”落在数据库逻辑层面的数据隔离，不是 Docker 或 Kubernetes 层面的网络容器隔离。RLS 运行在数据库内核中，通过 `ENABLE ROW LEVEL SECURITY` 开启。

- **适用范围**：保护敏感数据不被未授权用户查看或篡改，即便对方是数据库合法用户。
- **不适用场景**：不能替代操作系统的文件权限，也不能阻止用户登录数据库；它约束的是登录之后能看到哪些行。

可以这样类比：数据库表像一栋公寓，传统权限是门禁卡，有卡就能进楼；RLS 更像楼层分配系统，即使进了楼，也只能进入分配给你的楼层，其他楼层的门（行）对你不可见。

在 KingbaseES V9 中，策略通过 `CREATE POLICY` 定义。策略名是表级对象，同一个策略名在不同表中可以有不同的定义；除非特别指定，新创建的策略默认适用于所有命令和角色。

## 受控对象：表所有者与普通用户的差异

理解 RLS 的关键，是区分表所有者和普通用户。KES 中，表所有者默认不受 RLS 限制，除非显式启用 `FORCE ROW LEVEL SECURITY`。

| 角色/用户 | 行为 | 是否受 RLS 限制 | 原因分析 |
| --- | --- | --- | --- |
| 表所有者 | 查询/插入/更新 | **否**（默认） | 所有者拥有最高权限，绕过 RLS。 |
| 表所有者 | 查询/插入/更新 | **是**（若启用 FORCE） | 管理员强制所有者也受策略约束，用于审计或合规。 |
| 普通用户 (GRANT 授权) | 查询/插入/更新 | **是** | 必须满足策略定义的条件（如 `partid = current_user`）。 |
| 未授权用户 | 任何操作 | **是** | 即使没有 RLS，也会因缺乏 `GRANT` 权限被拒。 |

从执行机制看，在表上执行 `ALTER TABLE policydemo ENABLE ROW LEVEL SECURITY;` 后，数据库会在每次 DML（增删改查）时动态评估策略函数。以实验数据为例：

1. 用户 `user1` 插入 `partid='user1'` 的行，成功。
2. 用户 `user1` 尝试插入 `partid='user2'` 的行，报错：“新行违背了表’policydemo’的行级安全策略”。
3. 用户 `user1` 查询表，只能看到 `partid='user1'` 的行，其他行不可见。

这正是 RLS 的核心：**数据可见性与操作权限的动态绑定**。它不是静态白名单，而是基于当前会话上下文的实时过滤。

## 排查路径：从现象定位根因

遇到“策略不生效”或“权限被拒”时，可以按以下步骤排查。这套方法不仅适用于 RLS，也可用于其他安全策略问题。

**第一步：确认策略是否启用**

策略创建后未生效是常见情况。执行 `\d policydemo` 或查询系统目录，确认 `enablerowsecurity` 为 `on`。如果希望表所有者也受控，必须执行 `ALTER TABLE ... FORCE ROW LEVEL SECURITY;`。

**第二步：验证策略定义逻辑**

检查 `CREATE POLICY` 中的 `USING` 和 `WITH CHECK` 条件是否覆盖必要字段。常见错误包括条件中使用了不存在的列，或函数名拼写错误。可以用 `EXPLAIN` 查看执行计划，确认查询是否触发过滤节点。

**第三步：检查用户权限交集**

RLS 是权限的“与”逻辑。用户必须同时拥有：

1. 表的 `SELECT/INSERT/UPDATE/DELETE` 权限（通过 `GRANT` 赋予）。
2. 满足 RLS 策略定义的动态条件。

如果 `GRANT ALL ON policydemo TO user2;` 已执行，但操作仍失败，请回到第二步检查策略逻辑。

**第四步：利用 KEMCC 进行辅助监控**

企业级运维中手动排查效率较低，可以结合 **Kingbase KEMCC（企业级统一管控平台）** 进行监控。当数据库实例无法纳管时，KEMCC 可能提示“连接失败”。这通常不是 RLS 问题，而是 KMA（Agent）与 KMS（Server）通信问题，或数据库用户权限不足。此时检查 KMA 日志 `/opt/KEMCC/agent/logs/kma.log`，并确认 `GRANT CONNECT, RESOURCE TO kemcc;` 是否执行。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考

## 落地实践：策略配置与权限最小化

实际项目中，RLS 常用于多租户数据隔离或敏感信息保护。以金仓 KingbaseES V9 为例，可以按以下方式落地。

**1. 定义细粒度策略**

```sql
-- 创建策略：仅允许用户访问自己的数据
CREATE POLICY user_policy ON policydemo
    USING (partid = current_user);
```

**2. 启用并强制**

```sql
ALTER TABLE policydemo ENABLE ROW LEVEL SECURITY;
-- 可选：强制表所有者也受约束（合规要求）
ALTER TABLE policydemo FORCE ROW LEVEL SECURITY;
```

**3. 权限最小化**

不要直接使用 `GRANT ALL`，应明确授予所需权限：

```sql
GRANT SELECT, INSERT, UPDATE, DELETE ON policydemo TO user1;
```

**4. 审计与追溯**

结合 KES 的[安全审计](https://bbs.kingbase.com.cn/forumDetail?articleId=26578eff6e6b7e2831c006072f59f83c)功能，记录所有 RLS 触发的拒绝操作。这符合等保三级对“数据访问控制”和“安全审计”的要求。

## 结语

行级安全策略是 KingbaseES 提供的高级数据保护能力，通过动态过滤实现细粒度访问控制。排查问题时，请牢记：先确认启用状态，再检查策略逻辑，最后验证用户权限交集。

* * *

**💡 更多资源推荐**

如果想进一步了解金仓数据库（KingbaseES）及其行业实践，以下官方资源可以帮助快速上手、开发与运维：

- [金仓社区](https://bbs.kingbase.com.cn/)：技术交流、问题答疑、经验分享的一站式互动平台，与DBA和开发者同行共进。
- [金仓解决方案](https://www.kingbase.com.cn/solution/details_522_491.html)：一站式全栈数据库迁移与云化解决方案，兼容多源异构数据平滑迁移，保障业务高可用、实时集成与持续高性能。
- [金仓案例](https://www.kingbase.com.cn/category/case.html)：真实用户场景与落地成果，展现金仓数据库在高可用、高性能、信创适配等方面的卓越能力。
- [金仓文档](https://docs.kingbase.com.cn/)：权威、详尽的产品手册与技术指南，涵盖安装部署、开发编程、运维管理等全生命周期内容。
- [金仓知识库](https://bbs.kingbase.com.cn/knowledge)：结构化知识图谱与常见问题解答，快速定位技术要点。
- [用户实践](https://bbs.kingbase.com.cn/blog)：汇聚用户真实心得与实践智慧，让你的数据库之旅有迹可循。
- [免费在线体验](https://kesonline.kingbase.com.cn/)：无需安装，即开即用，快速感受KingbaseES核心功能。
- [免费下载](https://www.kingbase.com.cn/download.html)：获取最新版安装包、驱动、工具及补丁，支持多平台与国产芯片环境。
- [数字化建设百科](https://www.kingbase.com.cn/explore/)：涵盖数字化战略规划、数据集成、指标管理、数据库可视化应用等各个方面的应用，助力企业数字化转型。
- [拾光速递](https://bbs.kingbase.com.cn/forumDetail?articleId=b90ac273f11d3a852cec2a41bcd9bffb)：每月社区精选，汇总热门活动、精华文章、热门问答等核心内容，助你一键掌握最新动态与技术热点。
- [KingbaseFlySync实践探索](https://www.kingbase.com.cn/KingbaseFlySync/)：异构数据源之间的大规模数据流转与实时同步
- [金仓一体机建设百科](https://www.kingbase.com.cn/KXData-explorer/)：金仓数据库一体机建设百科，提供一体机相关的技术文档和实践指南。

**开源资源：**

- [GitHub – Kingbase-docs](https://github.com/hgsandy/Kingbase-docs)：金仓数据库文档开源仓库，欢迎 Star 与贡献。
- [Gitee – Kingbase-docs](https://gitee.com/hgsandy/kingbase-docs)：金仓数据库文档国内镜像仓库，访问更便捷。

欢迎访问以上资源，开启您的金仓数据库之旅！
