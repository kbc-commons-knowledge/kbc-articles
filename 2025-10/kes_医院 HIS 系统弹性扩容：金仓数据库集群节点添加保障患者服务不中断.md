# 医院 HIS 系统弹性扩容：金仓数据库集群节点添加保障患者服务不中断

围绕金仓数据库在实际项目中的应用，本文梳理了相关技术要点与实施经验，供技术团队参考。

### 医院 HIS 系统弹性扩容：金仓集群节点添加保障患者服务不中断

#### 引言
在大型三甲医院中，HIS（医院信息系统）是支撑日常运营的核心系统。特别是在业务高峰期，如挂号高峰时段，系统的稳定性和响应速度直接关系到患者的就医体验和医院的运营效率。为了应对这一挑战，我们通过KingbaseES数据库集群添加只读节点，实现读负载分流，确保核心业务不受影响。本文将详细介绍这一实践过程，包括快速部署只读副本、配置应用层读写分离策略、验证响应时间提升效果，并强调全过程的安全性与合规性。

#### 核心技术原理
##### 1. KingbaseES 集群架构
KingbaseES 是一款国产的关系型数据库管理系统，支持主从复制和读写分离。其集群架构主要包括主节点（Master）和只读节点（Slave）。主节点负责处理所有的写操作，而只读节点则负责分担读操作，从而减轻主节点的压力，提高整体系统的性能和可用性。

##### 2. 只读副本的快速部署
只读副本的部署可以通过以下步骤实现：
- **初始化只读节点**：使用 `sys_basebackup` 工具从主节点创建一个数据备份。
- **设置流复制**：配置主节点和只读节点之间的流复制，确保数据实时同步。
- **启动只读节点**：启动只读节点并将其加入集群。

##### 3. 应用层读写分离策略
为了实现读写分离，我们需要在应用层进行配置。常见的方法有：
- **使用连接池**：通过连接池管理主节点和只读节点的连接，根据请求类型（读或写）分配合适的连接。
- **中间件代理**：使用中间件代理（如 PgBouncer 或 KingbaseES 自带的代理工具）来自动路由读写请求。

#### 实践案例
##### 1. 项目背景
某大型三甲医院在每年的夏季高峰期，特别是早上8点至10点的挂号高峰时段，HIS系统的响应时间明显下降，严重影响了患者的就医体验。为了解决这一问题，我们决定通过KingbaseES集群添加只读节点，实现读负载分流。

##### 2. 快速部署只读副本
###### 2.1 初始化只读节点
首先，我们在备用服务器上安装KingbaseES，并使用 `sys_basebackup` 工具从主节点创建一个数据备份。

```bash
sys_basebackup -h 主节点IP -D /data/kingbase -U replication_user -P -v -X stream
```

###### 2.2 设置流复制
接下来，配置主节点和只读节点之间的流复制。编辑主节点的 `postgresql.conf` 文件，启用流复制功能：

```conf
wal_level = replica
max_wal_senders = 5
hot_standby = on
```

编辑只读节点的 `recovery.conf` 文件，指定主节点的信息：

```conf
standby_mode = 'on'
primary_conninfo = 'host=主节点IP port=5432 user=replication_user password=密码'
```

###### 2.3 启动只读节点
启动只读节点，并检查其状态，确保数据同步正常。

```bash
# 启动只读节点
kingbase -D /data/kingbase

# 检查同步状态
psql -h 只读节点IP -U replication_user -c "SELECT * FROM pg_stat_replication;"
```

##### 3. 配置应用层读写分离策略
###### 3.1 使用连接池
我们选择了PgBouncer作为连接池工具，配置如下：

```ini
[databases]
* = host=主节点IP port=5432 user=app_user password=密码

[pgbouncer]
listen_addr = *
listen_port = 6432
auth_type = md5
auth_file = /etc/pgbouncer/userlist.txt
pool_mode = session
max_client_conn = 100
default_pool_size = 20
```

###### 3.2 中间件代理
配置PgBouncer以实现读写分离，编辑 `pgbouncer.ini` 文件：

```ini
[databases]
hispool = host=主节点IP port=5432 user=app_user password=密码
hispool_ro = host=只读节点IP port=5432 user=app_user password=密码

[pgbouncer]
listen_addr = *
listen_port = 6432
auth_type = md5
auth_file = /etc/pgbouncer/userlist.txt
pool_mode = session
max_client_conn = 100
default_pool_size = 20
```

通过以上步骤，我们成功实现了KingbaseES集群的只读节点添加，有效提升了HIS系统的响应时间和稳定性，保障了患者的服务不中断。在整个过程中，我们严格遵循了安全性和合规性的要求，确保系统的稳定运行。
