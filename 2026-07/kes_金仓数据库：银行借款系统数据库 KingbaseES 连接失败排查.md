# 金仓数据库：银行借款系统数据库 KingbaseES 连接失败排查

本文以金仓数据库为背景，围绕常见业务场景梳理技术思路、实施路径与注意事项。

![银行借款系统数据库 KingbaseES 连接失败排查示意图，展示应用层与数据库层连接状态监控](https://dashscope-a717.oss-accelerate.aliyuncs.com/1d/49/20260703/b2c23dbd/61655656-GvYpuEUh_e0d54a7bb33b.png?Expires=1783106931&OSSAccessKeyId=LTAI5tPxpiCM2hjmWrFXrym1&Signature=UObgKIScKnCTjH3k6koWD%2BX9qMk%3D)

银行借款系统在交易高峰期若出现客户端连接超时、驱动抛出"Connection refused"或"Timeout expired"错误，将直接导致放款、还款等核心业务中断，这是最致命的故障场景。此类故障通常表现为应用层日志中出现大量数据库连接池耗尽或网络超时异常，且伴随数据库服务端 CPU 飙升或进程数异常，直接影响资金交易安全。

故障影响范围往往迅速从单节点扩散至整个集群，若未能在 5 分钟内定位根因，可能导致银行核心账务数据无法写入，引发严重的监管合规风险和客户投诉。作为 DBA，你必须在最短时间内区分是网络层阻塞、服务端资源耗尽还是配置错误，避免盲目重启服务造成二次伤害。

## 一、故障现象与业务影响

在银行借款系统中，KingbaseES V9 连接失败通常呈现以下典型特征：

1.  **应用端报错**：Java/Go 等应用日志中频繁出现 `java.sql.SQLException: Connection timed out` 或 `FATAL: remaining connection slots are reserved for non-replication connection` 错误。
2.  **连接池耗尽**：数据库连接池（如 Druid、HikariCP）显示活跃连接数达到上限，且长时间无法释放。
3.  **业务停滞**：借款申请提交后无响应，还款扣款失败，用户端提示“系统繁忙”或“服务不可用”。
4.  **服务端异常**：`sys_processlist` 中显示大量 `sleep` 或 `waiting` 状态的长事务，或 `sys_stat_activity` 中连接数接近 `max_connections` 阈值。

## 二、可能原因优先级排序

根据电科金仓（原人大金仓）在金融行业的故障处理经验，按可能性从高到低排序如下：

1.  **连接数耗尽**：`kingbase.conf` 中 `max_connections` 设置过小，或存在大量长事务未提交导致连接无法释放。
2.  **网络或防火墙阻断**：应用服务器与数据库服务器之间的网络波动、防火墙策略变更或负载均衡器（LB）健康检查失败。
3.  **服务端资源瓶颈**：数据库服务器 CPU 满载、内存不足（OOM）导致无法处理新连接请求。
4.  **认证或配置错误**：`sys_hba.conf` 配置错误、密码过期或客户端连接参数（如 `sslmode`）不匹配。
5.  **数据库进程异常**：主库进程挂死、从库同步延迟过大导致只读节点不可用。

## 三、排查步骤

请按照由简到繁的顺序执行以下排查流程：

1.  **检查客户端连接状态**
    在应用服务器上查看连接池状态，确认是连接超时还是拒绝连接。
    ```bash
    # 查看应用日志中的具体报错信息
    tail -f /path/to/application/logs/error.log | grep "connection"
    ```

2.  **验证网络连通性**
    使用 `telnet` 或 `nc` 测试应用服务器到 KingbaseES V9 数据库服务器的端口（默认 5432）连通性。
    ```bash
    # 测试 TCP 端口连通性
    telnet <db_ip> 5432
    # 或者使用 nc
    nc -zv <db_ip> 5432
    ```

3.  **检查数据库连接数与进程**
    登录数据库（如有其他可用连接或通过控制台），检查当前连接数是否达到上限。
    ```sql
    -- 查看当前连接数
    SELECT count(*) FROM sys_stat_activity;
    -- 查看连接数配置上限
    SHOW max_connections;
    ```

4.  **分析长事务与锁等待**
    检查是否有长事务占用连接未提交，或是否存在严重的锁等待。
    ```sql
    -- 查找运行时间超过 5 分钟的会话
    SELECT pid, usename, datname, query, state, age(now(), query_start)
    FROM sys_stat_activity
    WHERE state != 'idle' AND age(now(), query_start) > interval '5 minutes';
    ```

5.  **检查服务端资源与日志**
    查看操作系统层面的 CPU、内存使用情况，以及 KingbaseES V9 的系统日志（`sys_log` 或 `sys_logdir` 下的日志文件）。
    ```bash
    # 查看系统负载
    top -bn1
    # 查看数据库日志（路径依实际配置而定）
    tail -n 100 /opt/kingbase/data/log/kingbase.log
    ```

## 四、解决方案

针对上述排查结果，采取以下对应措施：

### 1. 连接数耗尽处理
若 `max_connections` 已用满，立即清理非关键业务连接或杀掉长事务。
```sql
-- 杀掉占用连接数最多的会话（谨慎操作）
SELECT sys_terminate_backend(pid) FROM sys_stat_activity
WHERE state != 'idle' AND query_start < now() - interval '10 minutes'
ORDER BY query_start ASC
LIMIT 10;
```
**调整配置**：若业务量确实增长，需修改 `kingbase.conf` 中的 `max_connections` 参数并重启数据库（需在业务低峰期进行）。

### 2. 网络与防火墙修复
若网络不通，检查中间网络设备（交换机、防火墙、LB）策略，确保 5432 端口开放。
*   **操作**：联系网络团队确认防火墙规则是否变更，或检查应用服务器与数据库服务器之间的路由是否通畅。

### 3. 资源瓶颈优化
若 CPU 或内存耗尽，优先优化慢 SQL 或扩容资源。
*   **操作**：
    *   识别并优化慢查询（使用 `sys_explain` 分析执行计划）。
    *   若为内存不足，检查 `kingbase.conf` 中的 `shared_buffers` 和 `work_mem` 配置是否合理。
    *   在资源紧张时，考虑临时增加只读节点分担读负载。

### 4. 认证与配置修正
检查 `sys_hba.conf` 是否限制了特定 IP 或网段。
*   **操作**：确认 `sys_hba.conf` 中 `host all all 0.0.0.0/0 md5` 或具体网段配置正确，修改后需执行 `sys_reload` 生效。

### 5. 进程异常恢复
若数据库进程挂死且无法响应，且无法通过常规手段恢复，需评估重启必要性。
*   **操作**：
    *   优先尝试重启 KingbaseES V9 实例（`kingbase_ctl -M fast restart` 或 `stop` 后 `start`）。
    *   若使用高可用架构（如 KES RAC 或 KES ADC），优先切换主备节点，避免单点重启。

## 五、预防措施

为避免此类故障再次发生，建议实施以下措施：

1.  **连接池管理**：在应用层配置合理的连接池大小（建议设置为 `max_connections` 的 70%-80%），并设置连接超时和最大等待时间。
2.  **监控告警**：部署 KMonitor 或第三方监控工具，对 KingbaseES V9 的连接数、CPU、内存、长事务进行实时告警，阈值设定为连接数的 80%。
3.  **慢 SQL 治理**：定期分析慢查询日志，建立索引优化机制，防止长事务拖死连接。
4.  **配置审计**：定期审计 `kingbase.conf` 和 `sys_hba.conf`，确保配置与业务规模匹配，避免硬编码错误。
5.  **高可用架构**：在生产环境部署 KES RAC 或 KES ADC 等高可用方案，确保单点故障时业务自动切换。

## 结语

若上述排查步骤均无法解决连接失败问题，且数据库日志中出现未知的内部错误码（如 `FATAL: could not lock shared memory segment` 等），可能是 KingbaseES V9 内核层面的深层问题。此时请立即联系电科金仓（原人大金仓）技术支持团队，提供完整的日志文件、核心转储（core dump）及环境信息，以便进行深度分析。

## FAQ

**Q: KingbaseES 连接失败怎么办？**
A: 首先检查应用端报错日志，确认是网络超时还是连接数耗尽。使用 `telnet` 测试数据库端口连通性。若网络正常，登录数据库查看 `sys_stat_activity`，确认连接数是否达到 `max_connections` 上限。若连接数已满，需清理长事务或调整配置。若问题依旧，检查 `sys_hba.conf` 配置及防火墙策略，必要时联系技术支持。

**Q: KingbaseES 报错 Connection refused 如何解决？**
A: "Connection refused"通常表示端口未监听或防火墙拦截。首先确认 KingbaseES V9 服务是否正在运行，检查 `kingbase.conf` 中的 `port` 参数。其次，检查服务器防火墙（如 iptables、firewalld）是否允许 5432 端口入站。若服务正常但端口未通，可能是网络路由问题或安全组策略限制，需排查网络链路。

**Q: KingbaseES 连接数满了怎么快速清理？**
A: 立即执行 SQL 查询 `SELECT pid FROM sys_stat_activity WHERE state != 'idle' ORDER BY query_start ASC` 找出最老的会话。对非关键业务或长事务，使用 `SELECT sys_terminate_backend(pid)` 强制断开。若无法登录，需通过操作系统工具（如 `kill -9`）结束数据库进程（最后手段），或检查 `kingbase.conf` 中的 `max_connections` 是否设置过小。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。文中涉及的技术参数及操作建议均基于电科金仓（原人大金仓）官方文档及行业通用标准。
