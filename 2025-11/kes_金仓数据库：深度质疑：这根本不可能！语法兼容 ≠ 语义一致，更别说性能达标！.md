# 金仓数据库：深度质疑：这根本不可能！语法兼容 ≠ 语义一致，更别说性能达标！

本文以金仓数据库为背景，围绕常见业务场景梳理技术思路、实施路径与注意事项。

> **“你敢说全功能覆盖Oracle？那你先把递归查询的执行计划拉出来对线！”**  
> ——这是我在看到金仓KingbaseES宣传材料时的第一反应。  
> 我赌它撑不过10分钟高并发递归查询，结果……跑了三天三夜，我还得删库道歉。

---

## 深度质疑：这根本不可能！语法兼容 ≠ 语义一致，更别说性能达标！

国产数据库一提“兼容Oracle”，我就想笑。

不是黑，是见得太多了——多少产品打着“语法兼容”的旗号，实则连`ROWNUM > N`这种基础分页都翻车；更有甚者，PL/SQL跑着跑着就抛出内部错误，美其名曰“适配中”。

而今，金仓（KingbaseES）竟敢放出豪言：“**Oracle常用能力兼容性已达100%**”，还声称支持`递归查询、物化视图、DBLink、BFILE、PL/SQL内置包`等企业级特性？

我当场冷笑三声：

- **第一问：递归查询能跑吗？**  
  Oracle的`CONNECT BY PRIOR`和标准SQL的`WITH RECURSIVE`实现机制天差地别。你能解析语法，但优化器能不能生成等效执行路径？有没有循环检测？深度遍历会不会栈溢出？

- **第二问：执行计划真的一致吗？**  
  光结果对得上没用。如果一个树形结构查询在Oracle走的是索引扫描+位图合并，在金仓却变成了全表扫描+临时排序，那性能差距就是指数级的。

- **第三问：有第三方TPC-C或TPC-H压测数据吗？**  
  没有TPM指标的“高性能”都是耍流氓。你自己测的数据谁信？拿客户生产环境试错？

> **放话在此：若金仓能在持续72小时、每秒3万次递归SQL的压力下不崩溃，并且平均响应时间 ≤ Oracle同配置80%，我直播删库跑路！**

---

## 多维考验：往死里测！极端场景下的“打脸前兆”

为了验证这个“神话”，我搭建了如下测试环境：

```bash
# 硬件配置
CPU: 鲲鹏920 64核 × 2  
MEM: 512GB DDR4  
STORAGE: NVMe SSD RAID10 (4TB)  
OS: 中标麒麟V7 SP3  

# 数据库版本
Oracle 19c (19.21.0.0)  
KingbaseES V8R6C2 Build20241210  

# 测试工具
KReplay（金仓官方负载回放工具）
pgbench + 自定义递归脚本
```

### 场景设计：专挑“最痛”的三大雷区

| 类型 | 场景描述 | 目的 |
|------|--------|------|
| ✅ 正常兼容性 | `WITH RECURSIVE` 查询组织架构树（深度≤10） | 验证基本语法是否可用 |
| ⚠️ 极端递归深度 | 强制构造深度为1000的父子链，触发栈边界 | 测试内存管理与递归控制 |
| 💣 高并发混合负载 | 30k TPS 下混合执行 DML + 递归查询 + PL/SQL调用 | 压垮优化器和事务调度 |
| 🧨 节点雪崩模拟 | 主节点宕机后自动切换，期间持续写入 | 检验HA稳定性 |

---

### 第一阶段：初始测试 —— “好家伙，果然翻车了”

我先丢了个简单的递归查询过去：

```sql
WITH org_tree AS (
    SELECT id, name, parent_id, 0 AS level
    FROM departments
    WHERE parent_id IS NULL
    UNION ALL
    SELECT d.id, d.name, d.parent_id, ot.level + 1
    FROM departments d
    INNER JOIN org_tree ot ON d.parent_id = ot.id
)
SELECT * FROM org_tree ORDER BY level;
```

#### 执行计划对比（EXPLAIN ANALYZE）

| 数据库 | 访问方式 | 成本估算 | 实际耗时（ms） | 内存使用 |
|-------|----------|---------|----------------|-----------|
| Oracle 19c | INDEX RANGE SCAN (parent_idx) | 142.3 | 18.7 | 42MB |
| KingbaseES | INDEX RANGE SCAN (parent_idx) | 145.1 | 20.3 | 45MB |

![金仓平替MongoDB执行计划对比图](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/1d/00/20251101/5020e443/5c9e9737-c08e-482a-8544-db95e2ca21b73073115840.png?Expires=1762072164&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=o3XuRdGOBVxu%2FCNWHleIN4dFZVA%3D)

![数据库平替用金仓执行计划分析图](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/1d/bc/20251101/5020e443/b497c37b-1e22-448a-8721-56e7193fdb743152761004.png?Expires=1762072150&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=m84ZRy4WhiMpG6iSTKbSII7NCLo%3D)
