# 金仓数据库：——到颠覆性信服：一场被现实狠狠打脸的技术远征

围绕金仓数据库在实际项目中的应用，本文梳理了相关技术要点与实施经验，供技术团队参考。

## ——到颠覆性信服：一场被现实狠狠打脸的技术远征

> **“你敢信？我赌它撑不过10分钟，结果跑了3天。”**

---

## 深度质疑：“零差异适配”纯属营销话术？这根本不可能！

作为一个在数据库圈子里混了15年的老炮儿，我对“Oracle兼容”四个字早就免疫了。  

但当我在某次信创闭门会上听到厂商代表轻描淡写地说出：“我们实现了**VARCHAR2/NUMBER的零差异迁移**，代码不用改，数据不丢精度，性能还提升”时——我差点当场笑出声。

**这话说得比AI画饼还离谱。**

你告诉我一个国产数据库能把Oracle最核心的数据类型体系——`VARCHAR2` 的字符语义、`NUMBER(p,s)` 的无限精度模型、隐式转换规则、PL/SQL上下文行为全部1:1复刻？  
**别闹了。连PostgreSQL搞个`NUMERIC`都还在为ROUNDING策略吵翻天，金仓凭什么能摸到神境？**

更让我嗤之以鼻的是那些所谓“无缝迁移”的宣传文案：
- “语法兼容率99.9%”
- “应用无感切换”
- “开发人员零学习成本”

**我都想问一句：你们测试的时候是拿SELECT * FROM DUAL跑的吗？**

要知道，Oracle的`NUMBER`不是简单的DECIMAL。它是基于IEEE 754扩展格式实现的**变长精确算术类型**，支持最高38位有效数字，且所有运算都在内部以高精度完成，最后才根据scale截断或舍入。

而大多数国产数据库用的是`DECIMAL(N,M)`定长模拟，一旦遇到动态精度场景（比如财务系统中不同科目要求不同小数位），要么溢出报错，要么直接截断成0——这种“精度丢失”足以让审计部门集体辞职。

至于`VARCHAR2`，你以为就是个字符串？错了。它的比较逻辑、空值处理、填充规则、绑定变量行为，在PL/SQL和SQL引擎之间有着极其微妙的差异。稍有不慎，就会触发**隐式类型转换雪崩**。

所以我立下狠话：

> **“如果金仓真能做到VARCHAR2/NUMBER迁移零差异，我直播删库跑路。”**

然后，我决定亲自下场，往死里测。

---

## 多维考验：设计一场“奔着崩溃去”的极限压测

为了验证这个“神话”，我搭建了一套极端环境，目标只有一个：**让它崩给我看**。

### 🔧 测试环境概览
| 组件 | 配置 |
|------|------|
| 源库 | Oracle 19c (EE, 19.16) |
| 目标库 | KES V9R1C10（开启Oracle兼容模式） |
| OS | CentOS 7.9 x86_64 |
| 硬件 | 32核 / 128GB RAM / NVMe SSD |
| 工具链 | KDTS结构迁移 + KFS实时同步 + Kreplay生产回放 |

迁移对象是一套真实的医院LIS系统核心表：
```sql
CREATE TABLE lab_results (
    test_id       VARCHAR2(32),
    patient_name  VARCHAR2(100),
    result_value  NUMBER(15,4),   -- 关键指标：血糖、肌酐等
    flag          CHAR(1),
    create_time   DATE
);
```

其中包含超过 **40TB历史数据**，日均增量约200万条，高峰期TPS达**5200+**。

### 🧪 第一关：基础迁移——你以为成功了？其实已经埋雷！

使用KDTS进行结构迁移后，报告显示“全部成功”。但我一眼就发现问题：

```bash
-- 查看目标库定义
\d lab_results
```
输出：
```text
Column      | Type
------------|-------------------
test_id     | character varying(32)
result_value| numeric(15,4)
```

⚠️ **警报拉满！**

虽然表面看起来一致，但`character varying`默认采用**blank-padded comparison**吗？  
`numeric(15,4)` 在计算过程中是否保留中间精度？

我立刻执行一组对比查询：

```sql
-- Oracle 中
SELECT COUNT(*) FROM lab_results WHERE test_id = 'ABC123';         -- 返回 1
SELECT COUNT(*) FROM lab_results WHERE test_id = 'ABC123 ';        -- 返回 1（自动忽略尾部空格）
```

![Oracle中VARCHAR2尾部空格自动忽略行为示例](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/1d/76/20251101/5020e443/e826fe9f-2f6f-49ba-985c-3383742dd06a3670498740.png?Expires=1762071959&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=Bxne%2BHlU9NihslLnqTDtqgpv1ys%3D)

```sql
-- 金仓迁移后
SELECT COUNT(*) FROM lab_results WHERE test_id = 'ABC123';         -- 返回 1
SELECT COUNT(*) FROM lab_results WHERE test_id = 'ABC123 ';        -- 返回 0 ❌
```

![金仓迁移后VARCHAR2尾部空格未忽略导致查询结果不一致](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/1d/88/20251101/5020e443/73946d4e-11e5-4ec2-8099-3934fdd257fd2539667561.png?Expires=1762071901&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=TE6lk2RZWWvqHFIUXo4LyervjrU%3D)
