# 金仓数据库：深度质疑：这哪是平替，分明是拿命在演科技魔术！

在信创与数据库国产化替代持续推进的背景下，金仓数据库在核心系统中的应用日益广泛，本文对此展开说明。

> **“你敢信？我赌它撑不过10分钟，结果跑了3天。”**

---

## 深度质疑：这哪是平替，分明是拿命在演科技魔术！

当我第一次在客户会议室听到“**金仓KingbaseES可以零代码替代MongoDB**”时，我差点把嘴里的咖啡喷到PPT上。

作为一个从MySQL时代就开始玩数据库、亲手部署过上百个Mongo集群的DBA老炮儿，我对这类“**无缝迁移、协议兼容、无需改一行代码**”的宣传语早已免疫——不，准确地说，是**过敏**。

### 一、“JSONB+GIN索引=文档数据库”？纯属偷换概念！

先看他们吹得最凶的技术点：

```sql
CREATE TABLE tb_device_log (
    id BIGSERIAL PRIMARY KEY,
    device_id VARCHAR(64),
    log_time TIMESTAMP DEFAULT NOW(),
    payload JSONB,
    INDEX idx_payload_gin USING GIN(payload)
);
```

好家伙，一个`JSONB`字段配个GIN索引，就敢说自己是文档数据库了？那我也能用PostgreSQL说自己是Mongo克隆版啊！

但问题是：**你能处理嵌套更新吗？支持数组下标操作吗？聚合管道（Aggregation Pipeline）呢？$lookup、$unwind、$facet这些高级语法跑得起来吗？**

更别说动态Schema变更、稀疏索引、TTL自动清理……这些都是MongoDB在工业物联网中赖以生存的核心能力。你一个关系型内核加个JSON外壳就想通吃？**这不是创新，这是掩耳盗铃！**

### 二、“协议级兼容”？别逗了，Wire Protocol都复刻不了！

我翻遍了官方文档，所谓的“协议兼容”，说白了就是**驱动层语法映射 + 客户端适配器**。什么意思？

- 把 `db.collection.insertOne()` 转成 `INSERT INTO ... VALUES (jsonb_build_object(...))`
- 把 `$match` 转成 `WHERE payload->>'status' = 'ERROR'`
- 把 `$sort` 转成 `ORDER BY payload->>'ts' DESC`

这叫**语法糖模拟**，不是协议兼容！

真正的**Wire Protocol兼容**意味着：
- MongoDB客户端直接连上去不报错
- mongosh、Robo 3T、Studio 3T都能原生使用
- 副本集心跳包、Oplog监听、Change Stream都能解析

否则，只要换个连接字符串就崩，还谈什么“零代码迁移”？**简直是拿开发者的命开玩笑！**

### 三、“双轨并行不停机迁移”？听着像神话故事！

还有那个叫KFS（Kingbase FlySync）的工具，号称能做到“**全量+增量同步，灰度切换，秒级回退**”。听起来很美，但我只想问一句：

> **当原MongoDB正在写入一条嵌套三层的传感器日志时，KFS如何保证这条数据在KingbaseES里也完整无损、顺序一致、索引同步？**

尤其是在制造车间这种**高频率、小批次、强时效性**的场景下，任何一条数据丢失或延迟，都可能导致质量追溯失败、设备误判停机。

所以我当场撂下狠话：

> “如果这玩意真能在我们产线系统上跑通72小时高并发压力测试，我直播删库，并向全网道歉！”

---

## 多维考验：往死里测，看它到底几斤几两

既然吹得这么神，那就别怪我不客气。我带着怀疑一切的态度，搭建了一套**极端压测环境**，目标只有一个：**把它干趴下**。

### 测试环境配置

| 组件 | 配置 |
|------|------|
| 源数据库 | MongoDB 5.0.32，副本集（3节点），SSD存储 |
| 目标数据库 | KingbaseES V9，主备集群（共享存储），开启读写分离 |
| 同步工具 | KFS 2.1.0，双通道模式（全量 + 增量CDC） |
| 数据模型 | 模拟某智能制造企业设备日志系统：<br>- 日均写入：800万条<br>- 平均每条含3层嵌套JSON<br>- 索引覆盖：status, sensor.temp, timestamp |
| 应用层 | Spring Boot + Spring Data MongoDB |

### 极端测试设计

![金仓平替MongoDB测试架构图](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/bc/20251031/d81d59b0/1077c54f-1361-4377-91cf-a966778ab408-1.png?Expires=1762483540&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=0MvAqxaL3FdZnoLI2WMfMDqJtGQ%3D)

![数据库平替用金仓压力测试结果图表](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/3e/20251031/d81d59b0/b9e3eda8-1c10-4898-a5fc-804b52511908-1.png?Expires=1762483540&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=VdVWoK7rTcEv7Gq76s3YXEmpYSM%3D)
