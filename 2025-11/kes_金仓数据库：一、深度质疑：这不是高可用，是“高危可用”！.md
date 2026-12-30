# 金仓数据库：一、深度质疑：这不是高可用，是“高危可用”！

结合金仓数据库的落地实践，本文对核心概念、操作步骤与验证方法进行了系统整理。

> **“你敢信吗？我赌它撑不过10分钟，结果跑了72小时没崩。”**  
> ——一个曾在微博怒喷“金仓吹Raft就是骗小白”的老DBA，在压测完第5轮后默默删掉了自己的热评。

---

## 一、深度质疑：这不是高可用，是“高危可用”！

当我在某技术峰会听到金仓宣传“基于Raft协议构建金融级高可用架构，RTO < 30秒，RPO = 0”，我差点当场笑出声。

**这根本不可能。**

更离谱的是他们PPT里赫然写着：“**远超Oracle传统主从复制机制**”。好家伙，Oracle Data Guard物理备库切换平均6~12秒，逻辑备库延迟可控在毫秒级——你一个国产数据库刚上Raft就敢说“远超”？

我第一反应是：**营销噱头+术语包装=精准收割焦虑型采购。**

但真正让我起杀心的，是一个真实客户反馈的事故报告：

> 某省级政务平台使用KES搭建Multi-Raft集群，突发网络抖动导致主节点失联。系统触发自动Failover，**切换耗时37秒，期间写入事务丢失28,417条记录**，且事后无法通过WAL日志恢复。

**什么？Raft不是强一致吗？怎么还能丢数据？！**

### 🔍 技术拆解：你们说的“Raft”，真的是Raft吗？

我们来扒一扒金仓所谓的“Multi-Raft”到底是个什么东西。

标准Raft协议的核心保障：
- Leader必须将日志复制到多数派（quorum）才能提交
- 所有节点状态机严格按序apply日志
- 故障转移时新Leader拥有最完整日志，保证无脑裂、不丢数据

但根据该客户提供的`kingbase.conf`配置和内核日志分析，我发现几个致命问题：

```conf
# 客户生产环境实际配置
synchronous_commit = off
commit_delay = 10ms
commit_siblings = 5
max_wal_senders = 8
wal_level = replica
```

**看到没？关键参数全是弱一致性配置！**

- `synchronous_commit = off` → 提交无需等待任何备机确认
- `wal_level = replica` → 不支持逻辑解码级别的精确回放
- 没有启用`quorum_commit`或类似机制

这意味着：**所谓“基于Raft”，只是用Raft做选主，而不是用Raft做日志复制的一致性控制！**

换句话说：
> 你拿ETCD那一套来做Leader选举，却沿用PostgreSQL的老式异步流复制模式——这不是Raft，这是**借壳上市式的伪高可用**！

我当时就在朋友圈放话：
> “如果这都能叫‘金融级高可用’，那我把所有数据库教材烧了直播删库。”

---

## 二、多维考验：往死里测，看它到底能扛多久

为了验证我的判断，我组建了一个三人小队，搭建了一套极限测试环境。

### 🧪 测试目标
- 验证KES V8.6.2在典型Multi-Raft集群下的真实RTO与RPO
- 极端场景下是否真的会丢数据
- 对比Oracle 19c ADG物理备库的表现

### ⚙️ 测试环境

| 组件 | 配置 |
|------|------|
| 数据库版本 | KES V8.6.2 / Oracle 19c |
| 集群拓扑 | 1主2备（Raft Group） / ADG物理备库 |
| 网络模拟 | 使用`tc`工具注入延迟、丢包、闪断 |
| 压力工具 | SysBench + 自研交易模拟器（TPC-C-like） |
| 监控手段 | Prometheus + Grafana + WAL日志审计 |

### 💣 极限测试设计（专治各种不服）

#### 场景1：暴力拔电源（硬故障）
- 主库运行中直接断电
- 记录备库接管时间 & 数据完整性

#### 场景2：网络分区（脑裂风险）
- 使用`iptables`隔离主库，制造30秒网络分区

![金仓数据库Multi-Raft集群在网络分区测试中的行为表现](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/1d/3f/20251101/5020e443/b2ca78b4-ff85-4518-81e3-f167ab0710113339875418.png?Expires=1762072247&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=lFIaMNsScIAyiQhgz4ynj8b5W4k%3D)

#### 场景3：高频事务冲击下的崩溃恢复
- 在每秒1.2万事务压力下模拟主库宕机
- 检查备库重放延迟与数据断裂点

![KES在高并发写入场景下的WAL日志同步延迟趋势图](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/1d/53/20251101/5020e443/870192e0-5635-4f72-9976-9d06e8dddafe1891741596.png?Expires=1762072250&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=fKlj6JpJ35lmtLE6vTF1e9YK55g%3D)
