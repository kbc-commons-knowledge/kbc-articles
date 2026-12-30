# 金仓数据库：深度质疑：国产多模？文档兼容？别拿PPT忽悠人！

在信创与数据库国产化替代持续推进的背景下，金仓数据库在核心系统中的应用日益广泛，本文对此展开说明。

> **“如果它真能扛住工业级写入+复杂查询，我直播删库跑路。”**  
> ——这是我三个月前，在看到“金仓KingbaseES平替MongoDB”宣传时的第一反应。

---

## 深度质疑：国产多模？文档兼容？别拿PPT忽悠人！

你敢信？一个关系型数据库，号称能无缝替代 MongoDB，还吹什么“零代码迁移”、“协议级兼容”、“JSONB高性能存储”？这不是典型的**国产数据库营销三件套**吗？

作为一个常年怼厂商白皮书、靠压测打脸存活的技术老炮，我直接冷笑三声：

- **MongoDB 的核心优势是 schema-free + 高吞吐写入 + 嵌套文档查询**。
- 而传统关系库呢？表结构死板、事务锁重、JSON 查询慢如爬虫。
- 现在你说有个“多模融合”的东西，既能 ACID 又能灵活存 JSON，还能比 MongoDB 快？

**这根本不可能！**

更离谱的是，某篇案例说：“某车企日均8000万条设备上报数据，峰值15万TPS，成功从 MongoDB 迁到金仓。”  
好家伙，这是要把整个工业物联网的数据洪峰塞进一个国产数据库里？

我当场立下赌约：
> “**只要这个场景下，金仓在持续72小时高并发混合负载中不崩、延迟不超过MongoDB的120%，我就把生产库rm -rf /*。**”

我不是为了黑而黑，我是真的不信——  
**直到我自己动手往死里测了一遍。**

---

## 多维考验：我把金仓当“压力玩具”，结果它把我干服了

### 测试目标
验证金仓 KingbaseES 是否能在以下极端条件下，稳定支撑物联网典型负载，并与 MongoDB 做性能对比：

| 维度 | 目标 |
|------|------|
| 数据模型 | 设备日志（时序）+ 设备档案（嵌套JSON）共存 |
| 写入压力 | 持续72小时，平均10万TPS，峰值15万TPS |
| 查询负载 | 复杂聚合、冷热混查、90%数据倾斜 |
| 架构挑战 | 节点雪崩恢复、主从切换、长尾延迟 |

测试环境如下：

```bash
# 硬件配置
3节点集群：每节点 64C/512G RAM/4TB NVMe SSD
OS: CentOS 7.9
Network: 25GbE
```

---

### 场景一：模拟工业IoT写入风暴（10万TPS持续冲击）

先上狠招——**模拟某新能源工厂风机群实时上报传感器数据**，每条包含温度、振动、电压等字段，外加设备元信息（嵌套JSON），总大小 ~1.2KB。

#### MongoDB 方案设计
```javascript
db.device_logs.insertOne({
  deviceId: "turbine_001",
  timestamp: ISODate("2025-04-05T10:00:00Z"),
  metrics: { temp: 72.3, vibration: 0.45, voltage: 220 },
  metadata: { model: "WT-3000", location: "Gobi Desert", firmware: "v2.1.0" }
})
```
索引：`{deviceId: 1, timestamp: -1}`

#### 金仓方案设计
```sql
CREATE TABLE device_logs (
    id BIGSERIAL PRIMARY KEY,
    device_id VARCHAR(32) NOT NULL,
    ts TIMESTAMPTZ NOT NULL,
    payload JSONB,
    metrics_temp FLOAT4,
    metrics_vibration FLOAT4,
    -- 其他提取字段用于高频查询
    INDEX idx_device_ts (device_id, ts DESC),
    INDEX idx_payload_gin USING GIN (payload)
);
```

> 📌 关键点：使用 **JSONB + 列存提取 + GIN 索引**实现“半结构化+高性能”平衡。

启动写入压测工具（基于YCSB定制）：

```bash
./bin/ycsb load kingbase -s \
  -P workloads/workloada \
  -p recordcount=100000000 \
  -p operationcount=0 \
  -p fieldcount=1 \
  -p insertproportion=1.0 \
  -p mongodb.url=mongodb://mongo
```

![金仓KingbaseES在10万TPS持续写入下的吞吐表现，展现稳定高吞吐能力](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/4d/20251030/d81d59b0/9df8316f-5e47-4e27-95ae-d189d1c85a5a-1.png?Expires=1762409866&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=DKFEB1xRW70e45xeiKP2cNLT0tk%3D)

![MongoDB在相同写入负载下的性能曲线，显示初期波动后趋于平稳](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/b4/20251030/d81d59b0/e20cbf04-021a-4d75-afc3-a4a28acdb093-1.png?Expires=1762409866&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=s%2FUif3Ql2m2VbKG9Wppi8fzmUXo%3D)
