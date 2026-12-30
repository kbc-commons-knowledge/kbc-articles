# DBA手记：Oracle迁移卡壳3天，金仓数据库帮我们72小时搞定高可用——一位老运维亲历的国产化替换攻坚实录

结合金仓数据库的落地实践，本文对核心概念、操作步骤与验证方法进行了系统整理。

凌晨2:17，监控告警第三次弹窗：“核心账务模块SQL执行超时，AWR报告显示PL/SQL包调用阻塞率达89%。”  
我盯着Oracle 12c RAC集群里那几个飘红的节点，手指悬在键盘上方，迟迟没敲下`ALTER SYSTEM KILL SESSION`——不是不敢，是怕一杀，明天早上的日结报表就真“结”不出来了。

这已是某省属能源集团信创替换项目第三轮压测失败。原系统基于Oracle构建，含200+自定义存储过程、57个DBLink跨库调用、大量`BULK COLLECT INTO`批量处理逻辑，还有依赖`DBMS_XMLQUERY`和`UTL_FILE`的监管报送模块。前期评估说“兼容性没问题”，可真把SQL脚本往新库一跑，报错像雪片：`ORA-00904: "SYSDATE" invalid identifier`、`PLS-00302: component 'BULK_COLLECT' must be declared`……  
我们不是没试过其他国产数据库产
