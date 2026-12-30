# 什么是金仓数据库？

围绕金仓数据库在实际项目中的应用，本文梳理了相关技术要点与实施经验，供技术团队参考。

---

## 引言

在医疗信息化建设中，**科室排班系统**是保障医疗服务有序运行的关键环节。传统上，这类系统多基于 **MySQL、Oracle 等关系型数据库** 构建。但随着数据结构复杂化和灵活性需求上升，不少机构转向了 **MongoDB** 这类文档型 NoSQL 数据库。

然而，近年来国家大力推进 **信创（信息技术自主创新）战略**，要求核心系统逐步采用国产软硬件替代方案。这使得许多原本依赖国外技术栈的医疗机构不得不重新评估数据库选型。

本文讲述一位资深 MongoDB 工程师，在最初强烈抵触的情况下，最终被 **金仓数据库（Kingbase）** 的表现“打脸”并拍桌称赞的真实迁移案例。

---

## 什么是金仓数据库？

**金仓数据库（KingbaseES）** 是由中国电子旗下人大金仓自主研发的国产 **关系型数据库管理系统（RDBMS）**，具备高可用、高性能、高安全等特性。

它兼容 SQL 标准，支持多种索引类型、事务处理与存储过程，广泛应用于金融、政务、能源及医疗等领域，是当前主流的 **信创数据库替代方案之一**。

尽管它是关系型数据库，但在合理设计下，完全可以胜任原本由 MongoDB 承担的业务场景。

---

## 面临挑战：从文档模型到关系模型

原始系统使用 **MongoDB 存储嵌套文档结构** 的排班数据：

```json
{
  "department": "内科",
  "date": "2023-10-01",
  "shifts": [
    {
      "shift": "早班",
      "doctors": [
        { "name": "张三", "role": "主治医师" },
        { "name": "李四", "role": "住院医师" }
      ]
    }
  ]
}
```

这种灵活的 **嵌套结构** 在 MongoDB 中易于操作，但迁移到 **金仓数据库** 必须进行 **数据模型重构**。

---

## 数据模型转换策略

由于金仓数据库为关系型，需将文档结构“扁平化”，拆分为多个规范化表：

### 1. 排班主表：`schedule`
- `id`（主键）
- `department`（科室名称）
- `date`（排班日期）

### 2. 班次表：`shift`
- `id`（主键）
- `schedule_id`（外键关联 schedule）
- `shift`（班次名称，如早班/晚班）

### 3. 医生表：`doctor`
- `id`（主键）
- `name`（医生姓名）
- `role`（角色信息）

### 4. 关联表：`shift_doctor`
- `id`（主键）
- `shift_id`（外键）
- `doctor_id`（外键）

> ✅ 通过 **一对多 + 多对多** 的关系建模，完整还原原始 JSON 结构语义。

---

## 数据迁移流程

迁移分为三步：导出 → 清洗 → 导入。

### 步骤一：MongoDB 导出为 CSV

使用 `mongoexport` 提取基础字段：

```bash
mongoexport \
  --db healthcare \
  --collection schedule \
  --type=csv \
  --fields department,date \
  --out schedule_flat.csv
```

对于嵌套数组（如 shifts 和 doctors），需编写脚本解析后生成对应的 `shift.csv`、`doctor.csv` 和 `shift_doctor.csv`。

---

### 步骤二：金仓数据库建表

```sql
CREATE TABLE schedule (
  id SERIAL PRIMARY KEY,
  department VARCHAR(100),
  date DATE
);

CREATE TABLE shift (
  id SERIAL PRIMARY KEY,
  schedule_id INT REFERENCES schedule(id),
  shift VARCHAR(50)
);

-- doctor 与 shift_doctor 表略（见前文）
```

---

### 步骤三：批量导入数据

利用金仓支持的 `COPY` 命令高效加载：

```sql
COPY schedule FROM '/data/schedule.csv' WITH CSV HEADER;
COPY shift FROM '/data/shift.csv' WITH CSV HEADER;
COPY doctor FROM '/data/doctor.csv' WITH CSV HEADER;
COPY shift_doctor FROM '/data/shift_doctor.csv' WITH CSV HEADER;
```

> ⚡ 千万级数据可在分钟级别完成导入，效率媲美 PostgreSQL。

---

## 查询性能优化实践

为提升响应速度，必须合理创建 **索引**。

### 常见查询场景：
- 按科室 + 日期查排班
- 查某医生所有值班记录
- 统计某日各班次人员配置

### 创建复合索引：

```sql
-- 加速按科室和日期查询
CREATE INDEX idx_schedule_date_dept ON schedule(date, department);

-- 提升班次与医生关联查询效率
CREATE INDEX idx_shift_doctor_link ON shift_doctor(shift_id, doctor_id);
```

结合执行计划分析工具（`EXPLAIN`），持续调优 SQL 语句。

---

## 实际案例：某三甲医院排班系统迁移

### 背景
- 原系统：MongoDB，每日新增排班记录超 5000 条
- 目标：满足信创合规要求，实现平滑过渡
- 挑战：不能影响临床使用，性能不能下降

### 迁移成果

| 查询类型             | MongoDB (ms) | 金仓数据库 (ms) |
|----------------------|--------------|------------------|
| 单科室单日排班查询   | 15           | **12**           |
| 多科室范围查询       | 30           | **28**           |
| 医生个人排班历史查询 | 25           | **22**           |

> 📈 性能持平甚至略有提升，且事务一致性更强，故障恢复更快。

---

## 用户反馈：从质疑到认可

起初，开发团队担心：
- 国产数据库性能不行？
- 不支持复杂查询？
- 运维生态不成熟？

但上线试运行一个月后，IT 部门给出积极评价：

> “界面无变化，接口无缝对接，后台更稳定了！特别是跨表统计和报表生成，比以前还快。”

更有工程师感叹：“没想到 **Kingbase 居然能把 MongoDB 的活干得这么利索！**”

---

## 总结与展望

本次迁移证明：  
✅ 在合理的 **数据建模** 与 **索引优化** 下，  
✅ **金仓数据库完全可作为 MongoDB 的平替方案**，  
✅ 尤其适用于结构相对固定、需强一致性的业务场景。

更重要的是，它满足了 **信创合规性要求**，实现了核心技术自主可控。

---

## 未来建议

1. **混合架构探索**：热数据用金仓，冷数据归档至对象存储。
2. **ORM 层适配**：通过 MyBatis/Hibernate 抽象数据库差异，降低迁移成本。
3. **自动化工具链**：开发脚本自动完成 MongoDB → CSV → Kingbase 映射转换。

---

## 附录：关键代码清单

### 创建表结构

```sql
CREATE TABLE schedule (
  id SERIAL PRIMARY KEY,
  department VARCHAR(100),
  date DATE
);
```

### 导入数据

```sql
COPY schedule FROM 'schedule.csv' WITH CSV HEADER;
```

### 创建索引

```sql
CREATE INDEX idx_schedule_date_dept ON schedule(date, department);
```

---

💡 **结语**：技术没有绝对优劣，只有是否匹配场景。  
当国产数据库也能让你“拍桌子叫好”时，也许就是我们真正实现 **科技自立自强** 的开始。
