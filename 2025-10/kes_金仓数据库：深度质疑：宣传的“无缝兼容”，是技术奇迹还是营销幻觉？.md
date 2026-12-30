# 金仓数据库：深度质疑：宣传的“无缝兼容”，是技术奇迹还是营销幻觉？

在信创与数据库国产化替代持续推进的背景下，金仓数据库在核心系统中的应用日益广泛，本文对此展开说明。

> **“你敢信？我赌它撑不过10分钟，结果跑了3天——而我的脸，早已被打成了马赛克。”**

---

## 深度质疑：宣传的“无缝兼容”，是技术奇迹还是营销幻觉？

“**金仓KES支持大小写不敏感模式，完美兼容Oracle语法，迁移无需改代码。**”

这话我在官网、白皮书、PPT里看了不下二十遍。每次看到都忍不住冷笑：**这玩意儿真要能“无缝兼容”，那猪都能上树了。**

我们搞数据库的谁不知道？大小写敏感性不是个配置开关，它是**数据库内核的行为契约**。一旦你在初始化时没选对，后期补救？轻则性能打折，重则语义错乱。

更离谱的是，金仓官方文档一边说“`show enable_ci;` 返回 on 表示大小写不敏感”，一边又轻描淡写地提了一句：“**全大写的对象名会被自动转为小写。**”

好家伙，这不就是典型的“**伪兼容**”吗？

我当场立下flag：

> **如果这种‘默认转小写’的机制能在复杂场景下做到真正的无缝兼容，我直播删库跑路！**

为什么这么狠？因为我知道，**表面省事的背后，往往藏着深不见底的坑。**

比如：
- 开发者写了 `SELECT * FROM USER_INFO;`
- 数据库悄悄把它变成 `SELECT * FROM user_info;`
- 看似没问题？但如果系统里已经有 `User_Info` 呢？
- 或者应用层缓存了元数据大小写，突然发现查不到表了呢？

这不是兼容，这是**在给未来埋雷**。

而且从测试反馈来看（[CSDN博客](https://blog.csdn.net/sxdtzhp/article/details/148949292)）：
> “1、全大写的表名转为全小写,其它情况保持原状。2、如果oracle中同时存在全大写与全小写的表名,则无法迁移。”

翻译一下：**你得先确保源库没有大小写冲突，否则滚蛋。**

这叫哪门子“无缝”？这叫“条件反射式兼容”。

我一度认定：**金仓所谓的“兼容”，不过是把问题从DBA身上转移到了DBA身上——只是换了个姿势背锅而已。**

---

## 多维考验：往死里测，看它到底会不会崩

为了验证我的判断，我决定亲自下场，设计一套“地狱级”测试方案。

目标只有一个：**逼出这个“大小写转换机制”的真实代价。**

### 测试环境简述
- KES V8R6（启用了 `--enable-ci`）
- 初始化参数：`enable_ci = on`（即大小写不敏感）
- 源库模拟 Oracle：混合大小写对象 + 全大写SQL
- 工具链：KDTS 迁移 + JMeter 压测 + 自研 SQL Rewriter

---

### 场景一：常规迁移 —— 初步打脸

我用 KDTS 把一个包含 500+ 张表的 Oracle 库迁移到 KES，其中：
- 30% 表名为全大写（如 `EMPLOYEE`）
- 10% 表名为驼峰（如 `UserInfo`）
- 60% 为小写（如 `user_login_log`）

迁移前我预判：**至少一半失败，尤其是大小写冲突的表。**

结果呢？

```bash
# 查看表数量
sys_dba_tables WHERE owner = 'TEST';
```

输出：**500 张表全部存在，无报错。**

WTF？

继续查：

```sql
SELECT table_name FROM sys_dba_tables WHERE table_name = 'EMPLOYEE';
-- 无结果

SELECT table_name FROM sys_dba_tables WHERE table_name = 'employee';
-- 有结果
```

原来如此！**所有全大写表都被转成了小写。**

但应用连接池配置的是 `EMPLOYEE`，怎么办？

测试应用发起查询：

```java
String sql = "SELECT * FROM EMPLOYEE WHERE id = ?";
// 驱动层未做任何处理
```

→ **执行成功！返回数据正常！**

什么鬼？驱动没改，SQL 没改，居然通了？

深入抓包和日志才发现：**KES 在解析阶段就做了统一归一化处理——所有标识符先转小写再匹配。**

![金仓KES解析阶段统一归一化处理流程图，展示SQL语句中的标识符如何被自动转换为小写并完成匹配，体现其大小写不敏感的核心机制](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/b5/20251031/d81d59b0/7f86e6bb-2035-4062-9e20-eeb9466f11a5-1.png?Expires=1762499603&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=sEwlP6Yvz0uPJ24pKtrZTWo%2ForI%3D)

这一机制虽简单粗暴，却有效支撑了“无需修改代码”的平滑迁移承诺，尤其适用于以全大写命名为主的传统 Oracle 应用场景。

然而，这种“自动化降级”也意味着牺牲了对象名的原始语义表达能力。真正的挑战尚未到来。

---

### 场景二：混合大小写共存 —— 冲突爆发边缘

接下来我构造了一个极端案例：在 Oracle 中创建两个逻辑等价但大小写不同的表：

```sql
CREATE TABLE User_Info (id INT);
CREATE TABLE USER_INFO (id INT);
```

这在 Oracle 中是合法的（取决于 `quote` 使用），但在大多数类 PostgreSQL 数据库中属于命名冲突。

使用 KDTS 尝试迁移：

> **错误：目标模式中已存在名为 user_info 的表。**

果然，KES 将两者都尝试映射为 `user_info`，导致命名冲突。

工具提示：“请手动重命名源对象或启用名称冲突解决策略”。

于是我手动将其中一个改为 `User_Info_Ext` 后重新导入，迁移成功。

此时执行：

```sql
SELECT * FROM USER_INFO;     -- 命中 user_info（原全大写表）
SELECT * FROM User_Info;     -- 命中 user_info（原驼峰表，因归一化后同名）
```

等等？两个不同表现在共享同一个物理名称？

不对劲！

查看数据字典：

```sql
SELECT table_name, original_name FROM sys_dba_tables 
WHERE table_name = 'user_info';
```

→ 只返回一条记录。

原来，**第二个表覆盖了第一个！**

最终只保留了一个 `user_info`，另一个被静默丢弃。

这才是最恐怖的地方：**不是报错阻止你，而是默默吞掉你的数据结构。**

![金仓KES在处理大小写冲突时的数据结构覆盖示意图，揭示多表归一导致元数据丢失的风险](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/71/20251031/d81d59b0/fa0e0bca-0c6f-4e30-9eff-74e5a8b3a246-1.png?Expires=1762499603&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=U7zT9I%2FgWXBkyf00XgG0DVv33Xk%3D)
