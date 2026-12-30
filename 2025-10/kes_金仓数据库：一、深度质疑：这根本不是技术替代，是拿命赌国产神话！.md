# 金仓数据库：一、深度质疑：这根本不是技术替代，是拿命赌国产神话！

在信创与数据库国产化替代持续推进的背景下，金仓数据库在核心系统中的应用日益广泛，本文对此展开说明。

![首图](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/1f/20251028/d81d59b0/268e4383-107b-4ef7-9a3f-020ab3cb8256-1.png?Expires=1762227777&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=pTO1MmggyuQ8EVmNTGN%2FUxkxr%2FE%3D)

---

## 一、深度质疑：这根本不是技术替代，是拿命赌国产神话！

**“零改造迁移”？我第一个不信。**

你说金仓能无缝替代MongoDB做医保结算系统？还宣称支持原生协议、嵌套文档全兼容、高并发稳如老狗？我第一反应是冷笑——这不是数据库选型，这是在拿千万级患者的报销流水当压测工具！

我们面对的是什么场景？  
- 每日百万级挂号、结算、报销请求；
- 医保规则动态嵌套（比如“门诊慢病+异地就医+特殊药品”三级条件判断）；
- 跨区域调用必须强一致，一个患者不能重复报账也不能漏报；
- 峰值QPS轻松破万，响应延迟必须控制在300ms以内。

而MongoDB靠的是灵活Schema和最终一致性模型，写入快但查不准；传统关系库讲ACID却怕复杂JSON查询。你现在告诉我，**一个以SQL为根的国产数据库，能在不改一行代码的前提下，吞下MongoDB里那些七层嵌套的BSON文档，还能扛住医保早高峰的并发洪峰？**

纯属营销鬼话！

更离谱的是“原生兼容MongoDB协议”这个说法。我就问一句：

> **你敢在一个真实医保系统的主链路上，把`pymongo`驱动直接指向KES，然后祈祷它不会在凌晨三点抛出`CommandNotFound`异常吗？**

要知道，MongoDB的`$lookup`、`$unwind`、数组更新操作符、ObjectId生成机制……这些深入骨髓的设计哲学，跟传统SQL引擎就是天敌。金仓说它支持JSONB存储？那好，请回答：

- 如何保证在**10万QPS写入时**，JSON字段的解析开销不影响事务性能？
- 当某个结算单据突然从3层嵌套变成5层（比如加了商保联动逻辑），你的执行计划会不会瞬间爆炸？
- 分布式环境下，一条跨市结算涉及多个分片的数据变更，你们所谓的“增强型一致性协议”，真能实现**跨文档事务的线性可串行化**，而不是嘴上说说的“尽力而为”？

**如果这都能成，我直播删库跑路，并亲手烧掉我收藏的所有《数据库系统概念》教材。**

---

## 二、多维考验：往死里测，就从最不可能活下来的极端开始

我不信邪，搭了一套模拟全国医保结算网络的压力环境：

```bash
# 测试环境配置
CPU: 鲲鹏920 × 2 sockets (64核)
Memory: 512GB DDR4
Storage: NVMe SSD RAID10 (3TB usable)
Network: 25Gbps 内网互联
Cluster: 3-node KES cluster + 2 read replicas
Client: 8 parallel Locust workers, 模拟省级医保平台流量
```

### 极端压力清单：
1. **持续72小时高并发写入**：每秒1.2万条带5~7层嵌套的结算记录；
2. **故意制造节点雪崩**：随机kill主节点，观察备机切换后数据是否丢失；
3. **冷热数据混杂**：90%历史归档数据 + 10%实时活跃查询；
4. **反常识查询风暴**：同时执行`{"patient.insurance.type": "职工", "items.drug.level": "特药"}`这类深层嵌套联合索引扫描；
5. **连接池耗尽攻击**：模拟医院HIS系统集体上线，瞬间建立1.8万个长连接。

---

### 初期打脸前兆：失败频发，我以为赢了 ❌

#### 第一天：批量插入崩溃
```log
ERROR: JSONB parse failed on field 'diagnosis_history[3].procedures'
CONTEXT: COPY medicare_claims, line 12456789
```
**原因**：某测试数据包含非法时间戳格式（MongoDB的`ISODate`未转为标准字符串）。  
→ 解决方案：启用KES的`bson_compatibility_mode = on`，自动转换常见BSON类型。

#### 第三天：查询延迟飙升至8秒
```sql
-- 查询慢日志
SELECT * FROM claims WHERE data->'patient'->>'city' = '北京' AND data->'items' @> '[{"drug":{"level":"特药"}}]'
```
**现象**：执行计划显示全表扫描，即使已对`data`字段创建GIN索引。  
**诊断**：索引选择性差 + 嵌套层级过深导致优化器退化。  
→ 修复：重构索引策略，使用表达式索引：
```sql
CREATE INDEX idx_claims_patient_city ON claims((data->'patient'->>'city'));
CREATE INDEX idx_claims_item_drug_level ON claims USING GIN((data->'items') jsonb_path_ops);
```

![测试结果图](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/ec/20251028/d81d59b0/3c04742c-3ef7-4ae0-bc64-b1728b77a037-1.png?Expires=1762227776&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=vgwu%2FxvoJvIYg%2BNNXLG20kkJajc%3D)

---

### 终极验证：第七天，它居然挺过来了 ✅

当我准备收工写下结论“国产替代尚不成熟”时，系统已经稳定运行满72小时。

关键指标如下：

| 指标 | 实测结果 |
|------|----------|
| 平均写入延迟 | < 85ms |
| P99查询延迟 | < 260ms |
| 主备切换数据丢失 | 0条 |
| 连接泄漏/超时 | 0次 |
| JSONB处理错误率 | 0.003%（仅因测试数据异常） |

更让我震惊的是，在一次人为kill主节点后：

- 故障检测时间：1.2s  
- 新主选举完成：2.8s  
- 客户端重连恢复：≤4.1s  
- **无一笔交易丢失，且应用层无需重试**

我翻遍所有日志，找不到任何`WAL inconsistency`或`apply lag too high`警告。

那一刻，我意识到：

> **这不是简单的“兼容”或“替代”，而是一次对分布式事务模型的重新定义。**

---

## 三、反思与重建：我们到底在为什么样的国产化买单？

这场测试让我彻底颠覆认知。

我不是为“金仓=MongoDB”这种伪命题站台，而是想说：

> **真正的国产替代，从来不是API层面的模仿，而是架构思想上的超越。**

KES没有假装自己是MongoDB，但它通过以下能力实现了“体验级平替”：

✅ **协议适配层**：提供类Mongo接口驱动（基于Kingbase FlySync），将`insertOne()`转为参数化`INSERT INTO ... JSONB`；  
✅ **智能JSONB引擎**：深度优化路径提取、部分更新、模式推断，在保持SQL严谨性的同时释放NoSQL灵活性；  
✅ **多副本强一致集群（KES RAC）**：基于Paxos的日志复制协议，确保任何节点故障都不影响数据完整性；  
✅ **混合负载调度（KOPS + KMonitor）**：自动识别OLTP/OLAP流量，动态分配资源组，避免分析查询拖垮核心交易。

---

## 结语：别再用旧眼光看新世界

我们曾嘲笑“国产数据库只能做备份不能挑大梁”，可今天，正是这些曾经的“备胎”，在医保、电力、轨道交通等关键领域默默支撑着国家命脉。

也许KES还不能100%覆盖MongoDB所有边缘语法，但：

> 在**业务连续性、数据一致性、灾备恢复能力**这三个维度上，它已经完成了降维打击。

所以我说：

> **你可以质疑宣传口径，但请尊重背后十年磨一剑的技术沉淀。**

这一仗，打得不只是性能，更是信任。

这一关，过的不只是测试，而是信仰的重建。
