# 金仓数据库(KingbaseES) ROWID 伪列：从逻辑标识到实战用法

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/dafd2b40-a89f-48e1-bcc8-1a38f343698a.webp)

在处理金仓数据库(KingbaseES)的行定位需求时，不少开发者会沿用 Oracle 的经验，把 ROWID 当成磁盘上的物理地址，甚至尝试直接修改它。这样的做法常常会触发异常，严重时还会带来数据问题。根本原因在于，兼容 PostgreSQL 生态的 KES 对 ROWID 的定位与 Oracle 不同：它更接近一种逻辑唯一标识，而不是指向物理块的指针。本文围绕 ROWID 的本质、适用边界、启用方式和调优注意事项展开，帮助你在迁移与开发中少走弯路。

在[金仓](https://www.kingbase.com.cn/news/details_584_54542.html)数据库体系中，理解 [KingbaseES](https://bbs.kingbase.com.cn/knowledge/kes/SQL%E5%92%8C%E6%95%B0%E6%8D%AE%E5%AF%B9%E8%B1%A1/%E6%95%B0%E6%8D%AE%E5%BA%93%E5%AF%B9%E8%B1%A1/%E4%BC%AA%E5%88%97/KES%E4%B8%AD%E7%9A%84OID%E5%92%8CROWID) 中 OID 与 ROWID 的差异是第一步。ROWID 的设计目标之一是承接 [Oracle](https://www.kingbase.com.cn/news/details_584_102940.html) 应用迁移中的兼容需求，因此它虽然名为 ROWID，却并不直接映射磁盘物理位置。

## 概念边界：逻辑唯一标识而非物理指针

在 KingbaseES（KES）中，ROWID 并非传统意义上指向磁盘物理扇区的地址，而是一种**逻辑上的唯一标识**。这种设计差异源于 KES 与 Oracle 在存储引擎上的不同。Oracle 的 ROWID 直接映射物理位置；KES 的 ROWID 则是为了兼容 Oracle 应用迁移而设计的逻辑标识，由事务回卷次数、事务 ID (XID) 和事务内插入序号组成，具有单调递增的特性。

为了更清晰地界定适用范围，我们来看下表：

| 特性维度 | 传统物理 ROWID (如 Oracle) | KingbaseES 逻辑 ROWID |
| --- | --- | --- |
| **本质定义** | 指向数据文件的具体物理块地址 | 基于事务 ID 和序列号的逻辑唯一标识 |
| **存储位置** | 隐含在表结构中，直接关联物理存储 | 隐含列，位于表首列，并建有唯一约束的 B-Tree 索引 |
| **可修改性** | 不可直接修改，但可通过物理迁移改变 | **严禁**插入、更新、删除 ROWID 值 |
| **主要用途** | 极致性能下的快速物理定位 | 应用兼容、逻辑排序、唯一性校验 |
| **适用场景** | 底层存储优化、物理[备份恢复](https://docs.kingbase.com.cn/cn/KES-V9R1C10/question/backup) | 应用平滑迁移、逻辑数据去重、审计追踪 |

**关键结论：** 在 KES 中，更合适的理解是把 ROWID 看成一种“增强版的逻辑主键”，而不是物理指针。它的主要价值在于**兼容性**和**逻辑排序**，而非物理寻址。

## 内部构造：逻辑标识如何形成

KES 的 ROWID 实现方案比较精巧。它不是简单的自增 ID，而是一个复合结构，确保在并发事务环境下，每一行数据都能被唯一且有序地标识。

根据知识库证据，KES 的 ROWID 类型数据在内部以复合结构存储，包含三个核心部分：

1. **事务回卷次数**：标识事务的生命周期。
2. **事务 ID (XID)**：标识创建该元组的具体事务。
3. **事务内插入序号**：标识在该事务内是第几条插入的记录。

这种结构设计使得 ROWID 天然具备**单调递增**的特性。也就是说，后插入的数据，其 ROWID 一定大于先插入的数据。这一特性对于需要按插入顺序进行排序或分页的场景非常有用。

此外，KES 为 ROWID 自动创建了**唯一约束的 B-Tree 索引**。这意味着，即使你不对 ROWID 进行显式查询，数据库底层也已经为其建立了高效的索引结构，从而提升了基于 ROWID 的查询性能，尤其是在处理海量数据时。

值得注意的是，ROWID 的展示形式通常为 23 个字符的 64 进制编码（包含 A-Z、a-z、0-9、+、/），但实际物理存储空间仅为 4 到 18 个字节。这种变长存储方案在保证标识唯一性的同时，最大限度地节省了存储空间。

## 实战指引：启用与使用方式

在 KingbaseES V9 中，启用和使用 ROWID 比较直观。你可以通过参数配置或建表语句两种方式来开启这一特性。

### 全局启用：调整参数

最简单的方式是修改 `default_with_rowid` 参数。将其设置为 `on` 后，所有新建的表都会自动包含 ROWID 列。

```sql
-- 设置全局默认开启 ROWID
SET default_with_rowid = on;
```

**注意：** 一旦开启 `default_with_rowid`，原有的 `default_with_oids` 参数将失效。这是因为在 KES 中，ROWID 承担了类似 OID 的角色，但提供了更强的唯一性保证和兼容性。

### 表级启用：建表与修改

如果你不想全局开启，可以在创建表时显式指定 `WITH ROWID`。对于已经存在的表，也可以通过 `ALTER TABLE` 语句动态添加。

```sql
-- 建表时指定
CREATE TABLE trow (id INT, name VARCHAR(50)) WITH ROWID;

-- 对已有表添加 ROWID
ALTER TABLE trow SET WITH ROWID;
```

### 查询与操作限制

启用后，你可以在 SELECT 语句中直接查询 ROWID 列。

```sql
SELECT rowid, id, name FROM trow;
```

**重要限制：** 你**不能**对 ROWID 进行 INSERT、UPDATE 或 DELETE 操作。数据库会自动管理其值，任何尝试手动修改 ROWID 的行为都会导致错误。这一限制确保了 ROWID 的唯一性和单调递增特性不被破坏。

## 性能优化与兼容性考量

ROWID 在 KES 中不仅是一个标识符，更是性能优化的利器。由于其底层建有唯一约束的 B-Tree 索引，基于 ROWID 的查询和排序操作具有很高的效率。

### 性能优势

在需要按插入顺序进行分页或排序的场景中，直接使用 ROWID 排序比使用自增主键或时间戳更高效。这是因为 ROWID 的生成和比较开销极小，且索引结构经过优化。

此外，ROWID 支持标准的比较操作符（=, >, >=, <, <=, !=）。你可以利用这些操作符进行范围查询或逻辑判断。例如，查找特定事务 ID 范围内插入的数据：

```sql
-- 利用 ROWID 的逻辑大小关系进行查询
SELECT * FROM trow WHERE rowid >= 'AAAAAAAAAAABAAAAAAAAAAA';
```

### 兼容性价值

对于从 Oracle 迁移到 KES 的应用，ROWID 的兼容性很关键。许多 Oracle 应用代码中可能直接引用了 ROWID 进行性能优化。KES 通过提供兼容的 ROWID 类型和语法，使得这些应用无需大幅修改代码即可平滑迁移。

在迁移过程中，你可以使用 KES 的迁移评估工具（KDMS）扫描代码中对 ROWID 的使用情况，评估改造工作量；迁移执行工具（KDTS）则能自动处理对象和数据搬迁，确保 ROWID 相关逻辑的正确转换。

### 使用时的注意事项

尽管 ROWID 功能强大，但仍需注意以下几点：

1. **事务隔离**：每次开启新事务（包括子事务），事务内插入元组的计数会重新初始化。因此，ROWID 的全局唯一性依赖于整个数据库实例的生命周期，而非单个事务。
2. **编码格式**：ROWID 的输入输出采用 64 位编码格式，包含特殊字符。在应用程序中处理 ROWID 时，需注意字符串编码问题。
3. **不可持久化修改**：切勿试图通过直接修改系统表或绕过数据库引擎的方式来更改 ROWID，这可能导致数据不一致或损坏。

## 结语

金仓 KES 的 ROWID 伪列是一个兼具**兼容性**与**高性能**的逻辑标识机制。它并非物理地址，而是基于事务 ID 和序列号构建的唯一标识，具有单调递增和自动索引的特性。

**核心要点：** 在 KES 中，ROWID 是应用兼容和逻辑排序的利器，严禁手动修改，适用于从 Oracle 迁移的场景及需要高效按序访问数据的业务。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

* * *

**💡 更多资源推荐**

如果您希望更深入地了解金仓数据库（KingbaseES）及其在各行业的应用实践，我们为您整理了以下官方资源，助您快速上手、高效开发与运维：

- [金仓社区](https://bbs.kingbase.com.cn/)：技术交流、问题答疑、经验分享的一站式互动平台，与 DBA 和开发者同行共进。
- [金仓解决方案](https://www.kingbase.com.cn/solution/details_522_491.html)：一站式全栈数据库迁移与云化解决方案，兼容多源异构数据平滑迁移，保障业务高可用、实时集成与持续高性能。
- [金仓案例](https://www.kingbase.com.cn/category/case.html)：真实用户场景与落地成果，展现金仓数据库在高可用、高性能、信创适配等方面的卓越能力。
- [金仓文档](https://docs.kingbase.com.cn/)：权威、详尽的产品手册与技术指南，涵盖安装部署、开发编程、运维管理等全生命周期内容。
- [金仓知识库](https://bbs.kingbase.com.cn/knowledge)：结构化知识图谱与常见问题解答，快速定位技术要点。
- [用户实践](https://bbs.kingbase.com.cn/blog)：汇聚用户真实心得与实践智慧，让你的数据库之旅有迹可循。
- [免费在线体验](https://kesonline.kingbase.com.cn/)：无需安装，即开即用，快速感受 KingbaseES 核心功能。
- [免费下载](https://www.kingbase.com.cn/download.html)：获取最新版安装包、驱动、工具及补丁，支持多平台与国产芯片环境。
- [数字化建设百科](https://www.kingbase.com.cn/explore/)：涵盖数字化战略规划、数据集成、指标管理、数据库可视化应用等各个方面的应用，助力企业数字化转型。
- [拾光速递](https://bbs.kingbase.com.cn/forumDetail?articleId=b90ac273f11d3a852cec2a41bcd9bffb)：每月社区精选，汇总热门活动、精华文章、热门问答等核心内容，助您一键掌握最新动态与技术热点。
- [KingbaseFlySync实践探索](https://www.kingbase.com.cn/KingbaseFlySync/)：异构数据源之间的大规模数据流转与实时同步。
- [金仓一体机建设百科](https://www.kingbase.com.cn/KXData-explorer/)：金仓数据库一体机建设百科，提供一体机相关的技术文档和实践指南。

**开源资源：**

- [GitHub – Kingbase-docs](https://github.com/hgsandy/Kingbase-docs)：金仓数据库文档开源仓库，欢迎 Star 与贡献。
- [Gitee – Kingbase-docs](https://gitee.com/hgsandy/kingbase-docs)：金仓数据库文档国内镜像仓库，访问更便捷。

欢迎访问以上资源，开启您的金仓数据库之旅！
