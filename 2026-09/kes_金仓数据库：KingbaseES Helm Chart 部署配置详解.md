# 金仓数据库：KingbaseES Helm Chart 部署配置详解

本文以金仓数据库为背景，围绕常见业务场景梳理技术思路、实施路径与注意事项。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


在云原生架构日益普及的今天，将传统企业级数据库迁移至 Kubernetes 环境已成为提升资源利用率、实现自动化运维的重要路径。对于正在评估或已经采用电科金仓（原人大金仓）KingbaseES 的企业而言，掌握基于 Helm Chart 的容器化部署能力，意味着能够利用 K8s 的原生调度、弹性伸缩和自我修复机制，构建更具韧性的高可用数据库集群。通过 Helm 封装部署逻辑，您可以将复杂的 KingbaseES 配置参数化，实现“一键”环境交付，确保在版本迭代或灾备切换时，主备集群配置能同步更新，大幅降低人工操作带来的不一致性风险。

本文将引导您完成 KingbaseES 在 Kubernetes 集群中的 Helm Chart 部署全流程。您无需从零编写所有 YAML 文件，而是通过复用经过验证的 Chart 模板，结合自定义的 `values.yaml` 配置文件，快速拉起 KingbaseES 实例。操作完成后，您将拥有一个符合生产标准、参数配置精准且具备基本高可用能力的 KingbaseES 数据库服务，为上层应用提供稳定可靠的数据存储底座。

## 一、前置条件与环境准备

在开始部署之前，您需要确保本地环境和目标 Kubernetes 集群已满足以下要求。这一步是成功部署的基础，任何缺失都可能导致 Helm 安装失败或数据库启动异常。

1.  **Kubernetes 集群环境**
    *   您需要拥有一个运行正常的 Kubernetes 集群（版本建议 v1.20+）。
    *   确保 `kubectl` 命令行工具已安装，并且配置了正确的 kubeconfig 上下文，能够连通集群 API Server。
    *   **预期结果**：执行 `kubectl get nodes` 能正常返回集群节点状态。

2.  **Helm 客户端**
    *   安装 Helm v3.x 版本。Helm 是 Kubernetes 的包管理工具，用于简化 Chart 的查找、安装、升级和卸载。
    *   **预期结果**：执行 `helm version` 返回版本号信息。

3.  **KingbaseES Helm Chart 资源**
    *   获取 KingbaseES 的 Helm Chart。通常这可以通过添加官方或内部仓库获得，或者从 Git 仓库拉取 Chart 源码。
    *   确保您拥有 KingbaseES 的授权文件（License），通常以 Secret 形式挂载或配置在 Chart 中。
    *   **预期结果**：Chart 目录结构清晰，包含 `Chart.yaml`、`values.yaml` 和模板文件。

4.  **持久化存储配置**
    *   Kubernetes 集群需支持动态或静态持久化存储类（StorageClass）。KingbaseES 数据目录需要持久卷（PV）支持，以防止 Pod 重启导致数据丢失。
    *   **预期结果**：执行 `kubectl get sc` 能看到可用的 StorageClass。

## 二、Helm Chart 部署操作步骤

本部分将详细演示如何通过自定义配置参数，部署一个基础的 KingbaseES 单实例或主备集群。我们将通过修改 `values.yaml` 来定义数据库实例的行为。

### 步骤 1：准备自定义配置文件 (values.yaml)

Helm 的核心优势在于配置与代码分离。不要直接修改 Chart 中的默认 `values.yaml`，而是创建一个自定义文件 `kingbase-custom-values.yaml`。

```yaml
# 示例：kingbase-custom-values.yaml
replicaCount: 1  # 副本数，若部署主备集群，需根据 Chart 逻辑调整

image:
  repository: your-registry/kingbasees/v9
  tag: "latest"  # 指定 KingbaseES V9 版本镜像
  pullPolicy: IfNotPresent

# 数据库实例配置
kingbase:
  user: kadmin       # 管理员用户名
  password: "your_secure_password"
  database: mydb   # 默认创建的数据库名

  # 关键：挂载持久化存储
  dataVolume:
    enabled: true
    size: 20Gi     # 根据业务数据容量规划，建议预留 1.5 倍空间
    storageClass: "standard" # 替换为实际可用的 StorageClass

# 环境变量配置：映射 kingbase.conf 参数
env:
  - name: KES_SHARED_BUFFERS
    value: "256MB"
  - name: KES_EFFECTIVE_CACHE_SIZE
    value: "1GB"

# 资源限制
resources:
  limits:
    cpu: "2"
    memory: "4Gi"
  requests:
    cpu: "1"
    memory: "2Gi"
```

**操作说明**：
*   确保 `image.repository` 指向您私库中有效的 KingbaseES V9 镜像。
*   `kingbase.user` 和 `password` 必须设置，用于后续连接验证。
*   `dataVolume` 是持久化数据的关键，务必确认 `storageClass` 在集群中存在。

**预期结果**：
本地生成 `kingbase-custom-values.yaml` 文件，内容符合 YAML 语法规范。

### 步骤 2：添加 Helm Repository 并更新

如果您使用的是第三方或内部维护的 Chart 仓库，需要先添加仓库。

```bash
# 添加电科金仓 Helm Chart 仓库（示例地址，请替换为实际地址）
helm repo add kingbasees https://charts.your-company.com/kingbasees
helm repo update
```

**操作说明**：
此步骤确保 Helm 能下载到最新的 Chart 模板。

**预期结果**：
终端显示 `Hangin there...` 直至完成，并提示 `Updated local cache of available chart versions`。

### 步骤 3：执行 Helm Install 命令

使用 `-f` 参数指定您的自定义配置文件进行部署。

```bash
helm install kingbase-primary kingbasees/kingbasees \
  -f kingbase-custom-values.yaml \
  -n kingbase-namespace \
  --create-namespace
```

**参数解析**：
*   `kingbase-primary`：释放的名称（Release Name）。
*   `kingbasees/kingbasees`：Chart 的路径（仓库名/Chart名）。
*   `-f`：指定自定义值文件。
*   `-n`：指定部署的命名空间，`--create-namespace` 会自动创建该命名空间。

**预期结果**：
终端输出包含 `STATUS: deployed`，表示 Pod 已调度并开始启动。

### 步骤 4：检查 Pod 状态

等待容器镜像拉取和数据库初始化完成。

```bash
kubectl get pods -n kingbase-namespace
```

**预期结果**：
所有 Pod 状态应为 `Running`，且 `READY` 列显示 `1/1`（单实例）或相应主备比例。若状态为 `CrashLoopBackOff`，请查看日志排查配置错误。

## 三、验证部署结果

部署完成后，必须验证数据库是否可连接且配置是否生效。

1.  **获取服务端口**
    如果 Service 类型为 `NodePort` 或 `LoadBalancer`，获取访问端口：
    ```bash
    kubectl get svc -n kingbase-namespace
    ```

2.  **连接数据库**
    使用 `ksql` 客户端（需确保本地或跳板机已安装 KingbaseES 客户端工具）连接数据库：
    ```bash
    ksql -h <Service-IP> -p <Port> -U kadmin -d mydb
    ```
    输入密码后，若能进入 `kingbase=#` 提示符，说明网络连通且数据库服务正常。

3.  **验证配置参数**
    在 `ksql` 中执行以下 SQL，检查之前通过 `env` 注入的参数是否生效：
    ```sql
    SELECT name, setting FROM sys_settings WHERE name = 'shared_buffers';
    ```
    **预期结果**：
    返回的 `setting` 值应与您配置文件中设置的一致。这证明了环境变量注入机制在 KingbaseES 容器中工作正常。

## 四、注意事项与常见坑

在实操过程中，以下关键点极易被忽视，导致部署失败或性能隐患。

> **⚠️ 存储性能陷阱**
> 在生产环境中，切勿使用默认的空闲存储类。KingbaseES 对 IOPS 要求较高，建议使用 SSD 类型的 StorageClass，并考虑将 WAL 日志目录与数据文件目录分离挂载，以提升写入性能。

> **⚠️ 资源限制不足**
> 许多新手在 `values.yaml` 中未设置 `resources.limits`。在 Kubernetes 中，如果没有设置 Limit，Pod 可能占用过多 Node 资源导致其他服务被驱逐，或者因 OOM（内存溢出）被内核杀死。请务必根据服务器物理内存的 40%-60% 合理分配 `memory` 限制。

> **⚠️ 镜像拉取策略**
> 如果镜像存储在私有仓库，务必在 `image` 字段下配置 `imagePullSecrets`，否则 Pod 将因 `ImagePullBackOff` 无法启动。
> ```yaml
> imagePullSecrets:
>   - name: my-registry-secret
> ```

> **⚠️ 配置参数优先级**
> KingbaseES 的参数级别分为 internal, kingbase, sighup, superuser-backend, backend, superuser, user。通过 Helm 环境变量注入的通常是 `superuser` 或 `user` 级别的参数。对于 `internal` 或 `kingbase`（启动时锁定）级别的参数，无法通过环境变量动态修改，必须通过挂载自定义的 `kingbase.conf` 文件并在启动脚本中指定，这需要根据具体参数级别查阅官方文档。

## 结语

通过 Helm Chart 部署 KingbaseES，您不仅实现了数据库的容器化，更引入了声明式配置管理的最佳实践。这种模式极大地简化了多环境（开发、测试、生产）的交付复杂度。

**下一步建议**：
1.  **高可用演练**：尝试修改 `values.yaml` 中的副本数或集群模式，部署一主一备架构，并测试故障切换流程。
2.  **监控集成**：结合 Prometheus Operator，将 KingbaseES 的指标暴露出来，实现可视化的性能监控。
3.  **备份策略**：配置 CronJob 定期执行 `sys_dump` 或物理备份，并将备份数据同步至对象存储或异地集群，确保数据安全。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准
