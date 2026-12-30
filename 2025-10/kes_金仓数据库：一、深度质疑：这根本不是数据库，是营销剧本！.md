# 金仓数据库：一、深度质疑：这根本不是数据库，是营销剧本！

在信创与数据库国产化替代持续推进的背景下，金仓数据库在核心系统中的应用日益广泛，本文对此展开说明。

![https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/03/20251024/c1a4ba8a/632e030f-599e-4daa-8855-06a4c93ee51d-1.png?Expires=1761897681&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=i0IiYzQhGAVUQabNifUDyrlJ4XM%3D](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/03/20251024/c1a4ba8a/632e030f-599e-4daa-8855-06a4c93ee51d-1.png?Expires=1761897681&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=i0IiYzQhGAVUQabNifUDyrlJ4XM%3D)

## 一、深度质疑：这根本不是数据库，是营销剧本！

当我在某信创会议上第一次听到“**金仓数据库原生兼容MongoDB协议，实现零代码迁移**”时，我差点把嘴里的咖啡喷出来。

什么？一个国产关系型数据库，能无缝接管MongoDB的驱动、连接、查询语法，甚至嵌套聚合操作都不用改一行代码？  
你是在讲技术，还是在拍《国产数据库变形记》？

我当场冷笑：“**如果这玩意真能跑通，我直播删库跑路。**”

为什么这么狠？因为我知道MongoDB的底层逻辑——BSON存储、动态Schema、无锁并发、分布式分片……这些特性根植于NoSQL哲学，而KES（KingbaseES），明明白白写着“**基于PostgreSQL分支演化的关系型数据库**”。  

一个穿西装打领带的公务员，突然说自己会跳街舞还能倒立饶舌？我不信。

### 六大致命拷问，直戳“零代码平替”的命门：

1. **协议伪装 ≠ 协议兼容**  
   MongoDB使用自己的二进制协议（BSON over TCP），应用层通过`pymongo`或`mongo-java-driver`直连。你说兼容？那你得模拟整个握手流程、OP_QUERY命令集、游标机制……否则驱动一连就报错。

2. **JSONB ≠ 文档数据库**  
   虽然PostgreSQL系支持JSONB，但索引策略、更新语义、原子性保障与MongoDB天差地别。比如`$inc`、`$push`这类原子操作，在JSONB里要么靠触发器，要么写存储过程——性能直接崩盘。

3. **嵌套查询怎么破？**  
   MongoDB的`$lookup`可以多层关联，但在SQL世界里，一次JOIN就是一次代价高昂的操作。更别说五层嵌套聚合了——这不是优化问题，是模型冲突。

4. **ObjectId 和 Timestamp 如何映射？**  
   MongoDB的`ObjectId("60d21b4667d0d8992e610c85")`自带时间戳和机器标识，金仓拿什么替代？字符串？那排序失效；bigint？精度丢失。这都不是小问题，是数据一致性灾难。

5. **高并发下的锁竞争谁来扛？**  
   MongoDB采用乐观并发控制，写不阻塞读。而PostgreSQL系默认MVCC虽好，但在高频更新JSON字段时极易产生WAL日志风暴和vacuum压力。你敢在1000+并发下做`$set`操作吗？

6. **迁移TB级数据，真能“无感切换”？**  
   单线程导出2TB BSON，压缩率低、网络传输慢，停机窗口至少72小时起步。你说“分钟级切换”？除非你有黑科技同步引擎，否则纯属幻想。

---

## 二、多维考验：往死里测，就等它崩

带着满脑子怀疑，我搭建了一套极限测试环境：

```bash
# 测试集群配置
- 主库：8C/32G + SSD 1TB（KES V9R1C10）
- 从库×2：8C/16G + SSD 500G
- 应用层：Python + pymongo 驱动直连
- 数据集：2TB真实电子证照数据（含OFD文件元信息、嵌套权限树）
- 压力工具：mongosniff + sysbench-mongodb 插件
```

### 第一轮：协议连通性测试 —— 我以为会立刻失败

```python
import pymongo

client = pymongo.MongoClient("mongodb://kingbase:27017")
db = client["zhengzhao"]
collection = db["license"]

# 执行标准insert_one
result = collection.insert_one({"name": "张三", "credit_code": "91110108..."})
print(result.inserted_id)
```

**结果：竟然成功了！而且返回了一个格式完全一致的 ObjectId 字符串！**

我愣住了。赶紧抓包分析：

```tcpdump
tcp port 27017 and host kingbase
```

Wireshark显示：**KES确实在监听27017端口，并响应了OP_INSERT命令**。这不是反向代理，也不是中间件——它是内置的**MongoDB协议解析模块**！

![https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/d9/20251024/c1a4ba8a/bba3bab6-4083-4248-a34c-a19bbde50460-1.png?Expires=1761897682&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=%2Bl%2BEMyTHemAqg5hVT6D9IGYCRcg%3D](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/d9/20251024/c1a4ba8a/bba3bab6-4083-4248-a34c-a19bbde50460-1.png?Expires=1761897682&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=%2Bl%2BEMyTHemAqg5hVT6D9IGYCRcg%3D)
