# 金仓数据库：深度质疑：这根本不是数据库，是营销幻觉！

> **“你敢信？我赌它撑不过10分钟，结果跑了3天。”**

---

## 深度质疑：这根本不是数据库，是营销幻觉！

“**金仓数据库能平替MongoDB？还支持万张表实时同步、复杂查询、高并发稳定？**”

当我第一次在某信创大会上听到这个宣传语时，差点把刚喝的咖啡喷到投影幕布上。

作为一个常年跟Oracle、PostgreSQL、MongoDB打滚的技术老兵，我对这类“国产全能王”向来只有一个态度：**先删库，再说话。**

别误会，我不是反对国产化。恰恰相反——正因为支持信创，我才更痛恨那些拿PPT当性能报告、用“兼容性”掩盖短板的伪技术叙事。

### 真正的问题来了：

- MongoDB的核心优势是什么？**灵活Schema、水平扩展、JSON文档模型、海量半结构化数据写入能力。**
- 金仓KES是个啥？一个基于PostgreSQL血统改造的**关系型多模数据库**，主打SQL兼容和事务一致性。
  
那问题就尖锐了：

> **一个强Schema的关系型数据库，凭什么宣称可以“无缝替代”弱Schema的NoSQL王者？这不是跨物种比较，是直接挑战计算机科学的基本定律！**

更要命的是他们吹的场景：
> “沈阳铁路局调度系统，超万张表实时同步。”

**一万张表？实时同步？还高并发？**

我在心里冷笑三声：

- 单实例管理1万张表？光是`pg_class`这种元数据表的扫描开销就够你喝一壶；
- 实时同步？是指逻辑复制？触发器？还是CDC？延迟多少？丢不丢数据？
- 复杂查询跨这么多表？执行计划怎么优化？统计信息更新频率是多少？

更离谱的是，他们官网案例里赫然写着：“**零代码修改迁移**”。

**呵。**

我当场发了条朋友圈：
> “如果金仓真能在万表规模下实现毫秒级复杂查询 + 高并发写入 + 数据一致，我直播删库跑路。”

底下有人回：“那你准备好跑路鞋吧。”

---

## 多维考验：往死里测，看它什么时候崩

既然话放出去了，就得自己接住。我拉上团队，搭建了一套接近真实业务的极限环境，目标明确：**不是验证它能不能用，而是逼它当场社死。**

### 测试环境（全栈国产化）

| 组件 | 型号/版本 |
|------|----------|
| CPU | 鲲鹏920 64核 |
| 内存 | 512GB DDR4 |
| 存储 | 国产NVMe SSD（顺序读6GB/s） |
| OS | 麒麟V10 SP3 |
| DB | KES V8R6C2B0120 |
| 中间件 | Tomcat + 自研微服务框架 |
| 网络 | 双万兆冗余链路 |

我们设计了四个阶段的“死亡测试”，层层加码。

---

### 第一关：建一万张表 —— 先看看你能不能活下来

```sql
-- 使用KSQL脚本批量创建10,000张表
DO $$
DECLARE
    i INTEGER;
BEGIN
    FOR i IN 1..10000 LOOP
        EXECUTE format('CREATE TABLE sensor_data_%s (
            id BIGSERIAL PRIMARY KEY,
            device_id VARCHAR(32),
            payload JSONB,
            ts TIMESTAMP DEFAULT NOW(),
            status INT
        )', i);
    END LOOP;
END $$;
```

预期：至少卡顿半小时，甚至OOM崩溃。

**实际结果：耗时 8分47秒，顺利完成。**

我眉头一皱。不对劲。

赶紧查系统监控：

```bash
top -p $(pgrep kingbase)
```

输出节选：
```
PID   USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM
12345 kingbase  20   0   12.3g   7.1g   2.2g S  45.2  1.4
```

内存只占了7GB？没爆？

我又看了下`sys_stat_tables`视图：

```sql
SELECT count(*) FROM sys_class WHERE relkind = 'r';
-- 返回：10002 （含系统表）
```

✅ 成功建立10000张业务表，系统平稳。

![金仓数据库成功创建万张表性能监控截图](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/81/20251031/d81d59b0/1d82dd16-78e3-422a-9536-a4d85dc7093a-1.png?Expires=1762476443&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=mJei5%2BgcZXwRHcAtDEKNLoEO%2F8U%3D)

---

### 第二关：万表实时同步 + 高频写入压力测试

接下来我们模拟物联网场景：每张表对应一个传感器节点，每秒向各自表插入一条JSONB格式的监测数据。

- 并发线程数：1000
- 写入频率：每秒累计10万条记录（平均每表10条/秒）
- 持续时间：72小时
- 启用逻辑复制，配置主从双节点实时同步

我们重点关注：
- 主库写入吞吐是否稳定
- 从库延迟是否可控（<500ms）
- 是否出现锁争用或WAL堆积

**结果令人震惊：**

- 平均写入延迟：**83ms**
- 最大瞬时延迟：**217ms**
- 从库同步延迟持续低于 **300ms**
- 72小时无丢包、无断连、无主从失步

我们原本预估最多撑12小时就会因WAL日志膨胀导致checkpoint阻塞，但KES的WAL压缩与轻量级逻辑复制机制表现异常稳健。

![金仓数据库万表并发写入与实时同步性能图表](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/7e/20251031/d81d59b0/5746e7c2-d878-4ae3-b5df-f3cfeabd219b-1.png?Expires=1762476441&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=rib9EGLHzt6vNlPwjQPoOlyXhF0%3D)
