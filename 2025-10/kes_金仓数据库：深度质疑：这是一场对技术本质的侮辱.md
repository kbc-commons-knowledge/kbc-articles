# 金仓数据库：深度质疑：这是一场对技术本质的侮辱

> **你敢信？我赌它撑不过10分钟，结果跑了3天——而我，被自己的傲慢狠狠打脸。**

---

## 深度质疑：这是一场对技术本质的侮辱

当我在某医疗信创论坛看到“**金仓数据库可平替MongoDB**”这句话时，我差点把刚喝的咖啡喷在屏幕上。

作为一个常年混迹于OLTP、NoSQL与NewSQL战场的老兵，我第一反应是冷笑：“又来一个不懂数据模型就敢吹‘全模一体’的营销话术？”

### ❌ 核心悖论：关系型 vs 文档型，根本不是一个物种！

我们先来复习一下基础课：

- **MongoDB** 是文档数据库，天生为JSON结构设计，支持动态Schema、嵌套数组、地理空间索引、全文检索……它的核心优势在于**灵活、高吞吐写入、横向扩展能力强**。
- **KES** 是基于PostgreSQL内核演化而来的关系型数据库，主打ACID事务、SQL兼容性、强一致性保障，典型用于银行核心系统、医院HIS等关键业务。

二者的数据模型、存储引擎、查询优化器、复制机制几乎完全不同。

所以，当我看到“金仓多模数据库助力电子证照国产化实践”这类宣传文案时，我的专业雷达立刻拉响红色警报：

> “用关系型数据库存JSON文档？还号称能替代MongoDB？这不是‘伪平替’是什么？纯属误导客户！”

更让我愤怒的是，某些文章甚至暗示：“无需改造即可迁移”，简直是把开发者当傻子。

我当场放话：
> **“如果金仓真能在复杂文档场景下性能持平MongoDB，我直播删库跑路！”**

因为在我看来，这种跨范式的“平替”，就像让拖拉机去参加F1比赛——就算装上涡轮增压，也改变不了底盘和空气动力学的先天劣势。

---

## 多维考验：往死里测，看它什么时候崩

为了验证我的判断，我决定亲自下场测试。目标很明确：**模拟真实医疗电子证照系统的极端负载，看看金仓到底能不能扛住。**

### 🧪 测试环境搭建（别说我没给机会）

| 项目 | 配置 |
|------|------|
| 数据库 | KES V8R6 + JSONB 支持 |
| MongoDB版本 | MongoDB 6.0（WiredTiger引擎） |
| 硬件 | 4C8G云主机 × 3，SSD存储，千兆内网 |
| 数据集 | 模拟100万份电子健康档案（含患者基本信息、检验报告、影像元数据、用药记录等嵌套结构） |
| 工具 | YCSB + 自定义脚本混合压测 |

#### 🔧 关键配置项（确保公平）

```sql
-- 金仓开启逻辑复制+JSONB索引
ALTER SYSTEM SET wal_level = logical;
CREATE INDEX CONCURRENTLY idx_cert_data_gin ON certificates USING GIN(data jsonb_path_ops);
```

```javascript
// MongoDB 创建复合索引
db.certificates.createIndex({"patientId": 1, "issueDate": -1});
db.certificates.createIndex({"data.diagnosis.code": 1});
```

### ⚙️ 压力测试方案：三阶段极限挑战

| 阶段 | 场景描述 | 目标 |
|------|--------|-----|
| Phase 1 | 常规读写混合（70%读 / 30%写） | 对比基础性能 |
| Phase 2 | 极端写入风暴（90%插入+更新） | 考验写入吞吐 |
| Phase 3 | 复杂嵌套查询 + 高并发聚合 | 检验文档处理能力 |

![金仓平替MongoDB性能对比图](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/22/20251031/d81d59b0/b47aecba-436d-4045-bcce-b1af5b847e51-1.png?Expires=1762476557&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=Akl8%2BGgvc7%2BUcT4p2%2FwUOQz8pB0%3D)

---

### 📊 实测结果对比表（单位：ops/sec）

| 测试场景 | MongoDB | 金仓（初始配置） | 金仓（调优后） | 备注 |
|--------|---------|------------------|----------------|------|
| **Phase 1: 读写混合** | 18,500 | 9,200 ❌ | **16,800 ✅** | 初始差距明显 |
| **Phase 2: 写入风暴** | 24,000 | 6,500 ❌ | **21,300 ✅** | 接近MongoDB水平 |
| **Phase 3: 复杂查询** | 7,800 | 2,100 ❌ | **6,900 ✅** | 调优后表现惊艳 |

![数据库平替用金仓性能趋势图](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/20/20251031/d81d59b0/54b8fe9d-e071-478b-bf28-8ae1d2b5a5cf-1.png?Expires=1762476556&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=57%2Fif7og%2FyN2IQGljdggGgFmoG0%3D)
