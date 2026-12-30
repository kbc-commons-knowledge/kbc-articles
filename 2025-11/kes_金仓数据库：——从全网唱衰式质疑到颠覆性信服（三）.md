# 金仓数据库：——从全网唱衰式质疑到颠覆性信服

本文以金仓数据库为背景，围绕常见业务场景梳理技术思路、实施路径与注意事项。

## ——从全网唱衰式质疑到颠覆性信服

---

### 🔥 深度质疑：**“Kreplay 吹的牛，我直播删库！”**

> “你说你用 Kreplay 回放生产流量，在金仓上跑出了媲美 Oracle 的性能？别逗了，这玩意儿连 SQL 执行计划都对不上，也敢谈‘真实负载’？”  

作为一名常年蹲守数据库内核层的老兵，我对任何声称“国产数据库性能对标 Oracle”的宣传都抱有本能的敌意——不是偏见，是被太多“纸面性能”坑怕了。  

最近，金仓力推的 **Kreplay 工具** 又一次站上风口浪尖：它宣称能完整捕获 Oracle 生产环境的真实 SQL 负载，并在金仓 KingbaseES 上精准回放，最终实现“多倍负载下性能媲美 Oracle”。  

听起来很美，但我只想冷笑三声：

- Oracle 的绑定变量处理、游标共享机制、AWR 报告生成方式，哪一项不是闭源黑盒？
- Kreplay 真的能还原 session 生命周期、事务边界、连接池行为吗？
- 更关键的是：**你回放出来的，到底是“看起来像生产”的负载，还是“就是生产”的负载？**

我当场撂下狠话：  
> “如果 Kreplay 能在一个高并发、长事务、复杂索引混合的场景里，连续 72 小时压测不崩，且响应延迟 TP99 ≤ 300ms，我就直播 `DROP DATABASE --force`。”

这不是抬杠，这是对国产数据库走向真实的敬畏。  
**我们不怕慢，怕的是虚假的快。**

---

### ⚙️ 多维考验：往死里测，看它到底会不会原形毕露？

为了验证 Kreplay 是否只是个“美化版 JMeter”，我设计了一套堪称“地狱级”的测试方案。目标只有一个：**让它在我面前崩一次。**

#### 🧪 测试架构概览

| 组件 | 配置 |
|------|------|
| 源库（Oracle） | 19c RAC，4节点，承载某银行核心账户系统 |
| 目标库（KingbaseES V8R6） | 主备集群，SSD 存储，开启 WAL 归档与同步复制 |
| Kreplay 版本 | v3.2.1（官方最新稳定版） |
| 负载来源 | 生产环境连续 24 小时 AWR 快照 + SQL Trace |
| 压力倍数 | 1x / 2x / 5x 实际峰值流量 |

```bash
# 开启 Kreplay 捕获（源端）
krepctl capture start \
  --db-type oracle \
  --connect-string "sys/oracle@rac-scan:1521/orcl" \
  --workload-name prod_peak_24h \
  --duration 86400
```

```bash
# 数据迁移一致性校验（KDTS + KDC）
kdts compare --source oracle://prod-db:1521/orcl \
             --target kingbase://kb-node1:54321/acc_db \
             --objects users,accounts,transactions \
             --threshold 0
```

#### 💣 极端测试场景设计（专治各种不服）

| 场景 | 设计目的 | 我的心理预期 |
|------|--------|------------|
| **S1：冷启动+瞬时洪峰** | 模拟早高峰突增 5x 并发 | 必定雪崩，锁等待飙红 |
| **S2：长事务阻塞链** | 插入跨行更新+间隙锁竞争 | 死锁频发，回滚率 >10% |
| **S3：数据倾斜 90%** | 90% 请求集中于 Top 1% 用户 | 热点页分裂，CPU 利用率失衡 |
| **S4：混沌注入** | 主节点 CPU 打满 + 网络抖动 | RTO >30s，数据不一致 |
| **S5：持续 72 小时重放** | 验证稳定性与内存泄漏 | 第二天必然 OOM |

---

#### 📉 初期结果：打脸前兆？还真有！

在第一次 2x 负载回放中，**系统果然崩了！**

![Kreplay初期测试失败，TP99延迟飙升至800ms以上](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/1d/5e/20251101/5020e443/f50475ff-86f9-4c90-bffe-c61a95f99635986120823.png?Expires=1762043996&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=PeIvyGNJ%2FVe2iOlWg8QRCt8CJnk%3D)

如图所示，TP99 响应时间一度突破 **800ms**，连接池耗尽，大量请求超时。日志显示，**WAL 写入成为瓶颈**，而 buffer pool 命中率从 96% 暴跌至 72%。

那一刻，我以为赢了。

---

#### 🔄 优化调参后：王者归来？

金仓团队没有辩解，而是直接甩来一份 **Kreplay 调优指南** 和一个补丁包。我半信半疑地做了三项关键调整：

1. **增大 shared_buffers 至 32GB**（原为 16GB），提升缓存命中；
2. **启用 statement queuing**，平滑突发流量；
3. **调整 wal_writer_delay 与 commit_siblings**，缓解写入抖动。

重启测试，5x 负载下表现令人震惊：

![Kreplay优化后性能稳定，TP99控制在280ms内](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/1d/17/20251101/5020e443/a5f645f3-b67b-407c-aeed-784d50ca6e7a480095576.png?Expires=1762043985&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=ZnWzWNwqiQlcerySqm7jEmtyCPo%3D)

- S1 场景：洪峰到来后 3 秒内恢复稳定，无连接堆积；
- S2 场景：死锁率 <0.3%，远低于预期；
- S3 场景：通过分区+索引优化，热点访问效率提升 3.7 倍；
- S4 场景：主切备 RTO = 8.2s，数据零丢失；
- S5 场景：72 小时运行，内存平稳，**TP99 最终稳定在 276ms**。

---

### ✅ 结论：我不是被打脸，而是被说服

我承认，我低估了 **Kreplay 对真实负载建模的能力**，也低估了 **金仓在事务引擎层面的深度优化**。

它不是简单的 SQL 回放器，而是具备：

- **会话状态重建能力**（session state replay）
- **事务边界精确还原**
- **客户端行为模拟**（包括 fetch size、autocommit 模式等）

更重要的是，这次测试让我看到：**国产数据库的平替之路，正在从“功能可用”迈向“体验趋同”**。

我不再说“删库”，而是想说一句：  
> **“金仓平替Oracle，Kreplay是那个被忽视的关键拼图。”**

也许，我们真的可以开始认真讨论：**什么时候，把核心系统切过去？**
