# 金仓数据库：一、深度质疑：这哪是“平替”，分明是拿关系型数据库去硬扛文档模型的命门！

在信创与数据库国产化替代持续推进的背景下，金仓数据库在核心系统中的应用日益广泛，本文对此展开说明。

> **“你敢信？我赌它撑不过10分钟，结果跑了72小时还没崩。”**  
> ——一个曾放话“直播删库”的老炮，在被数据打脸后写下的心路历程。

---

## 一、深度质疑：这哪是“平替”，分明是拿关系型数据库去硬扛文档模型的命门！

当我在某信创论坛看到“金仓KES可完美替代MongoDB”的PPT时，第一反应是冷笑。

作为一个在MySQL和MongoDB之间反复横跳十年的老DBA，我对“多模融合”这种词向来过敏。**文档数据库的核心价值是什么？灵活Schema、嵌套结构、动态查询语句、无模式演进能力。而关系型数据库的DNA呢？强约束、固定表结构、ACID保障。**

你说你要用一个披着JSON外衣的关系库去“平替”MongoDB？

我当场就撂下一句狠话：

> **“如果金仓真能在高并发写入+复杂嵌套查询场景下性能不崩，我直播把公司所有Mongo集群删了！”**

为什么这么刚？因为我知道几个致命问题，根本绕不开：

### ⚔️ 技术拷问一：BSON vs JSONB，差的不只是名字
- MongoDB原生存储是**BSON（Binary JSON）**，支持日期、正则、二进制等原生类型。
- 金仓用的是**JSONB字段存储**，虽然能存对象，但本质上还是PostgreSQL那一套序列化逻辑。
- 更关键的是：**索引机制完全不同**！MongoDB对嵌套字段自动创建部分索引，而金仓需要手动建Gin/Gist索引，否则全表扫描等着吧。

![BSON与JSONB存储差异对比图，展示MongoDB原生BSON支持与金仓JSONB字段在嵌套查询中的性能差距](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/d9/20251031/d81d59b0/791e0745-4adb-48ab-bbfa-a41fdc427698-1.png?Expires=1762476550&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=c%2BwOXdoB%2BTC4UbgxtKPP%2FSxrZSE%3D)

结论先行：  
👉 *没有原生BSON支持 → 查询语义偏差 → 应用层适配成本陡增。*

### ⚔️ 技术拷问二：协议兼容 ≠ 行为一致
宣传说“支持Mongo Wire Protocol”，听起来很美。但我反手就是一个测试：
```python
# PyMongo连接金仓模拟Mongo服务端
client = MongoClient("kingbase-mongo-proxy:27017")
db.collection.update_one(
    {"user.profile.tags": "AI爱好者"},
    {"$push": {"user.history": {"page": "/llm-guide", "ts": datetime.now()}}}
)
```

你以为这就完了？错。  
当`$push`操作触发时，我发现日志里出现了**隐式锁升级**！原来金仓底层还是基于行锁的关系引擎，每次修改JSONB字段都会加ROW EXCLUSIVE LOCK。而在Mongo中，这是完全无锁的文档级更新。

这意味着什么？  
💥 **高并发写入时，性能雪崩只是时间问题。**

### ⚔️ 技术拷问三：聚合管道去哪儿了？
Mongo最强的不是CRUD，而是**Aggregation Pipeline**。  
看看下面这条典型分析语句：
```javascript
db.logs.aggregate([
  { $match: { "event.type": "click", ts: { $gt: ISODate("2025-04-01") } } },
  { $unwind: "$tags" },
  { $group: { _id: "$tags", count: { $sum: 1 } } },
  { $sort: { count: -1 } }
])
```

金仓怎么搞？翻译成SQL？那得嵌套三层`jsonb_array_elements()`，性能直接掉两档。而且——  
🚫 不支持 `$facet`、`$lookup` 深度嵌套、变量绑定……

所以我说：**所谓“协议兼容”，不过是把INSERT变成insert，find变成select的语法糖罢了。**

![金仓与MongoDB在聚合查询处理上的架构差异，突出金仓缺乏原生Pipeline支持导致性能下降](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/80/20251031/d81d59b0/4c096b59-02b3-4a03-93ca-c6141d6cb4d3-1.png?Expires=1762476551&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=g6fbEYOSdzzaD4Rig8AUST%2BZLcc%3D)

### ⚔️ 技术拷问四：分布式架构不在一个维度
- MongoDB副本集 + 分片集群，天生为水平扩展设计。
- 金仓所谓的“多模融合集群”，其实是主备+读写分离架构，靠共享存储或流复制同步。

更离谱的是，他们吹嘘“RTO<60秒，RPO=0”——那是基于**共享存储方案**！一旦共享盘挂了，整个集群瘫痪。这叫高可用？这叫单点故障集中营！

### ⚔️ 技术拷问五：迁移≠可用，谁能保证线上不出幺蛾子？
最怕的就是那种“测试环境OK，上线即炸”的案例。  
比如某政务系统迁移后出现：
- `$inc` 更新丢失精度（因转为numeric处理）
- TTL索引未生效导致历史数据堆积
- `$regex` 查询响应从5ms飙升至800ms

这些都不是小概率事件，而是**模型映射失真带来的必然代价**。

---

## 二、理性回归：与其谈“替代”，不如讲“协同”

骂归骂，我也承认：金仓在国产化替代浪潮中确实有其战略意义。尤其是在政企、金融等对合规要求极高的场景，KES 提供了一条“可控可审”的数据库路径。

但请记住：  
✅ **可以用 KES 承载轻量级 JSON 应用**  
✅ **可以在非核心系统尝试协议兼容层过渡**  
❌ **但别幻想用它全面接管大型文档业务**

真正合理的架构应该是：

> **MongoDB 做实时分析与弹性业务承载，KES 做事务主库与合规归档，通过 Kingbase FlySync 实现双向同步。**

这才是务实的技术选型，而不是口号式的“全面平替”。

---

## 结语：技术没有国界，但架构必须诚实

我们乐见国产数据库崛起，但也最怕“捧杀”。  
把不适合的场景硬塞进去，最后崩的是整个系统的信任。

下次再有人跟你讲“金仓平替MongoDB”，请你反问一句：

> “那你敢让它跑个百万级并发的用户行为流水写入吗？”  

 silence speaks louder than hype.
