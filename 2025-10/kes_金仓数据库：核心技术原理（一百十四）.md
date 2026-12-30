# 金仓数据库：核心技术原理

本文以金仓数据库为背景，围绕常见业务场景梳理技术思路、实施路径与注意事项。

![首图](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/42/20251023/c1a4ba8a/298872e3-294e-4307-992f-32cc16140210-1.png?Expires=1761804811&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=1zOisbOa8zIywIkO5dEYpqwn3LU%3D)

## 引言

在金融行业中，数据库性能优化是DBA的一项重要任务。索引作为提升查询性能的关键工具，其使用情况直接影响到系统的响应速度和用户体验。然而，在实际工作中，我们经常遇到索引未被使用的情况，这不仅会导致查询效率低下，还可能引发系统瓶颈。本文将介绍一种系统化的排查方法——金仓索引失效排查三步法，帮助初级DBA快速定位并解决索引未被使用的问题。

## 核心技术原理

### 1. 使用 EXPLAIN (ANALYZE) 检查执行计划是否走索引

在KingbaseES中，`EXPLAIN`命令可以显示SQL语句的执行计划，而`EXPLAIN (ANALYZE)`则会实际执行SQL语句并提供详细的执行信息。通过查看执行计划，我们可以判断查询是否使用了预期的索引。

```sql
-- 示例：检查某个查询是否使用了索引
EXPLAIN (ANALYZE) SELECT * FROM accounts WHERE account_id = 12345;
```

如果执行计划中没有出现预期的索引，那么我们就需要进一步检查。

### 2. 查看 sys_stat_user_indexes 判断索引是否被命中

KingbaseES提供了系统表`sys_stat_user_indexes`，用于记录索引的使用情况。通过查询这个表，我们可以了解索引的最后使用时间（`last_used`）和其他相关信息。

```sql
-- 示例：查询某个表的所有索引的使用情况
SELECT indexrelid, last_used, n_tup_ins, n_tup_del
FROM sys_stat_user_indexes
WHERE relid = 'accounts'::regclass;
```

如果发现某个索引的`last_used`时间非常久远，或者`n_tup_ins`和`n_tup_del`数值异常，那么说明该索引可能存在问题。

### 3. 确认统计信息是否过期，必要时执行 ANALYZE 或 REINDEX

统计信息对查询优化器选择执行计划至关重要。如果统计信息过期，优化器可能会做出错误的选择。可以通过`ANALYZE`命令更新统计信息，或者使用`REINDEX`命令重建索引。

```sql
-- 示例：更新表的统计信息
ANALYZE accounts;

-- 示例：重建表的索引
REINDEX TABLE accounts;
```

## 实践案例

假设我们在一个金融交易系统中遇到了查询性能问题，怀疑是由于索引未被使用导致的。以下是一个具体的排查步骤：

### 1. 使用 EXPLAIN (ANALYZE) 检查执行计划

首先，我们运行一个查询并使用`EXPLAIN (ANALYZE)`来查看执行计划。

```sql
EXPLAIN (ANALYZE) SELECT * FROM transactions WHERE transaction_id = 12345;
```

执行结果如下：

```
Seq Scan on transactions  (cost=0.00..10.00 rows=1 width=100) (actual time=0.020..0.021 rows=1 loops=1)
  Filter: (transaction_id = 12345)
  Rows Removed by Filter: 999999
Planning Time: 0.010 ms
Execution Time: 0.021 ms
```

从执行计划中可以看到，查询使用的是全表扫描而不是索引扫描，这表明索引未被使用。

### 2. 查看 sys_stat_user_indexes 判断索引是否被命中

接下来，我们查询`sys_stat_user_indexes`表，查看索引的使用情况。

```sql
SELECT indexrelid, last_used, n_tup_ins, n_tup_del
FROM sys_stat_user_indexes
WHERE relid = 'transactions'::regclass;
```

执行结果如下：

```
 indexrelid |   last_used    | n_tup_ins | n_tup_del 
------------+----------------+-----------+-----------
 123456     | 2023-01-01 00:00:00 |      1000 |        0
 123457     | 2023-01-01 00:00:00 |       500 |        0
```

从结果中可以看到，索引的`last_used`时间非常久远，且`n_tup_ins`和`n_tup_del`数值较大，说明索引可能已经失效。

![执行计划对比图](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/7d/5e/20251023/c1a4ba8a/0f333167-04e0-4509-a2bb-e27b801cb849-1.png?Expires=1761804813&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=k8TpmAQWa0DOOA%2BAOXXL1Ep6Zis%3D)

### 3. 确认统计信息是否过期，必要时执行 ANALYZE 或 REINDEX

最后，我们更新表的统计信息，并重建索引。

```sql
-- 更新表的统计信息
ANALYZE transactions;

-- 重建表的索引
REINDEX TABLE transactions;
```

再次运行查询并使用`EXPLAIN (ANALYZE)`查看执行计划。

```sql
EXPLAIN (ANALYZE) SELECT * FROM transactions WHERE transaction_id = 12345;
```

执行结果如下：

```
Index Scan using idx_transaction_id on transactions  (cost=0.28..8.29 rows=1 width=100) (actual time=0.010..0.011 rows=1 loops=1)
  Index Cond: (transaction_id = 12345)
Planning Time: 0.010 ms
Execution Time: 0.011 ms
```

从新的执行计划中可以看到，查询现在使用了索引扫描，性能得到了显著提升。

## 总结与展望

通过上述三步法，我们可以系统地排查并解决金仓数据库中索引未被使用的问题。相比于MongoDB中的`hint()`强制走索引的“黑盒”操作，金仓提供了透明的执行计划和可验证的统计信息，使得诊断过程更加直观和可控。

在实际工作中，建议定期检查索引的使用情况和统计信息的有效性，及时进行优化调整。希望本文的方法能够帮助大家更好地管理和优化数据库性能，提升系统的整体表现。如果你有任何疑问或需要进一步的帮助，欢迎随时联系我哦！😊

### 对比 MongoDB 的 `hint()`

在MongoDB中，`hint()`函数可以强制查询使用特定的索引，但这种方式更像是一个“黑盒”操作，因为开发者无法直接看到执行计划的具体细节。相比之下，KingbaseES 提供了更透明的执行计划和统计信息，使得诊断和优化过程更加直观和可控。

### 最优标题

- **《告别MongoDB黑盒，金仓索引透明排查更高效》**

通过本文的介绍，相信你已经掌握了金仓索引失效排查的三步法。希望这些方法能帮助你在实际工作中更高效地解决问题，提升数据库性能。如果你有任何疑问或需要进一步的帮助，欢迎随时联系我哦！😊
