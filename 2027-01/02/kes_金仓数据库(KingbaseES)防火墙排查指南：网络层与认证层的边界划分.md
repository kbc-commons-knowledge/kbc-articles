# 金仓数据库(KingbaseES)防火墙排查指南：网络层与认证层的边界划分

在生产环境中排查金仓数据库(KingbaseES)的连接故障时，一个常见的误区是把所有“连不上”都归到数据库内部的安全配置上。你可能已经在 `sys_hba.conf` 中写了最严格的 `scram-sha-256` 认证，甚至回收了 `PUBLIC` 角色的全部权限，客户端却依然连不上；而在安全审计时又发现，某些不在白名单内的 IP 居然能穿透网络层，直接对数据库端口发起口令猜测。这类现象背后其实是两个不同的防御层级在起作用：认证机制决定“进门之后你是谁”，操作系统防火墙决定“你能不能进这栋楼”。先把这条边界划清楚，排查才有方向。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/e9e93fbe-8eaf-46ce-a666-5c5a1d139102.png)

以 [KingbaseES](https://www.kingbase.com.cn/news/details_584_22121.html) V9 为例，数据库的认证与权限体系管的是用户身份和对象访问，而操作系统防火墙管的是网络包能不能到达进程。二者混淆，往往会导致排查方向跑偏。

## 先厘清边界：操作系统防火墙不等于数据库安全

操作系统防火墙（例如 firewalld）负责端口级的流量进出控制，相当于大楼门卫：只有被允许的端口（如默认的 54321）流量才能进来。一旦防火墙规则写错，数据库服务可能根本收不到外部请求，或者被整体阻断。在这种情形下，无论 `sys_hba.conf` 配得多严谨都没有意义——连接请求还没到达数据库进程就被丢弃了。

反过来，如果端口已经放行，连接依旧失败，问题通常落在数据库内部的认证或权限环节：客户端 IP 不在 `sys_hba.conf` 的允许列表中，或者认证协议与客户端提供的方式不匹配。

为便于界定责任，下面这张对照表把常见故障现象与排查层级对应起来：

### 概念边界与反例对照表

| 故障现象 | 可能原因层级 | 典型排查命令/配置 | 责任归属 |
| --- | --- | --- | --- |
| 连接超时/拒绝连接 | 操作系统防火墙/网络 | `firewall-cmd --list-all` | 网络/系统运维 |
| 连接被立即拒绝 | 数据库 `sys_hba.conf` | `grep` 检查 `sys_hba.conf` | DBA/数据库管理员 |
| 认证失败 (Password failed) | 数据库密码/用户权限 | 检查用户密码策略 | DBA/安全管理员 |
| 权限不足 (Permission denied) | 数据库角色/对象权限 | `REVOKE` 检查权限 | DBA/应用开发 |

**特别提醒**：不要用数据库内部的 `trust` 模式去“绕开”防火墙问题。`trust` 只适用于紧急重置密码这一类短时操作，绝不能作为生产环境的常规访问方式，否则风险极高。

## 排查第一步：确认网络通路与防火墙规则

连接报错时，第一件事是确认“路”是否通。在 KingbaseES V9 的生产环境中，推荐采用自底向上的顺序：先看操作系统层，再进入数据库层。下面这组命令可以快速完成网络层体检：

```bash
# 1. 检查数据库服务是否正在监听
ss -lntp | grep 54321 || true

# 2. 检查操作系统防火墙的状态和规则
sudo firewall-cmd --list-all

# 3. 检查数据库服务是否激活
systemctl is-active kingbase-v9.service
```

如果 `ss -lntp` 的输出里没有包含 `54321` 的行，说明数据库进程并未在监听，或者监听地址配置有误（例如绑定成了 `127.0.0.1` 而不是 `0.0.0.0`）。

若服务确实在监听、外部却连不进来，就要重点看 `firewall-cmd --list-all` 的结果。CentOS 7 等系统默认使用 firewalld，需要确认 `public` zone 中已加入 `54321/tcp` 的永久规则，并且执行过 `firewall-cmd --reload`。

**以金仓数据库为例**，其默认端口是 54321；在集群部署（如 KingbaseES RAC）中，除了数据库端口，还需要放行集群通信端口，包括 5405、30865 等 UDP 端口以及 DLM 使用的 TCP 端口。如果只开放了数据库端口而漏掉集群端口，节点间心跳会失败，进而引发严重的可用性故障。

## 排查第二步：细看数据库认证配置

网络层没问题之后，就要审视 `sys_hba.conf`。它相当于 KingbaseES 的访问控制列表，规定了哪些 IP、哪些用户、以何种认证方式可以建立连接。可以用下面的命令快速查看当前生效的认证条目：

```bash
sudo grep -nE "^(local|host)" /opt/Kingbase/ES/V9/data/sys_hba.conf
```

一个典型错误是允许范围写得过宽，例如：

```text
host    all    all    0.0.0.0/0    scram-sha-256
```

这一行看似只是放开了 IPv4 地址，但如果搭配了不合适的认证方式，或者测试环境遗留的 `trust` 规则还留在文件里，隐患就会随之而来。

**审查时有三个要点：**

1.  **IP 范围**：是否限定了具体子网？`0.0.0.0/0` 代表全部 IPv4，`::/0` 代表全部 IPv6。
2.  **认证方法**：生产环境应统一使用 `scram-sha-256`，避免 `md5` 或 `trust`。
3.  **匹配顺序**：`sys_hba.conf` 逐行匹配，第一条命中的规则即生效，要确保没有错误的 `reject` 规则排在允许规则之前。

改完 `sys_hba.conf` 后，必须执行 `SELECT pg_reload_conf();` 或重启服务，配置才会生效。

## 落地实践：最小权限、定期审计与应急流程

排查不只是为了消灭一次报错，更是为了把安全基线固化下来。在 KingbaseES V9 上，建议同时落实最小权限与定期审计两项措施。

**最小权限原则**：  
KingbaseES 默认会创建 `PUBLIC` 角色。稳妥的做法是先显式回收 `PUBLIC` 的全部权限，再按应用的实际需要逐个授予最小必要权限。

```sql
-- 回收 PUBLIC 角色的默认权限
REVOKE ALL ON SCHEMA public FROM PUBLIC;

-- 为特定用户授予最小权限
GRANT CONNECT ON DATABASE your_db TO app_user;
GRANT USAGE ON SCHEMA public TO app_user;
```

**定期审计**：  
借助 `syslog` 或审计日志，周期性复核超级用户的操作记录和异常登录行为。可以写脚本定时解析日志，识别来自非白名单 IP 的连接尝试。

**应急响应流程**：  
如果因配置失误导致无法登录，应事先约定标准处置步骤：

1.  临时把 `sys_hba.conf` 调整为 `trust` 模式。
2.  重置密码或修正配置。
3.  **立刻**切回 `scram-sha-256` 模式。
4.  记录事件并完成复盘。

**配置备份**：  
建议把 `sys_hba.conf`、`kingbase.conf` 以及证书文件纳入版本控制（如 Git）。任何配置变更都要先在测试环境验证，并准备好回滚方案。

## 结语

[金仓数据](https://bbs.kingbase.com.cn/knowledge/kes/%E5%AE%89%E5%85%A8%E4%B8%8E%E6%9D%83%E9%99%90/%E6%95%B0%E6%8D%AE%E8%84%B1%E6%95%8F/%E9%87%91%E4%BB%93%E6%95%B0%E6%8D%AE%E5%BA%93_KINGBASEES%E6%95%8F%E6%84%9F%E6%95%B0%E6%8D%AE%E7%89%A9%E7%90%86%E7%BA%A7%E9%94%80%E6%AF%81%E5%8A%9F%E8%83%BD%EF%BC%9A%E9%85%8D%E7%BD%AE%E3%80%81%E5%AE%9E%E6%93%8D%E4%B8%8E%E9%AA%8C%E8%AF%81%E5%85%A8%E6%8C%87%E5%8D%97)库防火墙相关的排查，说到底是对网络层与数据库层配置的协同验证。从 `firewall-cmd` 的规则检查到 `sys_hba.conf` 的逐行匹配，每一处细节都直接影响数据的安全性和业务可用性。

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
