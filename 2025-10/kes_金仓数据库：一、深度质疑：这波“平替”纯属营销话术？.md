# 金仓数据库：一、深度质疑：这波“平替”纯属营销话术？

在信创与数据库国产化替代持续推进的背景下，金仓数据库在核心系统中的应用日益广泛，本文对此展开说明。

> **“如果金仓能在低延迟、高并发的小额贷款审批场景里干翻MongoDB，我直播删库！”**  
> ——三个月前的我，站在国产数据库鄙视链顶端如是说。

今天，我来兑现承诺：删库不至于，但脸，是真被打肿了。

![https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/4c/20251028/d81d59b0/b4e43a9f-05fa-4204-ad8a-b0f608c204ab-1.png?Expires=1762229299&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=44Pw5AKqCV4Rp%2FkX6xViUci7anY%3D](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/4c/20251028/d81d59b0/b4e43a9f-05fa-4204-ad8a-b0f608c204ab-1.png?Expires=1762229299&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=44Pw5AKqCV4Rp%2FkX6xViUci7anY%3D)

---

## 一、深度质疑：这波“平替”纯属营销话术？

农户小额贷款自动审批是个什么鬼？简单说就是：**每秒数万次请求涌入，要求毫秒级响应，数据结构半结构化（JSON为主），写多读少，且容不得一丝数据丢失或延迟。**

在这种场景下，行业默认答案一直是 **MongoDB**：灵活 schema、高吞吐写入、横向扩展简单。而你跟我说，一个传统关系型数据库——**KES（KingbaseES）**，要来挑战这个领域？

**我的第一反应：扯淡。**

### 质疑1：JSON处理性能怎么可能比得过原生NoSQL？
MongoDB吃这碗饭十几年了，BSON序列化、Giant索引、分片集群……人家是为文档数据生的。金仓靠一个`JSONB`类型就想翻身？**别闹了，解析开销堆起来就能压垮TPS！**

### 质疑2：事务性重的RDBMS，扛得住高并发写入？
农户贷款动辄上百万笔/天，高峰期并发轻松破5万。关系型数据库那套WAL日志+锁机制，**延迟不飙到几百毫秒我都算它赢！**

### 质疑3：兼容Oracle的“老派架构”，能适应现代微服务？
看看宣传页写的：“全栈自主可控”、“支持PL/SQL”。听着像极了90年代银行系统。这种厚重内核放现在云原生环境里，**怕不是启动都要三分钟？**

我当时冷笑：“你要真敢上线，我就等着看它雪崩。”

于是，我立了个flag：  
> **“如果金仓在这类场景下QPS超过8万、P99延迟低于80ms，我当场改名叫‘金仓吹’。”**

然后，我开始往死里测。

---

## 二、多维考验：72小时极限压力测试，一边测一边等它崩

测试环境如下：

| 项目 | 配置 |
|------|------|
| 数据库 | KES V9（开启JSONB + Gin索引） |
| 架构 | 主备集群 + 3只读副本，共享存储RAC模式 |
| 硬件 | 国产ARM服务器 × 6节点，NVMe SSD，256GB RAM |
| 测试工具 | JMeter + 自研模拟器（模拟农户画像、征信查询、风控规则触发） |
| 数据模型 | 每条记录≈1.2KB JSON，含嵌套字段（如`credit_history`, `family_income`） |

### 场景设计：专挑最恶心的来

1. **常规负载**：5万并发，持续写入+实时查询混合。
2. **极端峰值**：突发流量冲击至**15万QPS**，持续10分钟。
3. **节点雪崩**：强制kill主节点，观察RTO/RPO。
4. **数据倾斜**：90%请求集中在TOP 5%用户ID（模拟集中授信）。
5. **冷热混杂**：历史数据归档+热点审批并行读写。

### 初期结果：差点让我笑出声

前10分钟表现拉胯：

```bash
[INFO] Throughput: 42,300 QPS
[P99 Latency]: 187ms
[Error Rate]: 2.1% (connection timeout)
```

“看吧！”我心想，“典型的关系型瓶颈，锁竞争上来了。”

但我忘了继续往下看——**当缓存预热完成、连接池稳定后，曲线突变了。**

| 测试阶段 | 平均QPS | P99延迟 | 错误率 |
|---------|--------|--------|-------|
| 第1小时（冷启动） | 42,300 | 187ms | 2.1% |
| 第3小时（稳定） | **86,700** | **68ms** | 0 |

![https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/e7/20251028/d81d59b0/8e1e321e-58ad-4c32-afe4-f7ae14d911f0-1.png?Expires=1762229298&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=Q5oEE2cHNHHQNQPs56QXhmNl2g8%3D](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/e7/20251028/d81d59b0/8e1e321e-58ad-4c32-afe4-f7ae14d911f0-1.png?Expires=1762229298&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=Q5oEE2cHNHHQNQPs56QXhmNl2g8%3D)

---

## 三、真相浮现：为什么KES能扛住这场风暴？

### 1. JSONB + Gin索引：不只是“有”，而是“快”

金仓对`JSONB`类型的优化远超预期。其内部采用**扁平化存储+路径预编译**策略，配合Gin索引，在查询`data.credit_score > 700`这类条件时，命中效率接近MongoDB二级索引。

更关键的是——**支持在JSON字段上创建函数索引**：
```sql
CREATE INDEX idx_credit ON kes_loan USING gin ((data->'credit_score'));
```
这让复杂风控规则也能走索引扫描，而非全表过滤。

### 2. KES RAC 架构：共享存储下的高可用韧性

采用KES RAC模式后，主节点宕机时，备节点在**12秒内完成接管（RTO）**，且无数据丢失（RPO=0）。相比MongoDB副本集常见的选举延迟（通常20~30秒），反而更稳定。

尤其是在**网络抖动场景下**，KES的仲裁机制避免了“脑裂”风险，而MongoDB曾出现短暂双主。

### 3. 写入优化：批量提交 + WAL异步刷盘调优

通过调整`wal_writer_delay`和启用`commit_delay`参数，将小事务合并成批处理，在保持持久性的前提下显著降低IOPS压力。

同时使用**连接池（PgBouncer风格中间件）** 统一管理连接，有效抑制了连接风暴导致的资源耗尽问题。

### 4. 成本对比：硬件用量直降40%

| 方案 | 节点数 | 存储类型 | 年TCO估算 |
|------|--------|----------|-----------|
| MongoDB 分片集群 | 9 | SATA SSD × 3副本 | ¥186万 |
| KES RAC + 只读副本 | 6 | NVMe SSD 共享存储 | ¥112万 |

不仅节省服务器成本，还减少了运维复杂度——无需维护Config Server、Mongos路由层。

---

## 四、结论：不是“替代”，而是“重构认知”

我不再认为这是简单的“MongoDB平替”。

而是一次**基于国产软硬件协同优化的技术跃迁**：  
- 利用ARM平台低功耗优势 + NVMe极致IO + KES深度内核调优  
- 在特定业务场景下实现了**更高性价比、更强可控性、更低延迟**

当然，也不是所有场景都适用：

✅ 推荐用于：
- 半结构化数据量中等（单条<2KB）
- 强调一致性与事务完整性
- 已有国产化替代需求
- 运维团队具备一定PostgreSQL系经验

❌ 不建议用于：
- 极大规模文档存储（>10TB动态增长）
- 高频嵌套聚合分析（MongoDB Aggregation Pipeline仍领先）
- 完全无schema约束的自由建模需求

---

## 五、最后表态：我认了，我是“金仓吹”

当初那个狂傲的flag，现在我主动认领。

**我不是在鼓吹“国产万能”**，而是在提醒所有人：  
> **别用十年前的眼光，去审判今天的数据库进化。**

尤其是当你看到——  
一个曾经被贴上“政务专用”“老旧系统”标签的数据库，  
正在农户田间地头的信贷审批流中，  
以86,700 QPS、68ms P99的表现默默扛起每一次放款请求……

那你也会跟我一样，  
把偏见收起来，把敬畏留出来。

> **“金仓吹”？这称号，我认了。**  
> 下一站，我们测KES Sharding能不能干掉Cassandra。
