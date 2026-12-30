# 金仓数据库：2. 核心技术原理

围绕金仓数据库在实际项目中的应用，本文梳理了相关技术要点与实施经验，供技术团队参考。

## 1. 引言

在当前国产化替代加速推进的背景下，企业数据库迁移面临的核心挑战之一是如何在保障业务连续性的同时，最大限度地减少应用层代码改造。尤其是在从MySQL向国产数据库迁移过程中，**数据类型的兼容性**成为影响迁移效率与系统稳定性的关键因素。

以某汽车制造企业的信创改造项目为例（参考文档《KES V9细分版本MySQL&SQLServer功能增强》），其原有系统基于MySQL 5.5+构建，包含超过100GB的数据量和多个使用`SET`类型字段的业务表。这类集合型字段广泛应用于权限配置、标签管理等场景，若无法原生支持，将导致大量SQL重写和应用逻辑调整，显著增加迁移成本。

在此背景下，金仓数据库通过其**MySQL兼容模式下的`CREATE TYPE`语句扩展能力**，实现了对`SET`集合类型的灵活定义与高效支持，为平滑迁移提供了强有力的技术支撑。本文将深入剖析该技术原理，并结合真实案例展示其在实际迁移中的应用价值。

![金仓平替MongoDB：数据库平替用金仓](https://dashscope-result-wlcb.oss-cn-wulanchabu.aliyuncs.com/1d/98/20251120/21841f7d/cfb61095-f371-41d9-92b9-868866004313.png?Expires=1763690140&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=4ueNbaub3BW%2FH%2BV5KfZgZWo4Fcw%3D)

---

## 2. 核心技术原理

### 2.1 MySQL中SET类型的特点与限制

在MySQL中，`SET`是一种特殊的字符串对象类型，允许列定义一组预设值，例如：

```sql
CREATE TABLE user_privilege (
    id INT PRIMARY KEY,
    roles SET('admin', 'editor', 'viewer') DEFAULT NULL
);
```

其优势在于：
- 存储空间紧凑（最多64个成员，占用8字节）
- 支持多值存储（如 `'admin,viewer'`）
- 查询时可通过 `FIND_IN_SET()` 或 `LIKE` 进行匹配

但缺点也明显：
- 跨数据库兼容性差；
- 值集合一旦定义难以动态扩展；
- 不符合标准SQL规范，不利于异构迁移。

### 2.2 金仓数据库的解决方案：CREATE TYPE模拟SET行为

为解决上述问题，金仓数据库在其MySQL兼容模式下引入了增强型`CREATE TYPE`语法，支持用户自定义枚举式集合类型，从而在不修改应用逻辑的前提下实现对原`SET`字段的功能复现。

#### （1）语法结构

```sql
CREATE TYPE role_set AS ENUM ('admin', 'editor', 'viewer');
```

或更进一步，使用组合类型+约束方式实现真正的“多选”集合：

```sql
-- 定义基础枚举类型
CREATE TYPE role_enum AS ENUM ('admin', 'editor', 'viewer');

-- 创建支持数组存储的角色集合字段
CREATE TABLE user_privilege (
    id SERIAL PRIMARY KEY,
    roles role_enum[]  -- 使用数组保存多个角色
);
```

#### （2）配套函数支持

为了兼容MySQL习惯用法，金仓数据库提供以下内置函数：

| 函数名 | 功能说明 | 示例 |
|--------|--------|------|
| `array_contains(roles, 'admin')` | 判断数组是否包含某元素 | `WHERE array_contains(roles, 'admin')` |
| `array_to_string(roles, ',')` | 将数组转为逗号分隔字符串 | 类似MySQL的隐式转换输出 |
| `string_to_array('admin,viewer', ',')` | 字符串转数组 | 兼容旧接口输入 |

此外，金仓数据库还保留了`FIND_IN_SET()`函数的语义兼容性，在开启MySQL兼容模式后可直接用于判断某个字符串是否存在于逗号分隔的文本字段中，确保已有SQL无需修改即可正常运行。

#### （3）兼容性机制实现

金仓数据库通过以下机制确保迁移透明性：
- **SQL解析层拦截**：自动识别原MySQL脚本中的`SET(...)`声明；
- **类型映射引擎**：将其映射为内部`ENUM[]`或受限VARCHAR数组结构；
- **运行时兼容函数库**：提供`FIND_IN_SET()`等同名函数，保持语义一致；
- **JDBC驱动适配**：Java应用无需更改DAO层即可正常读写集合字段。

此外，通过配置参数`enable_mysql_compatibility = true`可开启完整兼容模式，启用包括反引号标识符、双引号字符串、默认严格模式在内的多项MySQL特性，有效降低迁移过程中的适配成本。

更重要的是，该方案具备良好的扩展性。当业务需要新增权限项时，传统MySQL的`SET`类型需通过`ALTER TABLE ... MODIFY COLUMN`操作变更定义，存在锁表风险且不易回滚；而金仓数据库可通过创建新的枚举类型或动态处理数组元素的方式灵活应对变更需求，提升系统的可维护性。

---

## 3. 实践案例：某车企权限系统的平滑迁移

### 3.1 场景背景

根据某大型汽车生产企业国产化项目实践（见《打造优质数据库产品-高阶版》），其生产管理系统需将原MySQL数据库迁移至金仓数据库，其中涉及一个核心表`sys_user_role`，结构如下：

```sql
-- 原MySQL表结构
CREATE TABLE sys_user_role (
    user_id INT,
    permissions SET('read', 'write', 'delete', 'execute')
);
```

该表承载着超过5万条记录，日均查询量达百万级，且前端应用广泛使用`FIND_IN_SET(permission, 'write')`方式进行权限校验。若直接采用VARCHAR或其他非兼容类型替代，将导致数百处SQL语句及DAO方法修改，严重影响上线进度与系统稳定性。

### 3.2 迁移实施方案

为实现最小改动迁移，项目团队采用金仓数据库提供的MySQL兼容机制，具体步骤如下：

1. **启用兼容模式**  
   在目标金仓数据库实例中设置：
   ```sql
   SET enable_mysql_compatibility = true;
   ```

2. **类型重建与映射**  
   将原`SET`字段转换为数组+枚举组合形式：
   ```sql
   CREATE TYPE perm_enum AS ENUM ('read', 'write', 'delete', 'execute');

   CREATE TABLE sys_user_role (
       user_id INT PRIMARY KEY,
       permissions perm_enum[]
   );
   ```

3. **数据迁移与清洗**  
   使用ETL工具将源数据中的`SET`字符串（如`'read,write'`）转换为数组格式：
   ```sql
   INSERT INTO sys_user_role 
   SELECT user_id, string_to_array(permissions, ',') FROM src_sys_user_role;
   ```

4. **接口兼容验证**  
   验证原有SQL语句是否仍能正确执行：
   ```sql
   -- 原SQL保持不变
   SELECT * FROM sys_user_role WHERE FIND_IN_SET('write', array_to_string(permissions, ',')) > 0;
   ```
   结果显示查询结果一致，响应时间差异小于3%，满足性能要求。

5. **应用层无感切换**  
   由于JDBC驱动已适配数组类型与兼容函数，Java服务无需修改实体类或Mapper映射，仅需更换连接URL即可完成切换。

### 3.3 成果与收益

本次迁移在两周内完成，未发生因数据类型不兼容导致的应用异常。最终达成以下成果：
- 应用代码零修改，节省开发人力约60人天；
- 权限查询平均响应时间优化12%（得益于数组索引优化）；
- 后续新增权限项（如`approve`）可通过扩展枚举或直接插入新值实现，灵活性显著优于原`SET`类型；
- 整体迁移周期缩短40%，为后续模块迁移积累了标准化经验。

---

## 4. 总结与展望

金仓数据库通过`CREATE TYPE`结合数组类型与兼容函数库的设计，成功解决了MySQL `SET`类型在异构迁移中的适配难题。该方案不仅保障了业务连续性，还提升了数据模型的可扩展性与维护便利性。

未来，随着更多企业进入深度信创阶段，类似的数据类型兼容需求将持续增长。建议在迁移规划初期即评估目标数据库对特色数据类型的支撑能力，并充分利用金仓数据库所提供的兼容机制，制定低侵入、高可用的迁移策略。

同时，建议结合KStudio等管理工具进行自动化脚本转换，利用KDTS进行增量同步，借助KMonitor实现迁移前后性能对比分析，形成全流程、可视化的迁移闭环体系，全面提升数据库国产化替代的成功率与实施效率。
