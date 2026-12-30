# 金仓数据库：第一阶段：深度质疑 —— “这根本不可能！”

本文以金仓数据库为背景，围绕常见业务场景梳理技术思路、实施路径与注意事项。

> “一个数据库，搞定关系、文档、向量与AI。”

这是金仓KES V9 2025打出的最响亮口号。厂商宣称其已实现**全模型统一引擎**，无需数据迁移、无需异构拼接，即可完成跨模态联合查询分析。

说实话，刚看到这宣传时，我的第一反应是冷笑：

> **“又来？PostgreSQL套壳+插件堆叠，也敢叫‘一库统管’？”**

作为一个被MongoDB写崩过、被Redis雪崩拖死、被向量检索卡到怀疑人生的DBA老兵，我对这种“大一统”叙事向来嗤之以鼻。  
**你告诉我一个单实例能扛住OLTP高写入 + JSON频繁更新 + 向量ANN搜索 + AI推理调度？**

**我当场放话：**
> “如果这玩意能在72小时压力测试中不崩、不慢、不丢数据，我直播删库跑路！”

但接下来的7天，我被现实狠狠打脸了。

不是因为它不行——而是因为，在某些场景下，它居然……**超预期地行。**

本文将完整还原这场从“全网唱衰”到“被迫信服”的心路历程。  
我们将用**极端压力测试+反常识设计+真实日志证据**，揭开金仓KES多模架构的真实底色。

---

## 第一阶段：深度质疑 —— “这根本不可能！”

### 🧨 质疑1：基于PG的扩展，本质是“缝合怪”？

金仓KES官方明确表示其内核源于PostgreSQL。虽然做了大量定制优化，但底层仍是WAL + Heap Storage + MVCC那一套。

而它的所谓“多模融合”，实际上是通过以下方式实现：
- **JSON/文档模型** → 基于`jsonb`类型和GIN索引
- **向量模型** → 集成HNSW或IVFFlat插件（类似pgvector）
- **AI能力** → 内嵌规则式查询重写器 + 统计学习型执行计划建议模块

乍看很先进，细想全是隐患：

```sql
-- 官方示例：联合查询用户行为与画像向量
SELECT u.name, d.embedding <-> '[1.2, 0.8, ...]' AS dist
FROM users u, user_profiles d
WHERE u.id = d.user_id AND u.last_login > NOW() - INTERVAL '1 day'
ORDER BY dist LIMIT 10;
```

这个SQL看着优雅，实则埋雷三重：
1. `embedding <->` 触发近似最近邻搜索（ANN），计算开销巨大；
2. JOIN发生在关系表与向量表之间，涉及跨模态数据扫描；
3. 全部走同一个缓冲池、共享同一份WAL日志。

💥 **我的断言：只要并发上来，内存必炸，I/O必堵，主备延迟直接起飞！**

更别说那个所谓的“AI优化器”——查了文档才发现，它连代价模型都没重构，只是在 planner 上加了几条启发式规则。  
**这不是AI，这是if-else包装机！**

---

### 🧨 质疑2：混合负载就是灾难现场？

我们模拟某电商平台的核心社交功能：
- 用户动态流（JSONB存储评论、点赞）
- 商品推荐（向量化用户偏好）
- 交易订单（标准关系表）

按照传统架构，应拆分为：
```
MySQL (订单) + MongoDB (动态) + Milvus (向量)
```

而KES说：“不用拆，全塞进去就行。”

好啊，那我就试试看。

#### 测试环境搭建
```bash
# 硬件配置
CPU: 16核 Intel Xeon 8360Y @ 2.4GHz  
RAM: 64GB DDR4  
SSD: 1TB NVMe (Samsung PM9A1)  
Network: 10GbE  

# 软件版本
KES V9 2025 Build 20250418
Shared Buffers = 16GB, WAL Size = 4GB, Max Connections = 500
```

#### 模拟工作负载
| 模型 | 操作 | QPS |
|------|------|-----|
| 关系模型 | 订单插入 | 2,000 |
| 文档模型 | 动态点赞更新 | 1,500 |
| 向量模型 | 用户偏好向量写入 | 800 |
| 查询混合 | 联合推荐查询 | 600 |

![金仓KES多模架构压力测试QPS监控图，展示关系、文档、向量与混合查询在持续运行中的性能表现](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/ae/20251031/d81d59b0/69d9ed02-e23a-4ac5-bd29-335ccb182ccd-1.png?Expires=1762499647&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=z7Oshy4Q3eskI8BxHKCJ2Fs3ftg%3D)

![金仓KES资源使用监控图，显示CPU、内存、IOPS及主备延迟在高负载下的稳定趋势](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/27/20251031/d81d59b0/6825be98-56be-420c-b775-e284be094898-1.png?Expires=1762499647&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=VAQALm9Ut5vfa618bCJzjXpEP9w%3D)
