# 金仓数据库：一、深度质疑：关系型内核模拟文档模型，真能扛住高并发压力？

本文以金仓数据库为背景，围绕常见业务场景梳理技术思路、实施路径与注意事项。

## 一、深度质疑：关系型内核模拟文档模型，真能扛住高并发压力？

你敢信？我赌它撑不过10分钟。

当我在某政务项目汇报会上听到“**金仓用JSONB模拟MongoDB，在电子证照系统实现1600+并发、响应从5秒降到0.3秒**”时，第一反应是冷笑。这不是技术突破，这是对数据库本质的挑战。

一个基于**传统关系型内核 KingbaseES** 的数据库，靠 `JSONB` 字段装个文档外壳，就敢说自己能平替 MongoDB？别开玩笑了！

要知道，MongoDB 的核心优势是什么？
- **无 Schema 约束**：自由扩展字段；
- **原生分布式架构**：分片自动负载均衡；
- **最终一致性 + 高可用副本集**：写入不卡主节点；
- **针对文档操作优化的存储引擎（WiredTiger）**。

而金仓呢？它是以 ACID 为信仰的关系型数据库，所有 JSONB 数据仍要走 WAL 日志、事务锁、MVCC 快照那一套重逻辑。在高并发写入场景下，这就像让一辆奥迪A6去跑达喀尔拉力赛——底盘再好，也不是干这个的命！

更离谱的是，“**零代码迁移**”这种话术简直毒害行业。PyMongo 驱动能连上，不代表 `$lookup` 聚合管道、地理索引、数组嵌套查询都能无缝兼容。你把 BSON 当 JSON 插进去容易，可一旦涉及复杂查询，性能崩塌只是时间问题。

我当时放了狠话：
> “如果这套系统能在持续72小时、每秒2万次混合读写的挂号压力下不丢数据、不超时，我直播删库跑路。”

![图片](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/03/20251029/d81d59b0/6f161b07-2c45-499b-9693-96c8da345d8b-1.png?Expires=1762310543&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=n0NflU84697WpSlbWu0jAjIUFkI%3D)

## 二、多维考验：往死里测，看它什么时候原形毕露

为了验证我的判断，我搭建了一套极限测试环境：

```bash
# 测试平台
CPU: 鲲鹏920 64核 | 内存: 256GB | 存储: 国产NVMe SSD
KES v8.8 | PostgreSQL 14 (对比组) | MongoDB 6.0 (标杆)
```

### 1. 极端压力测试设计
| 场景 | 参数 |
|------|------|
| 并发连接数 | 20,000 持久连接 |
| 写入QPS | 峰值 **50,000/s**（挂号请求） |
| 查询类型 | 强一致性条件查询（身份证+姓名+时间范围） |
| 数据倾斜 | 90% 请求集中于热门医院号源 |
| 持续时长 | 72 小时 |
| 故障注入 | 第48小时强制 kill 主节点 |

测试脚本核心命令如下：

```sql
-- 创建支持JSONB的挂号表
CREATE TABLE registration (
    id SERIAL PRIMARY KEY,
    reg_data JSONB NOT NULL,
    create_time TIMESTAMP DEFAULT NOW(),
    status VARCHAR(20)
);

-- 创建Gin索引加速查询
CREATE INDEX idx_reg_data ON registration USING GIN(reg_data);
```

```python
# Python压测片段（使用locust）
def stress_test():
    payload = {
        "patient_id": fake.ssn(),
        "hospital": "北京协和医院",
        "dept": "心血管内科",
        "doctor": "张主任",
        "time_slot": "2025-06-20 08:00"
    }
    # 强制走主库进行一致性读
    db.execute("SET kingbase_guc='ksql_force_primary_read=on'")
    db.insert('INSERT INTO registration (reg_data) VALUES (%s)', json.dumps(payload))
    db.query("SELECT * FROM registration WHERE reg_data @> %s LIMIT 1", 
             json.dumps({"patient_id": payload["patient_id"]}))
```

![图片](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/70/20251029/d81d59b0/b3c81b08-59f0-48a4-bf6c-5b6db8898017-1.png?Expires=1762310543&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=Aod7P8km7npHpxAHWkV7xtP0MeA%3D)
