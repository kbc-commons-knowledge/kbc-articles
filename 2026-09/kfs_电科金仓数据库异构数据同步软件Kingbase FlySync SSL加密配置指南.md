# 电科金仓数据库异构数据同步软件Kingbase FlySync SSL加密配置指南

结合金仓数据库的落地实践，本文对核心概念、操作步骤与验证方法进行了系统整理。

![文章示意图](http://192.168.0.139:8001/images/1ff5d00e23ef.png)


本文旨在为已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师提供SSL加密配置的全流程指导。通过配置SSL，可保障源数据库与KFS之间、KFS与目标数据库之间的数据传输安全，防止敏感数据在传输过程中被窃听或篡改。

## 1. 环境准备

在开始配置前，需确保服务器具备生成和管理SSL证书的基础条件。

### 1.1 系统工具检查
确保服务器已安装 `openssl` 工具。不同发行版安装命令如下：
- CentOS/RHEL: `yum install openssl`
- Ubuntu/Debian: `apt-get install openssl`

### 1.2 目录与权限规划
建议创建独立的SSL证书目录，例如 `/opt/kingbase/kfs/ssl/`。务必将证书文件权限设置为仅所有者可读写（600），以符合安全合规要求，防止私钥泄露。

## 2. SSL证书生成

KFS支持通过SSL加密连接数据库。本步骤使用 `openssl` 生成自签名证书，适用于测试环境或内网隔离环境。生产环境建议使用内部CA签发的证书。

### 2.1 生成CA与服务器证书
执行以下命令生成CA私钥、CA证书、服务器私钥及服务器证书。

```bash
# 1. 生成CA私钥
openssl genrsa -out ca-key.pem 2048

# 2. 生成CA证书（有效期10年）
openssl req -new -x509 -key ca-key.pem -out ca-cert.pem -days 3650 -subj "/CN=KingbaseCA"

# 3. 生成服务器私钥
openssl genrsa -out server-key.pem 2048

# 4. 生成服务器证书请求
openssl req -new -key server-key.pem -out server-req.pem -subj "/CN=kfs-server"

# 5. 签署服务器证书
openssl x509 -req -in server-req.pem -CA ca-cert.pem -CAkey ca-key.pem -CAcreateserial -out server-cert.pem -days 3650
```

**预期结果**：当前目录下生成 `ca-cert.pem`, `server-cert.pem`, `server-key.pem` 等文件。
**验证方法**：执行 `ls -l *.pem` 确认文件存在且非空。

### 2.2 部署证书
将生成的证书移动到KFS指定目录，并修改权限。

```bash
cp *.pem /opt/kingbase/kfs/ssl/
chown kingbase:kingbase /opt/kingbase/kfs/ssl/*.pem
chmod 600 /opt/kingbase/kfs/ssl/*.pem
```

**预期结果**：证书文件位于指定目录，且仅owner可读写。

## 3. KFS服务端配置

KFS通过配置文件开启SSL功能。不同部署方式下配置文件路径可能不同，通常位于安装根目录或 `/etc/kingbase/kfs/` 下的 `flysync.ini`。

### 3.1 修改全局SSL配置
在 `flysync.ini` 的 `[security]` 段落中添加或修改SSL相关参数。

```ini
[security]
# 开启SSL加密
ssl_enable = true
# 指定CA证书路径，用于验证对端证书
ssl_ca = /opt/kingbase/kfs/ssl/ca-cert.pem
# 指定服务器证书路径
ssl_cert = /opt/kingbase/kfs/ssl/server-cert.pem
# 指定服务器私钥路径
ssl_key = /opt/kingbase/kfs/ssl/server-key.pem
```

⚠️ **警告**：修改配置文件前请备份原文件。若私钥路径错误或权限不足，KFS服务将无法启动。

**预期结果**：配置文件语法检查通过。

## 4. 数据源/目标端配置

KFS作为客户端连接源库和目标库时，需在对应的数据源配置段中指定SSL参数。若数据库端已启用SSL且仅需单向验证（KFS验证数据库证书），则只需配置 `ssl_ca`；若需双向认证，还需配置客户端证书和私钥。

### 4.1 配置数据源SSL
在 `flysync.ini` 中找到对应的 `[source:source_name]` 或 `[target:target_name]` 段落，添加SSL参数。

```ini
[source:my_source]
host = 192.168.1.100
port = 54321
# 开启SSL
ssl = true
# 信任的CA证书
ssl_ca = /opt/kingbase/kfs/ssl/ca-cert.pem
# 若需双向认证，取消以下注释并配置正确路径
# ssl_cert = /opt/kingbase/kfs/ssl/client-cert.pem
# ssl_key = /opt/kingbase/kfs/ssl/client-key.pem
```

**预期结果**：配置保存成功，KFS在连接该数据源时将尝试SSL握手。

## 5. 验证测试

配置完成后，需通过日志和网络工具验证SSL链路是否生效。

### 5.1 启动任务并检查日志
启动一个包含SSL配置的数据同步任务，并观察日志输出。

```bash
# 使用命令行工具启动任务（具体命令视部署方式而定）
./kfsctl start --task my_ssl_task
```

**预期结果**：任务状态变为 `RUNNING` 或 `SYNCING`。
**验证方法**：查看KFS日志文件（通常位于 `logs/` 目录），搜索关键词 `SSL` 或 `Handshake`。
- **成功标志**：日志中出现类似 `SSL connection established` 或 `Cipher: AES256-SHA` 的信息。
- **失败标志**：日志中出现 `SSL handshake failed` 或 `Certificate verification failed`。

### 5.2 网络层验证（可选）
使用 `openssl` 命令行测试KFS服务端或数据库端口的SSL握手。

```bash
# 测试KFS服务端SSL端口（假设为8089或自定义端口）
openssl s_client -connect <kfs_server_ip>:<kfs_ssl_port> -CAfile /opt/kingbase/kfs/ssl/ca-cert.pem
```

**预期结果**：返回 `Verify return code: 0 (ok)` 表示握手成功。

## 6. 常见问题

### Q：配置SSL后同步任务启动失败，日志报错 "SSL handshake failed"
**A：** 请检查以下几点：1. `flysync.ini` 中证书路径是否正确，确认KFS运行用户有读取权限；2. 证书是否过期（使用 `openssl x509 -in cert.pem -noout -dates` 检查）；3. 源/目标数据库服务端是否真正开启了SSL，且KFS使用的CA证书是否被数据库信任。

### Q：如何确认数据确实是通过SSL加密传输的？
**A：** 1. 查看KFS日志中的 `Cipher` 信息，确认使用了加密套件；2. 使用 `tcpdump` 或 `Wireshark` 抓取流量，检查SSL握手包（Client Hello/Server Hello）及后续数据包是否为加密载荷，无法直接读取明文SQL。

### Q：支持哪些数据库类型的SSL加密？
**A：** KFS支持主流关系型数据库的SSL连接，包括但不限于 Oracle, MySQL, PostgreSQL, KingbaseES, SQL Server 等。具体需参考官方技术资料中对应数据库版本的SSL支持说明。

### Q：自签名证书在生产环境是否安全？
**A：** 自签名证书适用于测试或内网隔离环境。生产环境建议使用由内部CA或公共CA签发的证书，并在KFS中配置 `ssl_ca` 指向该CA证书以建立信任链。

### Q：修改SSL配置后需要重启什么？
**A：** 1. 修改 `flysync.ini` 中的全局SSL参数后，需重启KFS服务端进程；2. 修改特定Source/Target的SSL参数后，需重启对应的同步任务或重新加载配置。重启服务的具体命令视部署方式（Systemd/init.d/Docker）而定，请根据实际环境执行。
