# 从 Oracle 迁移到金仓数据库(KingbaseES)：开发工程师需核对的版本与兼容差异

在 Oracle 数据库国产化替代的评估阶段，开发工程师首先需要弄清金仓数据库(KingbaseES)与 Oracle 在版本特性、数据类型及 SQL 语法上的差异。很多项目在旧环境运行正常，迁移后却出现类型不匹配、SQL 报错甚至应用启动失败，原因通常不是单一功能缺失，而是两套数据库在底层机制和版本能力上的不同。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/ddc6c934-8a83-40c9-9ce6-9609fbb3d1b6.webp)

对开发工程师来说，识别这些差异不仅是为了修报错，更直接影响迁移工作量评估和是否启动迁移工程的判断。下面以电科金仓（原人大金仓）KingbaseES V9 为参照，围绕版本差异、源端盘点和迁移工具选择展开梳理。

## 兼容能力与关键差异：先确认 Oracle 模式

异构数据库迁移的工作量，主要集中在数据类型、SQL 语言、PL/SQL 语言以及客户端应用编程接口（API）的对齐处理上。Oracle 向 KingbaseES 迁移，本质上是从一种商业数据库生态向另一种兼容生态转换。

KingbaseES 内部实现了大量兼容 Oracle 语法和功能的特性，目标是降低迁移门槛。数据类型方面，NUMBER、VARCHAR2、CHAR(n)、DATE、INTERVAL、ROWID 等 Oracle 特有类型基本都有对应支持 \[ \]；PL/SQL 中常见的复杂类型，如 RECORD 类型、%TYPE 属性、%ROWTYPE 属性、关联数组、可变数组和嵌套表，也在支持范围内 \[ \]。

SQL 语句层面，KingbaseES 覆盖了 Oracle 大多数常用语句，例如 TRUNCATE、层次查询、DUAL 伪表、WITH 子句以及 DBLINK 等。对于未原生支持的 Oracle 功能，KingbaseES 也提供了相应的迁移建议。

**开发工程师需核对的关键点：**  
兼容性强并不等于所有 Oracle 特性都能“零代码”迁移。比如，Oracle 特有的 RAW 类型在 KingbaseES 中没有直接对应类型，需要转换为 BYTEA，否则 DDL 执行会直接失败 \[ \]。此外，系统时间作为默认值的处理也需要手动转换。

因此，迁移前必须明确：KingbaseES 的兼容能力基于“Oracle 模式”实现，创建数据库或用户时要显式指定兼容模式，确保语法解析正确。

## 源端版本盘点：用对照表评估复杂度

正式迁移前，开发工程师需要对源端 Oracle 环境做全面盘点。Oracle 9i、10g、11g、12c、19c 等不同版本在语法特性和系统对象上存在差异，这会直接影响[迁移工具](https://bbs.kingbase.com.cn/forumDetail?articleId=Prefixtrans_20567)的选型和迁移策略。

下表梳理了不同 Oracle 版本迁移至 KingbaseES 时的关键考量点，可帮助团队快速评估迁移复杂度。

| Oracle 源端版本 | 关键特性与限制 | 迁移工具推荐 | 工程师核对重点 |
| --- | --- | --- | --- |
| **Oracle 11g** | 广泛使用，PL/SQL 复杂度高，部分旧语法需适配 | KDTS（离线/在线） | 检查 RAW 类型映射、默认值处理、跨库语法兼容性 |
| **Oracle 12c** | 引入多租户架构，需关注 CDB/PDB 对象结构 | KDTS（离线/在线） | 确认 PDB 对象迁移策略，检查容器数据库特有系统视图 |
| **Oracle 19c** | 云原生特性，JSON 支持增强，新函数增多 | KDTS（离线/在线） | 核对新引入的 SQL 函数兼容性，评估 JSON 类型转换方案 |
| **通用检查** | 嵌入式 SQL (Pro\*C) 工程 | KingbaseES Pro\*C 运行库 | 仅需替换编译依赖库，无需改动翻译后的代码层 |

**源端盘点 · 版本适用范围对照表**

通过上述对照可以明确：小型、结构简单的数据库迁移工作量相对可控；大型且包含复杂 PL/SQL 逻辑的系统，则需要预留充足的适配时间。

## 迁移路径：离线与在线如何取舍

根据业务连续性要求，迁移策略主要分为离线迁移和在线迁移。开发工程师需要结合数据规模、停机窗口和业务容忍度选择合适的路径。

**1. 离线迁移**  
离线迁移适用于允许停机维护的场景。可以借助 KingbaseES [数据迁移](https://bbs.kingbase.com.cn/knowledge/kes/%E6%95%B0%E6%8D%AE%E8%BF%81%E7%A7%BB/Oracle%E8%BF%81%E7%A7%BB/SQL%E4%B8%8E%E6%95%B0%E6%8D%AE%E5%AF%B9%E8%B1%A1/%E4%BB%8EOracle%E5%88%B0KingbaseES%EF%BC%9A%E4%B8%80%E6%AC%A1%E5%9B%BD%E4%BA%A7%E6%95%B0%E6%8D%AE%E5%BA%93%E6%9B%BF%E4%BB%A3%E7%9A%84%E5%AE%9E%E6%88%98%E8%BF%81%E7%A7%BB%E4%B9%8B%E8%B7%AF)工具 KDTS（Kingbase Data Transformation Service）完成完整迁移。KDTS 提供 WEB 与 SHELL 两种形态，用户可按环境选择。

- **WEB 版**：提供可视化界面，适合图形化操作，步骤包括创建源/目标数据库连接、选择迁移对象、执行迁移等。
- **SHELL 版**：适合脚本化、自动化迁移，或在无图形界面、网络受限环境下使用。

**2. 在线迁移**  
在线迁移面向要求高可用、不允许长时间停机的核心业务。通常先用 KDTS 完成历史数据全量迁移，再利用 Kingbase FlySync（KFS）实时同步增量数据并追平。  
KFS 作为异构数据同步软件，支持结构迁移、全量数据迁移、列名映射及数据过滤。配置同步任务时，可通过 WHERE 条件过滤数据，确保业务切换时的数据一致性。

**开发工程师的核验责任：**

- **离线迁移**：需确保目标端 KingbaseES 服务器配置（CPU、内存、网络）满足要求，并提前优化参数如 `shared_buffer`。
- **在线迁移**：需验证 KDTS 与 KFS 的协同工作，确保增量同步延迟在业务可接受范围内，并制定回滚方案。

## Pro\*C 工程：替换编译依赖即可

对于使用 Oracle Pro\*C 的嵌入式 SQL 应用程序，迁移过程相对直接。KingbaseES 的 Pro\*C 驱动兼容 Oracle 的 Pro\*C，不单独提供 Pro\*C 预编译工具，而是直接使用 Oracle 提供的预编译工具翻译后的源文件。

开发工程师通常只需完成两步：

1. **安装 KingbaseES Pro\*C 运行库**：确保目标环境安装了 KingbaseES 对应的 Pro\*C 运行时依赖。
2. **变更编译依赖**：在工程搭建阶段，将编译依赖指向 KingbaseES 的 Pro\*C 库，而非 Oracle 的原生库。

通常不需要在翻译后的代码层进行改动，只需替换依赖库，即可方便快速地迁移原有项目。这一特性大幅降低了 C 语言嵌入式应用的迁移成本。

## 结语：先评估，再执行

Oracle 迁移至金仓 KES 并非简单的“复制粘贴”，而是一次涉及语法、类型、工具和工程管理的系统性工程。开发工程师需要明确：

1. **兼容性是基础，但非万能**：KingbaseES 提供了强大的 Oracle 兼容能力，但仍需处理 RAW 类型、默认值等细节差异。
2. **工具选型决定效率**：离线用 KDTS，在线用 KDTS+KFS，根据业务连续性要求选择。
3. **源端盘点是前提**：明确 Oracle 版本、数据规模和 PL/SQL 复杂度，才能准确评估工作量。

通过科学的评估与规划，Oracle 到 KingbaseES 的迁移可以成为企业数字化转型中平稳、高效的一环。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

* * *

**💡 更多资源推荐**

如果您希望更深入地了解金仓数据库（KingbaseES）及其在各行业的应用实践，我们整理了以下官方资源，助您快速上手、高效开发与运维：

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
- [KingbaseFlySync实践探索](https://www.kingbase.com.cn/KingbaseFlySync/)：异构数据源之间的大规模数据流转与实时同步
- [金仓一体机建设百科](https://www.kingbase.com.cn/KXData-explorer/)：金仓数据库一体机建设百科，提供一体机相关的技术文档和实践指南。

**开源资源：**

- [GitHub – Kingbase-docs](https://github.com/hgsandy/Kingbase-docs)：金仓数据库文档开源仓库，欢迎 Star 与贡献。
- [Gitee – Kingbase-docs](https://gitee.com/hgsandy/kingbase-docs)：金仓数据库文档国内镜像仓库，访问更便捷。

欢迎访问以上资源，开启您的金仓数据库之旅！
