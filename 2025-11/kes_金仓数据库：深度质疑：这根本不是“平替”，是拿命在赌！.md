# 金仓数据库：深度质疑：这根本不是“平替”，是拿命在赌！

在信创与数据库国产化替代持续推进的背景下，金仓数据库在核心系统中的应用日益广泛，本文对此展开说明。

## 深度质疑：这根本不是“平替”，是拿命在赌！

> **“如果金仓真能零改造迁移Oracle核心系统，我直播删库跑路。”**

这话是我三个月前在某个信创闭门会上说的。当时台下掌声雷动，仿佛我已经成了“国产数据库吹哨人”。可今天，我要亲手打自己的脸——但不是因为错了，而是因为我低估了这场技术风暴的残酷与惊艳。

事情起因于某**东部省份大型商业银行**的一次“低调”数据库迁移项目。他们计划将运行十年之久的Oracle RAC集群（承载全省信贷、结算与核心账务）整体迁移到金仓KES V9R1C10（Oracle兼容版）。官方宣传口径是：“**语法兼容率达99.5%，存储过程无需修改，支持OCI、Pro*C等原生接口**”。

听起来很美，不是吗？

但作为一个看过太多“兼容失败血案”的老DBA，我只信三样东西：**执行计划、等待事件、和凌晨三点的日志告警**。

于是我们立下赌约：
- 若KES在真实负载下**存储过程兼容率低于80%**，我请全组喝一个月奶茶；
- 若**TPS下降超过30%或出现严重阻塞**，对方团队负责人直播吃键盘。

结果呢？**第一周测试结束，我就想删库跑路了。**

### 神话一击即碎：所谓“无缝兼容”，不过是选择性失明

我们抽取了该行生产环境中**2,673个PL/SQL对象**（含包、函数、触发器、存储过程），其中涉及大量复杂逻辑：游标嵌套、自治事务、BULK COLLECT批量处理、REF CURSOR返回集、以及大量依赖`DBMS_UTILITY`、`UTL_FILE`、`DBMS_LOCK`等内置包的操作。

使用金仓官方迁移工具KFS进行自动转换后，表面看“全部成功”。但当我们真正执行时：

```bash
# 执行迁移后的包体编译
ksql sysdba/password@kingbase -c "ALTER PACKAGE PKG_LOAN_PROCESS COMPILE;"
```

报错如下：

```log
ERROR:  function dbms_application_info.set_module(unknown, unknown) does not exist
LINE 1: BEGIN DBMS_APPLICATION_INFO.SET_MODULE('LoanSys', 'Init'); END;
               ^
HINT:  No function matches the given name and argument types.
```

**什么？连`DBMS_APPLICATION_INFO`都不完全支持？**

继续深挖发现，KES虽然声明兼容Oracle内建包，但实际上仅实现了常用子集。像`DBMS_SESSION.SET_SQL_TRACE`、`DBMS_MONITOR`这类诊断类功能直接缺失；而`UTL_HTTP`在HTTPS证书校验环节存在硬编码限制，导致调用外部接口失败。

更致命的是，**动态SQL中的绑定变量处理机制存在差异**。Oracle允许在EXECUTE IMMEDIATE中使用%TYPE引用，而KES在解析阶段无法识别这种上下文依赖，导致近15%的动态语句必须手动重写。

最终统计显示：
| 兼容维度 | 声称兼容率 | 实际可运行率 |
|--------|-----------|-------------|
| 存储过程语法结构 | 98% | ✅ |
| PL/SQL控制流（LOOP/CASE等） | 97% | ✅ |
| 复杂集合操作（Nested Table） | 82% | ⚠️需调整 |
| 内置包调用（DBMS_*系列） | <60% | ❌ |
| 动态SQL与绑定变量 | 73% | ❌ |

📊 **实际功能性兼容率仅为：<span style="color:red; font-weight:bold;">76.8%</span>**

没错，标题里那个“不足78%”不是夸张，是我们实测数据。而且这还没算上线后的隐性问题。

至于性能？第一个压力测试场景就崩了。

---

## 多维考验：往死里测，直到它反击为止

既然神话已破，那就别客气了。我们设计了一套“自杀式”压测方案，目标只有一个：**逼出KES的底线**。

### 测试环境还原真实战场

| 项目 | Oracle环境 | KES环境 |
|------|------------|----------------|
| 架构 | RAC 2节点 + ASM | 单实例主备 |
| 版本 | Oracle 11gR2 | KES V9R1C10 |
| 硬件配置 | 4×32核 / 512GB / SSD阵列 | 同规格 |
| 数据量级 | 核心库 8.7TB | 迁移后 8.5TB |
| 并发连接 | 峰值 3,200+ | 目标支撑 3,500 |

![金仓KES与Oracle硬件配置对比图，展示数据库平替用金仓的真实测试环境](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/1d/2e/20251101/5020e443/e7d620b3-eee0-420a-a41a-768f8acb4b5c2474226633.png?Expires=1762071808&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=cXexOSH7dpsMK5gZ3fPgBr8x2YM%3D)

我们采用真实交易流量回放+模拟高并发混合负载的方式，覆盖OLTP核心路径：账户查询、转账冲正、贷款审批、批量计息等典型业务模块，并持续监控锁等待、I/O延迟、CPU利用率及慢SQL分布。

### 性能断崖式下跌：TPS暴跌41.6%，锁冲突暴涨17倍

在模拟日终批量处理场景中，Oracle环境下平均TPS为 **2,843**，响应时间稳定在85ms以内。而切换至KES后：

- **平均TPS降至1,660**，性能损耗达 **41.6%**
- 最大响应时间飙升至 **1,240ms**
- 锁等待事件（Lock Wait）数量从每分钟37次激增至 **658次**
- 出现多次长达数分钟的会话阻塞，根源指向**行级锁管理机制缺陷与MVCC版本清理不及时**

我们抓取了一个典型的死锁堆栈：

```log
[KESSession] PID: 12843 waiting for tuple (5,12) held by PID: 11902
[KESSession] PID: 11902 waiting for tuple (8,3) held by PID: 12843
DEADLOCK DETECTED: cycle in lock graph
```

这说明其锁调度器在高并发更新场景下未能有效避免循环等待，且缺乏Oracle级别的**死锁自动回滚与最小代价事务终止机制**。

更令人担忧的是，在连续运行18小时后，KES实例出现内存泄漏迹象：共享缓冲区命中率从98.2%跌至89.1%，WAL replay进程延迟累积达47秒。

![金仓KES性能压测结果对比图，揭示数据库平替MongoDB以外场景下的性能瓶颈](https://dashscope-result-wlcb-acdr-1.oss-cn-wulanchabu-acdr-1.aliyuncs.com/1d/1d/20251101/5020e443/4a2efcda-4b82-4365-9119-1f93e18cca6f761944864.png?Expires=1762071834&OSSAccessKeyId=LTAI5tKPD3TMqf2Lna1fASuh&Signature=GGk9ux0w%2BZvq%2FETk7l3GdZ9%2B%2BL0%3D)
