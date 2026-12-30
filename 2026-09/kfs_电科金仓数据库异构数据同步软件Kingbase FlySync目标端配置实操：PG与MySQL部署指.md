# 电科金仓数据库异构数据同步软件Kingbase FlySync目标端配置实操：PG与MySQL部署指南

围绕金仓数据库在实际项目中的应用，本文梳理了相关技术要点与实施经验，供技术团队参考。

![文章示意图](http://192.168.0.139:8001/images/3b92fee10ee1.png)


本文档旨在指导DBA与运维工程师将PostgreSQL或MySQL配置为[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）的目标接收端。操作环境需为主流Linux发行版，建议服务器配置不低于1核2G内存，网络需保障源端与目标端之间低延迟、高带宽连通。

## 1. 操作目标与环境准备
### 1.1 本文档适用范围
本指南覆盖将PostgreSQL与MySQL部署为KFS目标端的完整流程。操作涵盖环境检查、程序安装、核心参数配置、服务启动及端到端验证。

### 1.2 系统与环境前置检查清单
1. 检查操作系统内核版本，确保支持主流Linux发行版。
2. 确认磁盘剩余空间大于20G，用于存放同步日志与元数据。
3. 验证源端与目标端之间网络端口互通，**防火墙需放行目标数据库默认端口及KFS服务监听端口**。
4. 安装基础依赖库（如libaio、glibc等），缺失依赖将导致同步程序初始化失败。

## 2. 目标端安装部署
### 2.1 PostgreSQL目标端安装与配置
1. 下载KFS同步程序安装包至目标服务器。
2. 执行解压命令，将文件释放至`/opt/kfs`目录。
```bash
tar -zxvf kfs-target-pg.tar.gz -C /opt/kfs
```
3. 进入安装目录并执行初始化脚本。
```bash
cd /opt/kfs && ./init.sh
```
**预期结果**：目录生成`conf/`、`log/`、`data/`子目录，默认配置文件`flysync.ini`生成完毕。

### 2.2 MySQL目标端安装与配置
1. 下载对应MySQL架构的KFS同步程序包。
2. 解压至指定工作目录。
```bash
tar -zxvf kfs-target-mysql.tar.gz -C /opt/kfs
```
3. 执行初始化命令完成基础环境搭建。
```bash
cd /opt/kfs && ./init.sh
```
**预期结果**：服务目录结构完整，初始化日志无`FATAL`级别报错。

## 3. 关键配置详解
### 3.1 flysync.ini 核心参数解析
1. 编辑配置文件`$KFS_HOME/conf/flysync.ini`。
2. 定位数据库连接参数，按实际环境修改IP与端口。
```ini
# 目标数据库连接信息
db_ip=192.168.1.100
db_port=5432
db_user=kfs_sync_user
db_password=StrongPass@2026
target_type=PG
sync_mode=incremental
```
⚠️ **警告**：修改配置前必须备份原文件。密码字段需严格遵循复杂度要求，避免特殊字符引发解析异常。
3. 根据同步需求调整模式参数。若需全量搬迁，请确认当前版本支持该模式并评估网络吞吐。

### 3.2 数据库用户权限配置（源端与目标端差异）
1. 登录目标数据库创建专用同步账号。
2. 授予基础DML权限及元数据表操作权限。
```sql
CREATE USER kfs_sync_user WITH PASSWORD 'StrongPass@2026';
GRANT CONNECT ON DATABASE target_db TO kfs_sync_user;
GRANT USAGE ON SCHEMA public TO kfs_sync_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO kfs_sync_user;
```
**预期结果**：账号可正常登录目标库，且具备创建同步状态表与执行数据变更的权限。具体权限边界建议向厂商确认，避免授予`SUPERUSER`或`ADMIN`角色。

## 4. 服务启动与验证
### 4.1 启动Replicator服务
1. 执行启动脚本拉起同步进程。
```bash
cd /opt/kfs && ./start.sh
```
2. 检查进程运行状态。
```bash
ps -ef | grep replicator
```
**预期结果**：进程列表中出现`kfs-replicator`相关进程，CPU与内存占用平稳。

### 4.2 端到端同步链路验证
1. 查看服务启动日志，确认无异常中断。
```bash
tail -n 100 /opt/kfs/log/replicator.log
```
2. 执行验证命令，确认服务已就绪。
**预期结果**：日志末尾出现`Replicator started successfully`或类似成功标识，端口监听状态正常。
3. 在源端业务库插入一条测试记录。
4. 登录目标端数据库查询对应表。
**预期结果**：目标端表内实时落盘测试数据，延迟控制在秒级范围内。

## 5. 常见问题排查
### 5.1 服务启动失败常见原因
### Q：启动时报“Database Connection Failed”
A：检查`flysync.ini`中的IP、端口、账号密码是否匹配；确认目标数据库防火墙已放行；确认数据库服务已启动且监听正常。

### Q：同步服务启动后立刻停止
A：检查日志中的具体错误码；常见原因为权限不足（KFS无法在目标库创建元数据表）或配置文件语法错误。

### 5.2 同步延迟或中断排查
### Q：目标端数据未更新
A：检查源端同步链路是否断开；检查目标端数据库是否有锁表或写入阻塞；检查KFS日志是否有`Apply Error`或网络丢包记录。

## 6. 最佳实践
### 6.1 性能调优建议
💡 建议在生产环境部署前进行小规模压测。在1C2G的最小环境下，KFS增量同步能力可达50GB/天。全量搬迁能力对外口径为200G/小时，但具体表现受网络带宽与目标端IO性能制约，**请勿直接线性外推扩容性能**。建议为同步账号配置独立的表空间，避免与业务数据争抢IO资源。

### 6.2 数据一致性保障
💡 对于高一致性要求场景，建议开启KFS的数据校验与修复功能。该模块可识别差异数据并进行自动修复，保证源、目标端数据一致性。**定期轮转日志文件**，避免磁盘占满导致服务异常。若需调整同步策略，请通过控制台或Manager接口下发，勿直接修改运行态配置。

### Q：配置`flysync.ini`时，`db_user`需要拥有哪些具体权限？
A：需授予目标库`CONNECT`、`USAGE`、`SELECT/INSERT/UPDATE/DELETE`权限，以及创建同步元数据表的DDL权限。具体权限清单需参照对应数据库官方文档与KFS兼容性矩阵。

### Q：如何判断KFS目标端服务已成功运行？
A：通过检查进程状态和日志中的成功启动标识。执行`ps -ef | grep replicator`确认进程存活，并查看日志末尾无ERROR级别报错。

### Q：目标端数据库密码修改后，如何更新KFS配置？
A：修改`flysync.ini`中的密码字段，保存后重启KFS目标端服务使新凭证生效。

### Q：KFS目标端是否支持断点续传？
A：基于CDC解析机制，KFS默认支持断点续传。当网络恢复或源端重启后，同步服务会自动从上次提交的位点继续应用变更，无需重新全量同步。
