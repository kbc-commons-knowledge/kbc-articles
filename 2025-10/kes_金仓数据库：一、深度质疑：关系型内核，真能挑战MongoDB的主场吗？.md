# 金仓数据库：一、深度质疑：关系型内核，真能挑战MongoDB的主场吗？

围绕金仓数据库在实际项目中的应用，本文梳理了相关技术要点与实施经验，供技术团队参考。

![首图](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/6f/20251027/c1a4ba8a/1fef884d-238d-477f-8b7d-e0d5186c6d42-1.png?Expires=1762141196&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=oDs3IQeK3AGPFqVe3goXupV4CRA%3D)

## 一、深度质疑：关系型内核，真能挑战MongoDB的主场吗？

你敢信？我第一次在客户群里看到**金仓KES**宣称“**零代码迁移、无缝替代MongoDB、运维成本直降60%**”时，差点把刚喝的咖啡喷出来。

什么？一个基于**关系型内核**的传统数据库，要接替以灵活 schema 和高吞吐写入著称的 MongoDB？还是在**运营商级用户行为轨迹系统**这种典型的海量写入 + 弹性查询场景下？

别开玩笑了！

MongoDB 的优势在哪？  
- Schema-less 设计，行为日志字段动态扩展毫无压力；  
- WiredTiger 存储引擎支持高压缩比和并发写入；  
- 分片集群天然横向扩展，轻松扛住百万级 QPS 写入；  
- 支持嵌套文档、地理位置、全文索引等多模能力。

而金仓 KingbaseES 是啥？国产 Oracle 兼容的关系型数据库，主打金融核心交易、政务 OLTP 场景。它的 MVCC、事务隔离、SQL 优化器确实成熟，但——

> **它拿什么处理每天 PB 级的行为日志？用 INSERT INTO user_behavior VALUES(...) 吗？**

更离谱的是，“**关系型内核兼容 MongoDB 协议**”？这是魔术还是玄学？难道把 BSON 当 TEXT 存进 VARCHAR 字段里，就叫“多模支持”？

我当时冷笑一声，在朋友圈放话：

> “如果金仓真能在 10 万+ TPS 持续写入下保持 <50ms 查询延迟，并支持 JSON 动态字段模糊检索，我直播删库跑路。”

我以为，这只是又一次国产厂商的过度包装。

直到……我亲手把它推上了极限测试台。

## 二、多维考验：往死里测！72小时高压轰炸，看你是真神还是纸老虎

为了验证这个“跨界选手”是否名副其实，我设计了一套近乎自虐的测试方案：

### 🔥 测试环境
- 数据规模：模拟某省电信用户行为轨迹系统（3亿用户 × 日均50条记录）
- 写入模式：每秒12万条 JSON 格式行为日志（含嵌套属性、地理位置、设备指纹）
- 查询负载：混合查询，包括：
  - 实时聚合（最近5分钟点击TOP10）
  - 用户轨迹回溯（按ID查最近100条带条件过滤）
  - 地理围栏匹配（GeoWithin）
  - 动态字段模糊搜索（如 `extra_info.device_model LIKE '%Mate%'`）

### ⚙️ 极限压测策略
| 项目 | 配置 |
|------|------|
| 并发连接数 | 8000 |
| 持续时间 | 72 小时 |
| 压力曲线 | 波峰波谷交替，峰值达到标称值 **10倍** |
| 故障注入 | 主节点随机宕机、网络分区、磁盘 IO 崩溃 |
| 数据倾斜 | 1% 热点用户产生 90% 写入流量 |

部署架构采用金仓官方推荐的 **读写分离集群 + 智能缓存层 + 分布式存储后端**，共6节点（3主3从），全部运行于 ARM 国产化平台（飞腾CPU + 麒麟OS）。

启动压测命令如下：

```bash
# 使用 YCSB 工具模拟 MongoDB 协议接入
./bin/ycsb load kingbase -s -P workloads/workloada \
  -p mongodb.url=mongodb://kingbase-proxy:27017/user_behavior \
  -p recordcount=300000000 \
  -p operationcount=720000000
```

前6小时，一切正常。我心里冷笑：“果然撑不过半天。”

可到了第12小时……

### 📉 初期失败数据（打脸预警）

| 指标 | 结果 | 我当时的反应 |
|------|------|-------------|
| 写入吞吐 | 8.2万 ops/sec | “哈哈，连承诺的一半都没到！” |
| P99延迟 | **143ms** | “这也能叫高性能？” |
| 节点崩溃 | 1 |

![性能转折图](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/fc/20251027/c1a4ba8a/795c8dd0-27ba-456a-9f9b-61e692595c77-1.png?Expires=1762141198&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=wx3Zo7JuS0urNQU9O3exh2YR52g%3D)
