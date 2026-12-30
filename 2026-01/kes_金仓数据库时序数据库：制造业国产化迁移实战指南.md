# 金仓数据库时序数据库：制造业国产化迁移实战指南

金仓数据库在实际业务中如何落地？本文结合具体场景，整理了关键逻辑、实施步骤与参考建议。

![金仓时序数据库在制造业中的应用示意图](https://dashscope-result-bj.oss-cn-beijing.aliyuncs.com/1d/3e/20260107/a620f5ad/54890563-6790e8ab-9432-4f7f-a6dd-4319433b73f5.png?Expires=1767845031&OSSAccessKeyId=LTAI5tPxpiCM2hjmWrFXrym1&Signature=gc%2F%2BfSX7clvYjSINYM2sgmLIzJg%3D)

### 引言  
时序数据库（Time Series Database, TSDB）是一种专为高效存储和处理时间序列数据而设计的数据库系统。这类数据以时间戳为核心，广泛存在于工业物联网、智能制造、能源监控等场景中，如设备传感器读数、产线运行状态、能耗波动记录等。在制造业数字化转型加速推进的背景下，海量高频采集的数据对系统的写入性能、查询效率与长期存储能力提出了更高要求。如何选择一款稳定可靠、安全可控且具备持续服务能力的时序数据库，成
