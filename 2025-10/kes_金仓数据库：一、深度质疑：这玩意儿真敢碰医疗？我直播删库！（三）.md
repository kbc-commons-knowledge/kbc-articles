# 金仓数据库：一、深度质疑：这玩意儿真敢碰医疗？我直播删库！

本文以金仓数据库为背景，围绕常见业务场景梳理技术思路、实施路径与注意事项。

---

## **一、深度质疑：这玩意儿真敢碰医疗？我直播删库！**

你敢信？一个国产数据库，号称能用 `JSONB` 硬扛三甲医院的**多层嵌套电子病历系统**，还要在强一致性下支撑“危急值”实时告警——一旦患者指标异常，必须毫秒级触发医生端弹窗。而它用的不是专用文档引擎，而是基于 PostgreSQL 血统的 **KES（金仓）**？

我第一反应是冷笑三声。

这不是技术突破，这是拿命开玩笑！

要知道，医疗 EMR 系统是什么场景？  
- 每秒上千次并发写入（医嘱、护理记录、检验结果）；  
- 数据结构极度嵌套（患者 → 就诊 → 检查 → 影像报告 → 随访计划）；  
- 强一致性要求（两个医生同时修改同一份危急值不能冲突）；  
- 审计合规铁律（任何一条篡改都可能吃官司）。

现在你说：我把 MongoDB 的灵活文档模型，塞进一个关系型底座里，靠 `JSONB + GIN索引` 来扛？

更离谱的是，“零代码迁移”——应用层直接走 MongoDB 驱动连接金仓，发 `insert({name: "张三"})` 也能成功？

**纯属营销鬼话！**

协议解析、语义映射、事务封装、异常对齐……哪一环不是深水区？你以为 BSON 转 JSONB 是无损平移？那 ObjectId 呢？Timestamp 呢？`$lookup` 聚合查询呢？

别忘了，关系型数据库的核心是 ACID 和 MVCC，每一次写都要过 WAL 日志、锁管理、检查点刷新。高并发下，光是一个 `ShareLock on tuple` 就能让响应飙到 **5秒以上**。

而你要告诉我，在抢救场景中，这个延迟是可以接受的？

我当场在朋友圈放狠话：

> “如果金仓真能在三级医院 EMR 系统里撑过 72 小时高并发压测，且 P99 < 100ms，我直播删库跑路！”

![图片](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/04/20251029/d81d59b0/f23fda3c-f897-4d9e-8040-ada4073a1617-1.png?Expires=1762310380&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=wxGHiRqa9eVoCST0lJmMAwg0vTA%3D)

---

## **二、多维考验：往死里测，就等它崩**

为了验证我的判断，我和团队搞了一波极限测试。

### 🔧 测试环境（全国产化栈）

```bash
CPU: 鲲鹏920 × 2 (64核/颗)
Memory: 512GB DDR4
Storage: 国产 NVMe SSD RAID10
OS: 统信UOS Server20
DB: KES V9R1C10（开启MongoDB兼容模式）
```

### ⚔️ 极端测试设计：专挑最要命的场景下手

| 场景 | 描述 |
|------|------|
| **协议兼容性** | 使用原生 `pymongo` 驱动直连金仓，执行 insert/update/delete/aggregates |
| **数据模型复杂度** | 模拟真实病历：3层嵌套 JSONB，含数组、子文档、时间戳 |
| **高并发写入** | 持续 10万 QPS 写入压力，持续 72 小时 |
| **热点行更新** | 模拟多个医生同时修改同一患者的“危急值”字段 |
| **节点雪崩恢复** | 主节点强制 kill，观察备库切换时间 & 数据一致性 |
| **冷热混合负载** | 90% 写 + 10% 复杂路径查询（如 `data->'labs'->'results'->0->'value'`） |

### 📉 初期打脸前兆：果然翻车了？

前 30 分钟，日志炸了：

```log
LOG: process 12345 still waiting for ShareLock on transaction 67890 after 1000 ms
CONTEXT: COPY patients, line 1234567: {"patient_id": "P20250401", "visits": [...]}
```

QPS 掉到了 3.2万，P99 延迟飙升至 **820ms**！

我冷笑：“看吧，我就说撑不住……”

但

![图片](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/36/20251029/d81d59b0/3baf30a7-8fa7-42bd-8f57-4bbe1b306bb9-1.png?Expires=1762310383&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=LDOnHD35hHbn7auqTJKn6X%2Fq%2BDw%3D)
