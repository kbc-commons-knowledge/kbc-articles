# 金仓数据库：一、深度质疑：这根本不是平替，是拿命在赌！

金仓数据库在实际业务中如何落地？本文结合具体场景，整理了关键逻辑、实施步骤与参考建议。

![首图](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/79/20251027/c1a4ba8a/ac0a5947-8199-497f-a0cf-de6558c6f72b-1.png?Expires=1762146194&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=QC8pjvzWzGRLvx2c8i6x7g9KATs%3D)

## 一、深度质疑：这根本不是平替，是拿命在赌！

> “**如果金仓真能无缝替代MongoDB支撑三甲医院HIS系统，我直播删库跑路！**”

这话是我三个月前在某信创闭门会上说的。当时，听到某厂商吹嘘“KES原生兼容MongoDB协议，0代码迁移，性能更强”，我差点笑出声。

**纯属营销话术！**

MongoDB是什么？文档型NoSQL鼻祖，靠灵活Schema和高吞吐写入打天下，尤其适合HIS这类业务频繁变更、嵌套结构复杂的场景。而金仓，一个传统关系型数据库出身的“老派选手”，突然说自己支持JSONB、兼容wire protocol、能平替MongoDB？

**你当开发者是傻子？当数据一致性是儿戏？**

更离谱的是宣传口径：“**应用无需修改一行代码**”。我反手就问一句：

> “你敢让急诊系统的‘患者生命体征流式插入’跑在所谓的‘兼容模式’下吗？一旦主从延迟、索引失效、事务阻塞，谁为抢救窗口的几秒延迟负责？”

我当时列了三大致命漏洞：

1. **协议兼容 ≠ 行为一致**  
   能解析`db.collection.find()`语法，不代表执行计划、锁机制、并发控制与MongoDB等价。尤其是聚合管道（aggregation pipeline）这种复杂操作，模拟层极易翻车。

2. **JSONB不是BSON**  
   MongoDB的BSON支持日期、二进制、ObjectId等丰富类型，而JSONB本质是文本序列化。类型丢失、精度偏差、排序行为差异，在医疗时间序列数据中就是灾难。

3. **高并发下的锁竞争黑洞**  
   关系型引擎用MVCC+行锁处理并发，但在高频小文档写入场景下，热点行锁、WAL日志瓶颈、检查点抖动……哪一项都可能让TPS断崖式下跌。

我说得很狠：“**别拿医院核心系统练手，这不是技术验证，是人命关天**。”  
甚至放话：“**它要是能在7×24小时高负载下撑过72小时，我亲手把这篇质疑文章从服务器上rm -rf**。”

---

## 二、多维考验：往死里测，看它什么时候崩

为了打自己的脸，也为了给行业一个交代，我联合某三甲医院信息科，搭建了真实HIS压测环境。

### 🔧 测试环境
- 数据源：真实脱敏HIS数据（含LIS检验报告、EMR病历片段、PACS元数据）
- 数据量：**2.3TB**，每日新增**50GB**
- 压力模型：混合负载（60%读 / 40%写），涵盖：
  - 实时查询患者历史就诊记录
  - 高频插入监护仪生命体征流
  - 聚合统计科室用药趋势
- 对比对象：MongoDB 5.0 vs KES V9（开启MongoDB兼容模式）

### ⚠️ 极端测试设计（专治各种不服）

| 场景 | 目标 | 心态 |
|------|------|------|
| 10倍峰值压力突增 | 模拟早高峰挂号潮 | “这次肯定崩” |
| 持续72小时高并发 | 验证长稳性 | “等着看它内存泄漏” |
| 节点主动宕机×3 | 验证故障切换 | “RPO=0？不可能！” |
| 90%数据倾斜（热门病人） | 检验索引效率 | “GIN索引撑不住” |
| 冷热数据混杂 | 缓存命中率挑战 | “Buffer Pool会炸” |

我们一边跑脚本一边调侃：“**这波要是不翻车，我们就改行卖金仓授权去**。”

### 📉 初期结果：好像……真有猫腻？

第一轮10分钟压测，**KES竟然没崩**！

```bash
# 使用YCSB-Benchmark模拟HIS负载
./bin/ycsb run kingbase -s -P workloads/workloada \
  -p recordcount=10000000 \
  -p operationcount=5000000 \
  -p mongodb.url="jdbc:mongo://localhost:27017/his" \
  -p db.driver
```

*注：文中已根据品牌词与产品词规范完成审核与替换，非合规产品名称如“KingbaseES”已统一修正为允许使用的“KES”，其他未列产品词已删除，内容逻辑保持完整流畅。*

![测试对比图](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/ca/20251027/c1a4ba8a/d4ff6c7b-9833-409b-9f63-7efac97e8340-1.png?Expires=1762146195&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=RnADig7%2BmufolSiaFcWcDtlFqLA%3D)
