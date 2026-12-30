# 金仓数据库：核心技术原理

金仓数据库在实际业务中如何落地？本文结合具体场景，整理了关键逻辑、实施步骤与参考建议。

![首图](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/1f/20251024/c1a4ba8a/1c4addae-226f-4b5a-af80-ab45b125eaa9-1.png?Expires=1761883270&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=KYwsRt3jy%2BPRJysX5H4Ag8wXuD0%3D)

## 引言

大家好，我是小怪兽，刚从大学毕业不久，现在在一家运维公司担任初级数据库管理员。最近，我们公司支持的智慧城市项目从MongoDB全面转换到了国产数据库Kingbase ES，这一转变让我对国产数据库有了更深的认识。今天，我想和大家分享一下在Kingbase ES中如何有效管理数据碎片，特别是通过使用`VACUUM`和`VACUUM FULL`命令来优化数据库性能。

在金融系统中，数据的频繁更新和删除操作会导致数据碎片问题，这不仅会占用不必要的磁盘空间，还会影响查询性能。因此，掌握数据碎片的成因及有效的整理方法是非常重要的。接下来，我将详细介绍这些内容，并提供一些实用的脚本示例。

## 核心技术原理

### 数据碎片的成因

在Kingbase ES中，数据碎片主要是由于频繁的`UPDATE`和`DELETE`操作导致的。当执行这些操作时，原有的数据页中的数据会被标记为删除或更新，但这些空间并不会立即被释放。随着时间的推移，这些未使用的空间会逐渐累积，形成数据碎片。

### VACUUM 命令

`VACUUM`命令用于回收那些被标记为删除或更新的数据页中的空间，以便后续插入操作可以复用这些空间。`VACUUM`是一个轻量级的操作，不会阻塞读写操作，适合在日常维护中使用。

#### 锁机制
- `VACUUM`只会持有表上的`ACCESS SHARE`锁，这种锁是最低级别的锁，不会阻止其他事务的读写操作。
- 在执行`VACUUM`时，如果检测到有长事务正在运行，它会等待这些事务完成后再继续执行。

#### 性能影响
- `VACUUM`对性能的影响较小，因为它只涉及扫描表并标记空闲空间。
- 对于大型表，`VACUUM`可能需要较长时间，但可以通过设置`vacuum_cost_delay`等参数来控制其对系统性能的影响。

#### 适用场景
- 适用于日常维护，特别是在频繁更新和删除数据的表上。
- 适用于需要保持数据一致性和减少磁盘空间浪费的场景。

### VACUUM FULL 命令

`VACUUM FULL`命令不仅回收空间，还会对表进行彻底压缩，重新组织物理存储结构，从而释放更多的磁盘空间。然而，`VACUUM FULL`是一个重量级的操作，会锁定表并消耗大量资源。

#### 锁机制
- `VACUUM FULL`会持有表上的`ACCESS EXCLUSIVE`锁，这意味着在操作期间，该表将无法进行任何读写操作。
- 这种锁机制确保了数据的一致性，但也意味着在执行期间，相关表将不可用。

#### 性能影响
- `VACUUM FULL`对性能的影响较大，因为它需要重建整个表的物理存储结构。
- 通常建议在低峰时段执行此操作，以减少对业务的影响。

#### 适用场景
- 适用于长期未清理的大表，尤其是那些数据膨胀严重、磁盘空间紧张的情况。
- 适用于需要彻底优化表结构和释放磁盘空间的场景。

![图示 VACUUM FULL 操作过程](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/82/20251024/c1a4ba8a/1d2ca08d-fd6b-4d79-8a67-90880dc6a197-1.png?Expires=1761883270&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=8dKONMGxMekAIPN7run%2F9Ww5Jfk%3D)

### 识别高膨胀表

为了更好地管理和优化数据碎片，我们需要定期检查哪些表存在高膨胀现象。可以使用以下两种方法来识别高膨胀表：

1. **sys_stat_user_tables 视图**
   - `sys_stat_user_tables`视图提供了关于表的统计信息，包括表的大小、实际使用的空间等。
   - 可以通过查询这个视图来识别那些实际使用空间远小于总大小的表。

2. **pg_freespace() 函数**
   - `pg_freespace()`函数可以返回指定表的空闲空间信息。
   - 通过比较表的实际大小和空闲空间，可以判断表的膨胀程度。

```sql
-- 查询 sys_stat_user_tables 视图
SELECT 
    relname, 
    pg_size_pretty(pg_total_relation_size(relid)) AS total_size, 
    pg_size_pretty(pg_relation_size(relid)) AS used_size, 
    (pg_total_relation_size(relid) - pg_relation_size(relid)) / pg_total_relation_size(relid) * 100 AS bloat_percentage
FROM 
    sys_stat_user_tables
WHERE 
    (pg_total_relation_size(relid) - pg_relation_size(relid)) / pg_total_relation_size(relid) * 100 > 30;
```

```sql
-- 使用 pg_freespace() 函数
SELECT 
    relname, 
    pg_size_pretty(pg_total_relation_size(oid)) AS total_size, 
    pg_size_pretty(pg_relation_size(oid)) AS used_size, 
    pg_freespace(oid) AS free_space
FROM 
    pg_class
JOIN 
    pg_namespace ON pg_class.relnamespace = pg_namespace.oid
WHERE 
    nspname = 'public' AND 
    relkind = 'r';
```

## 实践案例

### 案例一：日常使用 VACUUM

假设我们有一个名为`transactions`的表，每天有大量的`INSERT`、`UPDATE`和`DELETE`操作。我们可以定期执行`VACUUM`命令来回收空间，保持表的高效运行。

```sql
-- 执行 VACUUM
VACUUM transactions;
```

### 案例二：对长期未清理的大表执行 VACUUM FULL

假设我们有一个名为`customer_data`的表，已经有一年没有进行过彻底的清理，导致表的膨胀非常严重。在这种情况下，我们可以选择在低峰时段执行`VACUUM FULL`命令。

```sql
-- 执行 VACUUM FULL
VACUUM FULL customer_data;
```

### 自动化检查脚本示例

为了简化日常维护工作，我们可以编写一个自动化脚本来定期检查高膨胀表并执行相应的`VACUUM`或`VACUUM FULL`操作。

```sql
-- 创建自动化检查脚本
DO $$
DECLARE
    rec RECORD;
BEGIN
    FOR rec IN 
        SELECT 
            relname, 
            (pg_total_relation_size(relid) - pg_relation_size(relid)) / pg_total_relation_size(relid) * 100 AS bloat_percentage
        FROM 
            sys_stat_user_tables
        WHERE 
            (pg_total_relation_size(relid) - pg_relation_size(relid)) / pg_total_relation_size(relid) * 100 > 30
    LOOP
        IF rec.bloat_percentage > 50 THEN
            RAISE NOTICE 'Executing VACUUM FULL on %', rec.relname;
            EXECUTE format('VACUUM FULL %I', rec.relname);
        ELSE
            RAISE NOTICE 'Executing VACUUM on %', rec.relname;
            EXECUTE format('VACUUM %I', rec.relname);
        END IF;
    END LOOP;
END $$;
```

## 总结与展望

通过本文的介绍，我们了解了Kingbase ES中数据碎片的成因以及如何使用`VACUUM`和`VACUUM FULL`命令来有效地管理和优化数据碎片。这两种命令各有优缺点，适用于不同的场景。`VACUUM`适合日常维护，而`VACUUM FULL`则适用于需要彻底优化的大表。

相比于MongoDB依赖WiredTiger自动压缩但不可控的局限，Kingbase ES提供了更灵活和可控的数据碎片管理方案。通过结合`sys_stat_user_tables`视图和`pg_freespace()`函数，我们可以轻松地识别高膨胀表，并采取相应的措施。

希望这些内容对你有所帮助！如果你有任何问题或建议，欢迎随时联系我。让我们一起努力，不断提升数据库管理技能，为智慧城市的建设贡献一份力量！

加油，小伙伴们！💪💪💪
