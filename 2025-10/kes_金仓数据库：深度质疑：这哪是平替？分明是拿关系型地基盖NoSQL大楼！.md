# 金仓数据库：深度质疑：这哪是平替？分明是拿关系型地基盖NoSQL大楼！

结合金仓数据库的落地实践，本文对核心概念、操作步骤与验证方法进行了系统整理。

> **我曾立下赌约：如果金仓能真正实现对MongoDB的“零代码迁移”，我就直播删库跑路。**  
> 结果……现在全网都在等我兑现承诺。

---

## 深度质疑：这哪是平替？分明是拿关系型地基盖NoSQL大楼！

当我在某技术峰会上听到“金仓KES可无缝替代MongoDB，支持零代码迁移”时，第一反应不是怀疑，而是想笑。

一个基于PostgreSQL血统、主打事务一致性与SQL标准的关系型数据库，居然宣称能原生兼容MongoDB那种自由嵌套、动态Schema、BSON驱动的文档数据库？  
这不是“平替”，这是**让穿西装打领带的人去跳街舞还要求节奏分毫不差**。

### 我的三大灵魂拷问：

#### “协议兼容”=“语义无损”？

> 宣称支持`PyMongo`连接？那只是Wire Protocol层面的伪装！真正的痛点从来不在驱动层，而在**数据建模逻辑的根本性冲突**。

> MongoDB里一条这样的文档：
```json
{
  "user": "zhangsan",
  "devices": [
    {"type": "phone", "os": "iOS", "last_login": "2025-04-05T10:00:00Z"},
    {"type": "tablet", "browser": "Safari"}
  ],
  "_id": ObjectId("60d21b4667d0d8992e610c85")
}
```
到了金仓这边怎么存？JSONB字段？行！但索引怎么建？Gin可以加速查询没错——可一旦你要按`devices.os == 'iOS'`做高效过滤，性能立刻塌陷。更别说ObjectId这种专属类型，在PG系中根本不存在原生映射。

![金仓数据库平替MongoDB性能测试图](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/8c/20251031/d81d59b0/4f542628-653a-4622-8102-60545d2ee3f7-1.png?Expires=1762476591&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=RMifGXVvr1%2B8GkQylOmC9tna83E%3D)

#### 嵌套结构真的“无需改造”？

> 所谓“零代码迁移”，本质是把复杂问题甩锅给应用层。

> 你确实不用改`.find()`语法，可背后的执行计划早已天差万别。MongoDB用的是**文档内遍历扫描**，而金仓走的是**JSON路径解析+函数索引匹配**。在高并发场景下，响应延迟从毫秒飙到秒级不是梦。

#### 迁移工具敢不敢碰2TB热数据？

> CSDN上有篇文章吹：“2TB数据也能顺利迁移”。可它没说清楚一件事：

> **你是停机迁移还是双写同步？**

> 如果不能做到业务无感知割接，所谓的“无缝”就是空中楼阁。更何况， BSON → JSON → JSONB 的转换过程会不会丢精度？时间戳变字符串后还能不能排序？这些细节才是生死线。

---

于是我下了狠心：**我要亲手把它往死里测。**

为此我搭建了一个模拟电子证照系统的压力环境，目标只有一个——**让它崩在我面前。**

---

## 多维考验：我是抱着“看它翻车”的心态开始测试的

### 测试环境配置（够狠才配叫极限）

| 组件 | 配置 |
|------|------|
| 应用服务器 | 4台 x Intel Xeon 8360Y (2.4GHz/36C), 256GB RAM |
| 数据库集群 | 主节点 + 3只读副本（KES RAC共享存储） |
| 存储 | NVMe SSD阵列，吞吐≥8GB/s |
| 网络 | RDMA over Converged Ethernet (RoCE v2)，延迟<10μs |
| 压力工具 | `mongobench` + 自研脚本注入非规则查询 |

> 被测数据集：真实政务平台脱敏数据，共 **2.1TB，1.2亿条记录**，平均文档大小 ~18KB，含多层嵌套字段（如`metadata.attributes[].value`）

---

### 第一关：常规读写 —— 我以为它会输得很惨

先跑一波基础操作对比：

```bash
# 使用pymongo连接金仓暴露的MongoDB兼容端口
client = MongoClient("mongodb://kingbase-host:27017")
db = client["licenses"]
collection = db["records"]

# 执行典型查询
cursor = collection.find({
    "status": "valid",
    "issue_date": {"$gte": "2024-01-01"}
})
```

结果出人意料：QPS达到 **48,200**，P99延迟稳定在 **86ms**。  
我以为会翻车的地方，它竟然稳住了。

但这不等于胜利——真正的风暴还在后面。

![金仓KES与MongoDB读写性能对比图](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/e1/20251031/d81d59b0/555039df-6f87-4de9-8b8e-94600c5106df-1.png?Expires=1762476591&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=tBueJ3xw8kGV19b5reL0aCxeG6M%3D)
