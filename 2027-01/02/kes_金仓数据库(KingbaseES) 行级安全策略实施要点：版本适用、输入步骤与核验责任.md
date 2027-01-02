# 金仓数据库(KingbaseES) 行级安全策略实施要点：版本适用、输入步骤与核验责任

在多租户应用与敏感数据保护场景中，金仓数据库(KingbaseES) 的行级安全策略（Row Level Security, RLS）提供了一种内核级的数据隔离手段。相比传统的表级授权方式，RLS 能把“哪些行对哪些用户可见、可改”的规则直接放到数据库内核执行，减少应用层反复过滤带来的复杂度与性能损耗。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/70866590-5fc7-4148-b96d-9f8a3252c3bc.png)

对于数据库管理员和开发工程师来说，核心问题在于：不同用户登录同一数据库后，如何确保他们只能访问属于自己的数据。`GRANT SELECT` 这类表级权限通常允许访问整张表，粒度偏粗；若把过滤逻辑全部放在应用层，又会增加实现负担。RLS 的价值，正是把这一层隔离规则下沉到数据库内核。

本文从开发与运维实施的角度，梳理金仓数据库(KingbaseES) 中 RLS 的输入步骤、版本适用条件以及后续核验责任，并结合具体示例说明如何让业务访问规则在内核层得到执行。

## RLS 的定位与运行边界

[行级安全策略](https://bbs.kingbase.com.cn/knowledge/kes/%E5%AE%89%E5%85%A8%E4%B8%8E%E6%9D%83%E9%99%90/%E8%AE%BF%E9%97%AE%E6%8E%A7%E5%88%B6/KingbaseES%E8%A1%8C%E7%BA%A7%E5%AE%89%E5%85%A8%E7%AD%96%E7%95%A5)可以理解为表权限的一种扩展机制。默认状态下，表上没有安全策略限制，用户依据自身持有的表权限（例如 SELECT、INSERT）操作数据；对于查询或更新而言，表中的所有行处于同等可见状态。

一旦在表上启用了行安全性，所有针对该表的操作都必须得到某条行安全性策略的允许。若表已启用行级安全，但没有适用的策略存在，系统会按“默认否定”处理，结果是任何行都既不可见也不可更新。

策略可以按命令类型（SELECT、INSERT、UPDATE、DELETE）、角色，或二者组合来定义。一条策略可以作用于 ALL 命令，也可以只针对某几种命令；同一个策略可以分配给多个角色，通常的角色成员关系和继承规则同样适用。

需要特别明确的是：**表的所有者**、**超级用户（SUPERUSER）**以及具有 **BYPASSRLS** 属性的角色不受行级安全性限制；同时，只有表的所有者才具备启用/禁用行级安全性、为表添加策略的权限。

RLS 将数据隔离逻辑放在数据库内核中执行，避免应用层频繁做全表扫描过滤，从而兼顾访问安全与执行效率。在金仓数据库(KingbaseES) 中，策略元数据通过系统视图 `sys_policy` 进行存储和管理，便于统一执行与审计追踪。

## 版本适用范围对照

在落地行级安全策略之前，先确认版本适用范围和关键差异，能够避免实施过程中出现预期外的行为。不同版本的 KES 数据库在策略语法、系统视图以及默认行为方面可能存在细微差别。下表对 RLS 相关功能在金仓数据库(KingbaseES) 中的适用情况做了归纳。

| 功能特性 | 适用版本范围 | 关键说明 |
| --- | --- | --- |
| 基本行级安全启用 | KingbaseES V8 及以上 | 通过 `ALTER TABLE ... ENABLE ROW LEVEL SECURITY` 启用 |
| 强制表所有者生效 | KingbaseES V8 及以上 | 需显式使用 `FORCE ROW LEVEL SECURITY` 子句 |
| 策略系统视图 | KingbaseES V8 及以上 | 使用 `sys_policy` 视图查看策略详情 |
| 超级用户豁免 | 全版本通用 | SUPERUSER 默认不受 RLS 限制 |
| TRUNCATE 操作豁免 | 全版本通用 | RLS 策略对全表 TRUNCATE 操作无效 |

*表1：KES 行级安全策略版本适用范围对照*

从表中可以看到，**基本行级安全启用**能力在 [KingbaseES](https://docs.kingbase.com.cn/cn/KES-V9R1C10/safe/database-security-threats) V8 及以上版本中已经支持。无论是维护既有系统，还是规划新应用，都可以把这一内核能力纳入数据隔离方案。

这里有一个容易遗漏的要点：**表的所有者默认不受 RLS 限制**。如果希望表所有者（通常是建表管理员或应用超级账号）同样受到策略约束，必须显式执行 `ALTER TABLE ... FORCE ROW LEVEL SECURITY`。这一行为在支持 RLS 的版本中保持一致，建议把该步骤纳入初始化脚本，防止形成安全盲区。

另外，**策略系统视图** `sys_policy` 保存了表的行级安全性策略信息，包括策略适用的命令种类、适用角色、安全屏障条件表达式等关键元数据。当策略未按预期生效或需要进行审计时，查询该视图是标准的核验方式。

## 从建表到验证：三步输入流程

明确概念和版本范围后，进入具体实施环节。下面以 KES 数据库为例，按“输入准备—策略启用—结果核验”三个阶段，演示建表、启用 RLS、配置策略并进行操作验证的过程。

**第一步：准备测试数据与表结构**

先创建演示表 `policydemo`，并为不同用户授予访问权限。

```sql
-- 创建测试表
CREATE TABLE policydemo(id int, name varchar(10), partid varchar(10));

-- 赋予 user1, user2, user3 对该表的 DML 操作权限
GRANT ALL ON policydemo TO user1;
GRANT ALL ON policydemo TO user2;
GRANT ALL ON user3;

-- 撤销 TRUNCATE 权限，增强安全性
REVOKE TRUNCATE ON TABLE policydemo FROM user1;
REVOKE TRUNCATE ON TABLE policydemo FROM user2;
REVOKE TRUNCATE ON TABLE policydemo FROM user3;
```

**第二步：启用行级安全策略**

随后在表上开启行级安全性，并强制表所有者同样受策略约束。

```sql
-- 开启表的安全策略
ALTER TABLE policydemo ENABLE ROW LEVEL SECURITY;

-- 强制表所有者安全策略生效
ALTER TABLE policydemo FORCE ROW LEVEL SECURITY;
```

**第三步：配置策略与数据插入验证**

假设策略规则为：`user1` 只能插入 `partid` 为 ‘user1’ 的行，`user2` 只能插入 `partid` 为 ‘user2’ 的行，其余用户依此类推。

```sql
-- user1 登录数据库
SELECT current_user; -- 输出: user1

-- 尝试插入不匹配的数据
INSERT INTO policydemo(id, name, partid) VALUES(1, 'a', 'user2');
-- 错误: 新行违背了表"policydemo"的行级安全策略

-- 尝试插入匹配的数据
INSERT INTO policydemo(id, name, partid) VALUES(1, 'a', 'user1');
-- 输出: INSERT 0 1 (成功)
```

上述过程体现了 RLS 的内核拦截机制：当 `user1` 尝试插入 `partid='user2'` 的数据时，数据库内核会直接拒绝并报错，从而保证数据归属的一致性。

## 核验责任与边界条件

启用 RLS 之后，开发工程师和 DBA 仍需承担明确的核验责任。除了确认策略生效，还要理解其边界条件，避免误用。

**1. 核验策略生效性**

可以分别登录不同用户账号，尝试插入和查询数据，确认用户只能看到并操作自身权限范围内的行。例如，`user1` 插入 `partid='user1'` 成功，插入其他 `partid` 失败；查询时也只能看到 `partid='user1'` 的行。

**2. 理解豁免规则**

RLS 并非覆盖所有场景，以下豁免情况需要在需求设计阶段纳入考虑：

-   **超级用户豁免**：`SUPERUSER`（如 `postgres`）不受 RLS 限制，可以查看和修改所有行。这便于数据库维护，但在极高安全要求的场景中应谨慎使用超级账号。
-   **表所有者豁免**：默认情况下，表的所有者不受 RLS 限制，除非执行了 `FORCE ROW LEVEL SECURITY`。
-   **TRUNCATE 豁免**：RLS 策略对 `TRUNCATE` 操作无效。如果业务需要防止管理员清空表，应结合其他权限控制手段，例如撤销 TRUNCATE 权限。

**3. 默认否定机制**

如果表启用了行级安全性，却没有定义任何适用的策略，系统会假定一种“默认否定”策略。这意味着**任何行都不可见也不可更新**。在开发初期，务必为每个启用 RLS 的表配置至少一条策略，否则业务数据会完全无法访问。

**4. 性能与[兼容性](https://docs.kingbase.com.cn/cn/KES-V9R1C10/administration/Config_Mgmt/runtime-config-compatible)**

RLS 在数据库内核层执行，相比应用层过滤，减少了网络传输和内存开销。但 RLS 条件表达式会被添加到每个查询中，复杂策略可能对查询性能产生一定影响。建议编写策略表达式时尽量使用简单、可索引的列（如 `partid`），并避免在策略中使用复杂的子查询或函数。

## 结语

行级安全策略（RLS）是 KES 数据库实现细粒度数据隔离的核心能力。通过本文的梳理，可以明确其版本适用范围、输入步骤以及核验责任。

对开发工程师而言，启用 RLS 只需要简单的 SQL 命令，但背后的逻辑设计同样关键：需要明确数据隔离规则，配置正确的策略表达式，并理解超级用户、表所有者等豁免边界。

在 KES V9 及更高版本中，RLS 功能稳定且强大，能够有效支撑多租户、敏感数据保护等复杂业务场景。建议在新项目设计中优先评估 RLS 的适用性，将数据安全防线前移至数据库内核层，从而构建更健壮、更安全的数据库应用。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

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
