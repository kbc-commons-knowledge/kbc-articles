# 金仓数据库(KingbaseES) SSL/TLS 双向认证：场景选型与落地实践

当业务系统跨云部署或连接需要穿越多层网络边界时，金仓数据库(KingbaseES) 的 SSL/TLS 加密能力就成为保护通信链路的关键。很多团队平时更关注 SQL 执行效率，却容易把数据库连接本身的安全放在次要位置。一旦网络环境不可信，明文传输的密码和业务数据就可能被具备抓包能力的中间人截获。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/d4399547-aaa7-4c9d-bb15-e484c648760a.webp)

在金融、政务等高敏感行业，传输安全已经不只是“锦上添花”，而是合规红线。仅靠应用层加密并不够：如果数据库连接仍是明文，中间人仍可能通过重放攻击或会话劫持破坏业务完整性。因此，理解并正确部署 SSL/TLS，尤其是双向认证，是建立可信数据通道的第一步。

## 什么场景需要双向认证

数据库安全架构并不要求所有环境都采用最高配置。在隔离良好的内网中，单向认证或简单密码验证可能已经够用；但跨域传输、公有云环境以及合规要求严格的场景，双向认证（Mutual Authentication）通常是必选项。

双向认证的关键在于“互信”。单向认证只让客户端验证服务器身份，无法阻止客户端连接到伪造的数据库服务器，也就是钓鱼攻击。双向认证则要求服务器证明“我是合法的 KES 数据库”，客户端也出示证书证明“我是经过授权的合法用户”。这种机制能够抵御中间人攻击（MITM）和非授权访问，只有持有合法 CA 签发证书的客户端才能建立连接。

结合行业实践，以下场景强烈建议启用双向认证：

1.  **跨公网传输**：客户端与数据库服务器之间经过不可信网络，例如互联网。
2.  **合规性要求**：满足[网络安全](https://www.kingbase.com.cn/news/details_584_22145.html)法、等级保护（等保三级以上）或密评要求，明确要求传输层加密且身份强认证。
3.  **高价值数据保护**：传输核心业务数据或个人敏感信息（PII）时，需要确保数据机密性与完整性。

金仓数据库(KingbaseES) 支持基于 SSL/TLS 协议的双向认证，可为客户端与服务器之间的通信提供三重保障：数据机密性（防止窃听）、数据完整性（防止篡改）和身份真实性（防止冒充）。默认情况下，KingbaseES 连接是未加密的，管理员需要根据业务安全等级主动开启 SSL/TLS。关于网络数据安全的具体说明，可参考 [KingbaseES 官方文档](https://docs.kingbase.com.cn/cn/KES-V9R1C10/safe/network-data-security)。

## 概念边界与常见误区

实施 SSL/TLS 时，一个常见误区是把“加密”直接等同于“安全”。加密主要解决机密性问题，双向认证解决的则是身份信任问题。为帮助技术决策者明确需求边界，下面列出几个容易混淆的概念与反例。

| 概念/做法 | 适用范围/正确理解 | 常见反例/误区 |
| --- | --- | --- |
| **单向认证** | 客户端验证服务器，服务器不验证客户端。适用于内网可信环境，仅需防窃听。 | 在公网环境下仅使用单向认证，导致客户端可能连接至伪造服务器。 |
| **双向认证** | 客户端与服务器互验证书。适用于高安全需求、合规强制场景。 | 认为双向认证配置复杂且性能损耗巨大，从而拒绝启用（实际损耗极低）。 |
| **自签名证书** | 仅用于测试环境或内部封闭网络，生产环境需使用受信任 CA 签发的证书。 | 在生产环境使用自签名证书并忽略验证，导致中间人攻击风险。 |
| **SSL Mode=Prefer** | 优先加密，若服务器不支持则回退明文。适用于过渡期或兼容旧客户端。 | 误以为 Prefer 模式能强制加密，实际上它允许明文降级，存在安全隐患。 |
| **SSL Mode=Require** | 强制加密，若服务器未配置 SSL 则连接失败。适用于生产环境基础安全。 | 未配置客户端证书验证，仅靠 Require 模式，无法防止非法客户端连接。 |
| **传输加密** | 仅保证数据在传输过程中不被窃听。 | 混淆“传输加密”与“存储加密”，认为开启 SSL 后静态数据也自动加密。 |

在 KingbaseES 中，连接字符串里的 `SSL Mode` 参数可用于控制加密行为。例如，设置为 `Require` 表示服务器没有设置加密时连接直接失败；设置为 `Prefer` 表示服务器设置了加密则使用加密，否则回退到未加密状态。默认情况下，Kdbndp 等客户端驱动会验证服务器证书的有效性；如果使用自签名证书，验证会失败，此时可通过指定 `Trust Server Certificate=true` 忽略验证（仅用于测试）。

## 信任模型与双向认证原理

双向认证依赖一套严密的信任链体系。这个体系的核心是可信第三方机构——CA（Certificate Authority，证书颁发机构）。CA 负责为通信双方签发数字证书，类似现实中的权威身份认证机构。

整个配置围绕三个角色展开：

1.  **根证书颁发机构（CA）**：信任锚点，拥有自签名证书，用于签发服务端和[客户端证书](https://docs.kingbase.com.cn/cn/KES-V9R1C10/safe/Managing-Strong-Authentication/06-SSL-Authentication)。
2.  **KES 数据库服务端**：需要向客户端证明“我是可信的 KES 服务器”，因此部署由 CA 签发的服务端证书。
3.  **数据库客户端**：需要向服务端证明“我是经过授权的合法用户”，因此部署由 CA 签发的客户端证书。

配置逻辑可以理解为一条逐层构建的信任链：建立信任根（CA）→ 为通信双方签发身份凭证（证书）→ 配置服务端“持证上岗”并“查验来客” → 配置客户端“亮证访问” → 双方握手成功并建立加密通道。

在 KingbaseES V9 中，这一过程通过修改配置文件实现。服务端需要在 `kingbase.conf` 中开启 SSL，并将证书文件路径指向数据目录。关键在于 `sys_hba.conf` 的配置：需要把连接类型设置为 `hostssl`，指定认证方法为 `scram-sha-256` 或 `cert`，同时启用 `clientcert=verify-ca` 参数，强制要求客户端提供由受信任 CA 签发的证书。

```bash
# sys_hba.conf 示例：强制 SSL 连接并验证客户端证书
hostssl all all 0.0.0.0/0 scram-sha-256 clientcert=verify-ca
```

这种机制意味着：即使攻击者掌握了数据库的 IP 和端口，如果没有合法私钥和证书，也无法建立加密连接。金仓数据库通过标准的 PKI（公钥基础设施）体系，实现了通信双方身份的严格验证。

## 从证书到连接验证的落地流程

在实际项目中，配置双向认证需要按步骤执行。以 KingbaseES V9R1C10 为例，从证书生成到连接验证的标准流程如下。

**第一步：建立信任根**  
使用 OpenSSL 生成 CA 私钥和自签名根证书。根证书有效期通常设置得较长，例如 20 年，作为整个信任体系的基石。

```bash
openssl genrsa -out rootca.key 2048
openssl req -new -x509 -days 7300 -key rootca.key -out rootca.crt
```

**第二步：签发身份证书**  
分别生成服务端和客户端的私钥与证书请求（CSR），再使用 CA 签发正式证书，有效期建议 10 年。

-   服务端证书：`kesserver.key` 和 `kesserver.crt`
-   客户端证书：`kingbase.key` 和 `kingbase.crt`  
    注意：对于 JDBC 等工具，客户端私钥可能需要转换为 PKCS#8 格式（`kingbase.pk8`）。

**第三步：配置服务端**  
将 CA 根证书、服务端私钥和证书部署到 KingbaseES 的数据目录，例如 `/data`。修改 `kingbase.conf` 开启 SSL，并修改 `sys_hba.conf` 强制 `hostssl` 连接。

```bash
# kingbase.conf
ssl = on
ssl_cert_file = 'kesserver.crt'
ssl_key_file = 'kesserver.key'
ssl_ca_file = 'rootca.crt'
```

**第四步：配置客户端**  
将 CA 根证书、客户端私钥和证书部署到客户端的 `~/.kingbase/` 目录。私钥文件权限应设置为 600，防止未授权读取。

**第五步：验证连接**  
使用 `ksql` 工具建立连接，并通过 `-h` 参数指定主机 IP 以触发 TCP 连接，而不是本地 Unix Socket。

```bash
ksql -h 127.0.0.1 -p 54321 -U system -d test
```

连接成功后，终端会显示 SSL 连接信息，例如 `SSL connection (protocol: TLSv1.3, cipher: TLS_AES_256_GCM_SHA384, bits: 256)`。这说明通信双方已成功协商使用 TLSv1.3 协议和 AES-256-GCM 加密套件，双向认证加密通道已经建立。还可以查询 `sys_stat_ssl` 视图进一步确认加密状态。

## 结语

金仓 KES 的 SSL/TLS 双向认证不仅是一项技术配置，更是构建可信数据通道的基石。它通过严格的身份互信机制，保障数据传输的机密性、完整性与合规性。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准

* * *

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
-   [KingbaseFlySync实践探索](https://www.kingbase.com.cn/KingbaseFlySync/)：异构数据源之间的大规模数据流转与实时同步
-   [金仓一体机建设百科](https://www.kingbase.com.cn/KXData-explorer/)：金仓数据库一体机建设百科，提供一体机相关的技术文档和实践指南。

**开源资源：**

-   [GitHub – Kingbase-docs](https://github.com/hgsandy/Kingbase-docs)：金仓数据库文档开源仓库，欢迎 Star 与贡献。
-   [Gitee – Kingbase-docs](https://gitee.com/hgsandy/kingbase-docs)：金仓数据库文档国内镜像仓库，访问更便捷。

欢迎访问以上资源，开启您的金仓数据库之旅！
