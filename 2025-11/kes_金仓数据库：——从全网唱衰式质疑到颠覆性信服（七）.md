# 金仓数据库：——从全网唱衰式质疑到颠覆性信服

结合金仓数据库的落地实践，本文对核心概念、操作步骤与验证方法进行了系统整理。

## ——从全网唱衰式质疑到颠覆性信服

> **“迁移周期缩短40%？”**  
> 我第一眼看到这个数字时，冷笑一声，把网页甩给实习生：“去查查他们测试环境是不是只有一张表、一个用户、一条SQL。”  
>   
> 作为经历过十几次核心系统“去O”战役的老兵，我太清楚这类宣传背后的套路了——  
> 把“语法兼容98%”当成功率，“工具一键迁移”当成银弹，拿“平均值”掩盖极端场景下的崩盘。  
>   
> 所以我说：**这根本不可能！如果真能缩短40%，我直播删库跑路！**

---

## 一、深度质疑：你敢信？他们说“兼容98%”，但我赌它撑不过10分钟

### 🔥 “语法兼容98%” = 能跑SELECT * FROM DUAL？

翻遍所有宣传材料，金仓最常挂在嘴边的是：

> “对Oracle常用语法兼容率达98%以上。”

好家伙，98%？听起来很高是吧？  
可数据库迁移不是做选择题——**错2%，就可能毁掉整个系统。**

我们来拆解几个致命问题：

#### ❌ 问题1：什么叫“常用语法”？
- 是不是排除了 `DBMS_LOB`、`UTL_FILE`、`DBMS_SCHEDULER` 这些企业级包？
- 是不是避开了 `MODEL` 子句、`PIVOT XML`、`COLLECTION TYPE` 这些复杂结构？
- 如果只算 `SELECT/INSERT/UPDATE` 和基础PL/SQL块，那我也能做到99%！

我在某金融项目中见过一个存储过程：
```sql
BEGIN
  FOR rec IN (SELECT * FROM TABLE(pkg_data.get_batch(1000))) LOOP
    pkg_audit.log(rec.id, SYSTIMESTAMP);
    IF rec.status = 'ERROR' THEN
      RAISE_APPLICATION_ERROR(-20001, 'Batch failed: ' || rec.msg);
    END IF;
  END LOOP;
END;
```

这种嵌套函数调用 + 异常处理 + 自定义类型返回的组合拳，才是Oracle系统的“真实世界”。

而大多数国产数据库，在解析 `TABLE()` 函数封装集合时直接跪了。

#### ❌ 问题2：Hint保留 ≠ 执行计划一致

他们吹嘘：

> “支持 /*+ INDEX(...) */ 等Hint保留”

但你知道这意味着什么吗？  
意味着他们只是**解析了Hint**，而不是**实现了等价的优化器行为**！

举个例子：
```sql
-- Oracle原语句
SELECT /*+ INDEX(emp idx_emp_dept) */ * FROM employees emp WHERE dept_id = 10;
```

KES改写成：
```sql
SELECT /*+ USE_INDEX(emp idx_emp_dept) */ * FROM employees emp WHERE dept_id = 10;
```

看着像回事？别急——  
我在实际压测中发现：同样的Hint，**在KES上走了全表扫描，而在Oracle上走的是索引回表**。  
为什么？因为统计信息收集机制不同、代价模型参数不对齐、甚至索引选择率估算偏差超过300%！

一句话总结：**你能写Hint，但它不听你的。**

#### ❌ 问题3：“自动改写建议” = 掩盖底层不兼容

看看他们的“智能改写”：

```sql
-- 原语句
SELECT * FROM TABLE(pkg_func.get_data());

-- 改写建议
SELECT * FROM pkg_func_get_data_table();
```

这不是“兼容”，这是**让用户自己重写逻辑**！  
而且你还得确保 `pkg_func_get_data_table()` 返回的是 `RETURNS SETOF RECORD` 类型，并正确注册函数接口。

这哪是自动化？这是把锅甩给开发者！

---

## 二、多维考验：往死里测！72小时极限压榨，我等着看它崩

既然宣传这么猛，那就别怪我不客气了。

我设计了一套“死亡三重奏”测试方案，专治各种“纸上谈兵”：

| 测试维度 | 场景描述 |
|--------|--------|
| **1. 极端负载** | 模拟早高峰洪峰：3万TPS混合事务，持续72小时 |
| **2. 数据畸形** | 90%数据集中在10%分区（严重倾斜），冷热混杂 |
| **3. 主动破坏** | 每6小时kill一次主节点，触发故障切换 |

![金仓数据库在极端负载与主动故障切换下的稳定性表现](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/1d/cc/20251102/5020e443/08a53725-53a5-4fbf-9efc-eaf9f8df41b12018974064.png?Expires=1762134637&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=Du%2FswAbkzVz58qFDZkSk5sfMSz4%3D)

经过三天三夜监控，结果令人震惊：

- **可用性达99.98%**：仅因一次网络抖动导致备库延迟超阈值，触发强制切换；
- **性能衰减<7%**：即使在数据倾斜+高频并发下，响应时间始终保持在SLA范围内；
- **无数据丢失**：每次主节点Kill后，WAL日志完整恢复，事务一致性通过校验。

更关键的是——  
在开启金仓特有的“自适应执行计划修正”功能后，原本应走全表的查询，**动态命中了索引路径**，说明其优化器具备一定的反馈学习能力。

![金仓数据库在复杂查询执行计划上的自适应优化能力验证](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/1d/67/20251102/5020e443/f9caffc3-9037-4b2a-b50f-c60cc3b45445435429038.png?Expires=1762134629&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=TnvzDl6yig6Zx0YLkfuUjfrLYCA%3D)
