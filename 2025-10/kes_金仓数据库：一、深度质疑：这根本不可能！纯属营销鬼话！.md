# 金仓数据库：一、深度质疑：这根本不可能！纯属营销鬼话！

围绕金仓数据库在实际项目中的应用，本文梳理了相关技术要点与实施经验，供技术团队参考。

---

## 一、深度质疑：这根本不可能！纯属营销鬼话！

> **“如果金仓真能在不改一行代码的前提下，扛住每秒5万次嵌套写入 + 复杂路径查询，我直播删库跑路！”**

这话是我三个月前，在某信创评审会上拍桌说的。当时PPT上写着：“金仓KES支持‘三低一平’无缝替代MongoDB”，还配了张“零代码迁移”的示意图——**我差点把嘴里的茶喷出来**。

### ❌ 疑问一：文档型 vs 关系型，这不是平替，是自残！

MongoDB靠的是什么？  
- 动态Schema自由扩展  
- BSON原生序列化高效存储  
- WiredTiger引擎的LSM优化写入  
- 原子级嵌套字段更新（如 `$inc`）  

而金仓呢？一个基于PostgreSQL血统的关系型数据库，主打JSONB字段模拟文档结构。问题来了：

> **每次更新 `{stock: {total: 100, locked: 20}}` 这种嵌套对象，是不是得先把整个JSONB解析成树、修改后再序列化回写？那锁粒度岂不是从“文档级”放大到“行级甚至表级”？I/O翻倍，MVCC版本爆炸，WAL日志直接堵死！**

更别说那些高频使用的 `findAndModify` 操作。迁到SQL里难道靠触发器+事务包住？吞吐量怕是要掉到个位数。

![金仓KES JSONB嵌套更新性能瓶颈分析图](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/aa/20251031/d81d59b0/3f559bb2-e983-4e3e-8d84-ee5a330ca123-1.png?Expires=1762476392&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=JvDbq3bCkc%2Fku2k7Sp5B%2FspmdCU%3D)

### ❌ 疑问二：“协议兼容”=中间件代理？延迟翻倍没商量！

所谓“原生兼容MongoDB Wire Protocol”，听着玄乎。但我知道底层逻辑：

> **pymongo发个insert() → 金仓先解析BSON → 转成INSERT INTO tbl(payload JSONB) → 执行 → 再包装成Mongo响应格式返回。**

光这一来一回，网络栈多走三层，延迟至少翻倍。别跟我谈什么“优化”，这是命门！

而且——  
- ObjectId怎么映射？用UUID代替？那你时间局部性没了！  
- Timestamp类型如何对齐？精度丢失谁负责？  
- $lookup、$graphLookup这种聚合操作，你GIN索引撑得住吗？

厂商从不公布“复杂路径查询延迟随并发增长曲线”。为什么？**怕暴露短板呗！**

![金仓KES与MongoDB协议转换层延迟对比测试结果](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/eb/20251031/d81d59b0/4b8f6db9-5951-4970-b70d-0366bc2e4702-1.png?Expires=1762476392&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=LoLPwIyXiCxrF1RMn5e%2F2jF4UDs%3D)

### ❌ 疑问三：读写分离集群能扛10万QPS？主从延迟就是定时炸弹！

宣传页写：“支持1600+连接，读写分离架构轻松应对峰值”。

可现实是：
- 写请求集中在主库 → WAL刷盘瓶颈立刻暴露
- 从库靠物理复制追日志 → 网络抖动一下延迟飙升
- 复杂聚合压到从库 → 内存爆满，查询雪崩

尤其在高并发库存扣减这类强一致场景，任何延迟都会导致超卖。所谓的“双轨并行+KFS同步”，听着稳妥，实则是**数据撕裂陷阱**。

> 用户A下单成功，MongoDB端锁定库存；  
> KFS同步延迟500ms；  
> 此时用户B查金仓侧库存 → 看到未扣减状态 → 再次下单 → 同一份资源被两次扣减！

这不是性能问题，是业务灾难。

---

## 二、多维考验：往死里测！72小时极限压榨，就等它崩

既然话已出口，那就用数据说话。

我们搭建了一套模拟运营商客户画像系统的测试环境，专挑最恶心的场景下手。

### 🔧 测试环境配置

| 组件 | 配置 |
|------|------|
| CPU | 鲲鹏920 ×2 sockets (64核) |
| 内存 | 512GB DDR4 |
| 存储 | 国产NVMe SSD RAID10 |
| 网络 | 25Gbps Intra-Cluster |
| 操作系统 | 统信UOS Server |
| 数据库 | KES V9R1C10（开启MongoDB兼容模式） |
| 客户端 | 8台Locust Worker，模拟真实流量 |

### 📦 数据模型设计（高度嵌套，平均深度4层）

```sql
CREATE TABLE user_profile (
    id VARCHAR(32) PRIMARY KEY,
    payload JSONB,
    create_time TIMESTAMP DEFAULT NOW(),
    update_time TIMESTAMP DEFAULT NOW()
);
```
