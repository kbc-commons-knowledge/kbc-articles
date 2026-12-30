# 金仓数据库：深度质疑：你们说“多模融合”，我只看到“缝合怪架构+性能坟场”

在信创与数据库国产化替代持续推进的背景下，金仓数据库在核心系统中的应用日益广泛，本文对此展开说明。

> **作者：一名曾放话“谁用金仓替换MongoDB，我就直播删库跑路”的毒舌技术老兵**

---

## 深度质疑：你们说“多模融合”，我只看到“缝合怪架构+性能坟场”

去年10月，在某信创闭门会上，一位厂商代表拍着胸脯宣称：“**金仓KES已经能完美平替MongoDB，多模融合、零代码迁移、性能不降反升。**”

我当场冷笑三声，把杯子往桌上一磕：

> “**你敢让金仓去扛电商大促级的高并发文档写入？敢让它处理90%热点数据倾斜的嵌套查询？如果真行，我当场直播删库，从此退出技术圈！**”

不是我偏激，而是见过太多“国产替代”打着“自主可控”的旗号，实则拿关系型内核硬塞JSON字段，再披一层“多模”的皮，就敢说自己是NoSQL杀手。

**真相是什么？**

- MongoDB的核心优势：**灵活Schema + 高吞吐写入 + 嵌套文档原生支持 + 分布式横向扩展能力**
- 而传统RDBMS哪怕加了`JSONB`类型，本质还是在B-tree索引上做文章——一旦涉及深度嵌套、动态字段、高频更新，性能断崖式下跌几乎是必然。

所以当金仓说它能“平替MongoDB”，我的第一反应是：

> 这不是创新，这是**用语法糖包装的妥协；不是替代，是拿事务一致性换来的性能棺材板**！

我甚至翻出他们官网文档里的示例SQL：
```sql
SELECT * FROM tb_process_data 
WHERE payload @> '{"step_info": {"current_step": "painting"}}';
```

呵。一个`@>`操作符就想搞定MongoDB的`$elemMatch`和`$regex`混合查询？  
等你面对百万级嵌套数组、带模糊匹配的复合条件时，这句SQL会慢到让你怀疑人生。

**结论先行：多模融合 = 关系型底座 + 文档接口 + 自嗨式宣传话术。**

我赌它撑不过10万QPS的混合负载测试。

---

## 多维考验：往死里测，看它是涅槃重生，还是原形毕露

为了验证我的判断，我搭建了一套极限压测环境，目标只有一个：**把它逼到崩溃边缘，看看有没有反转的可能。**

### 测试环境配置（够狠才配叫POC）

| 组件 | 配置 |
|------|------|
| 数据库 | KES V9.7（启用JSONB + GIN索引） |
| 硬件 | 3节点集群，每节点 64核/256GB RAM/4TB NVMe SSD |
| 对比对象 | MongoDB 6.0 Replica Set（同配置） |
| 测试工具 | YCSB-Custom + 自研嵌套查询压力发生器 |
| 数据模型 | 模拟智能制造场景：设备传感器日志（含嵌套结构） |

```bash
# 创建测试表（官方推荐方式）
CREATE TABLE sensor_logs (
    id SERIAL PRIMARY KEY,
    device_id VARCHAR(64),
    log_time TIMESTAMP DEFAULT NOW(),
    payload JSONB NOT NULL
);

-- 建立GIN索引加速检索
CREATE INDEX idx_payload_gin ON sensor_logs USING GIN(payload);
```

### 场景一：常规读写对比（温和开局）

先来点“友好”的基准测试。

| 场景 | 写入吞吐（TPS） | 平均延迟 |
|------|------------------|----------|
| MongoDB | **89,200** | 1.8ms |
| 金仓（初始） | 67,500 | 3.2ms |

✅ **打脸前兆1：差距存在，但没崩盘。**

虽然金仓落后约24%，但在可接受范围内。考虑到其ACID保障更强，这个结果还能忍。

但我还没发力。

---

### 场景二：极端压力测试 —— 混合负载地狱模式

这才是重头戏。

#### 设定规则：
- 70% 写入（动态嵌套结构）
- 20% 简单查询（`payload->>'temp' > '80'`）
- 10% 复杂查询（三层嵌套 + 数组遍历 + 正则模糊）

并且引入**90%数据倾斜**：

![金仓平替MongoDB性能对比图 - 数据倾斜下QPS趋势](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/25/20251031/d81d59b0/0becd0e4-8f78-40d0-9aa7-84af6e6d49a9-1.png?Expires=1762476701&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=UhWJMJafq4dQlO6kb2PLWjkiva0%3D)

![金仓与MongoDB在高并发嵌套查询下的延迟对比](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/78/20251031/d81d59b0/99c3b3cb-afca-4329-919b-ebe7290bc9b8-1.png?Expires=1762476702&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=zTkv9XVIGUUXiZyTNRAU%2FZ7sGfM%3D)
