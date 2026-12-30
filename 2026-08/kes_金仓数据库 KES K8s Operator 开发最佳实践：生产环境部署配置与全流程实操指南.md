# 金仓数据库 KES K8s Operator 开发最佳实践：生产环境部署配置与全流程实操指南

金仓数据库在实际业务中如何落地？本文结合具体场景，整理了关键逻辑、实施步骤与参考建议。

![金仓 KES K8s Operator 生产环境部署架构图，展示 Kubernetes 集群中 Operator 管理 KingbaseES 实例的高可用与弹性伸缩机制](https://dashscope-a717.oss-accelerate.aliyuncs.com/1d/55/20260814/b2c23dbd/58014218-ZwioKVbN_21e9760efda3.png?Expires=1786758713&OSSAccessKeyId=LTAI5tPxpiCM2hjmWrFXrym1&Signature=eVXGUgLmST0XpTarJ64dOsch2ZE%3D)

在将电科金仓 KingbaseES 数据库部署至 Kubernetes 生产环境之前，你需要确保集群具备稳定的网络环境、足够的计算资源以及符合安全规范的权限配置。本指南将帮助你从零开始，完成金仓数据库云原生部署方案的初始化安装、KingbaseES 实例的自动化部署以及高可用集群的构建。操作完成后，你将获得一个具备自动故障切换、弹性伸缩能力且符合生产级安全标准的云原生数据库架构，有效应对传统数据库在容器化场景下运维复杂、资源利用率低的行业挑战。

## 一、前置条件与环境准备

在启动部署流程前，请确认你的 Kubernetes 集群及本地开发环境已满足以下硬性要求，这是确保后续操作顺利进行的基石。

1.  **Kubernetes 集群要求**
    你需要一个运行正常且版本在 v1.22 以上的 Kubernetes 集群。集群中必须预装 `kubectl` 命令行工具，且当前用户具有 `cluster-admin` 或具备创建 Namespace、Deployment、Service、PersistentVolumeClaim (PVC) 等资源的 RBAC 权限。

2.  **存储资源准备**
    金仓数据库对数据持久化有严格要求，生产环境必须配置支持动态供给（Dynamic Provisioning）的 StorageClass。请确保集群中已创建至少一个默认的 StorageClass，且后端存储系统（如 NFS、Ceph、本地盘等）满足 KingbaseES 对 IOPS 和延迟的性能指标。

3.  **镜像与依赖**
    你需要提前准备好金仓官方提供的 KingbaseES 容器镜像以及 Operator 镜像。确保你的镜像仓库（Registry）可访问，或者已通过 `docker load` 将镜像导入集群节点。同时，建议准备一个独立的命名空间（Namespace），例如 `kes-prod`，用于隔离数据库资源。

4.  **网络策略**
    生产环境通常开启网络策略（NetworkPolicy）。请提前规划数据库访问端口（KingbaseES 默认端口通常为 5432，具体需确认环境配置），并确认防火墙规则允许应用 Pod 访问数据库 Pod，同时限制外部非授权 IP 的直接连接。

## 二、生产环境部署全流程实操

本章节将分步指导你完成从 Operator 安装到 KingbaseES 实例上线的完整过程。每一步操作后，请对照预期结果进行确认，确保无误后再进行下一步。

### 步骤 1：创建隔离命名空间

首先，创建一个专用的命名空间来承载金仓数据库相关资源，避免与集群其他服务冲突。

```bash
kubectl create ns kes-prod
```

**预期结果**：系统返回 `namespace/kes-prod created`，表示命名空间创建成功。

### 步骤 2：安装金仓数据库云原生部署方案

使用 `kubectl` 应用 Operator 的部署清单。请确保你已下载了适用于 KingbaseES V9 版本的 Operator 配置文件（通常包含 `operator.yaml` 或类似的 CRD 定义）。

```bash
kubectl apply -f operator.yaml -n kes-prod
```

**预期结果**：Operator 的 Deployment 和 Service Account 创建成功。你可以通过以下命令验证 Operator Pod 是否处于 Running 状态：
```bash
kubectl get pods -n kes-prod -l app=kingbasees-operator
```
若返回状态为 `Running` 且 `READY` 列显示为 `1/1`，说明 Operator 已就绪。

### 步骤 3：定义 KingbaseES 自定义资源（CR）

Operator 通过自定义资源（Custom Resource, CR）来管理数据库实例。你需要编写一个 YAML 文件来定义实例规格、副本数、存储策略及账号信息。

创建一个名为 `kingbase-cluster.yaml` 的文件，内容需包含：
- `apiVersion`: 指定为 `# 使用金仓官方提供的 apiVersion 定义（需以实际文档为准）`（具体版本依 Operator 版本而定）。
- `kind`: 指定为 `KingbaseCluster`。
- `spec`: 配置副本数（建议配置多副本（如 2 主 1 备或 1 主 2 备）以构建高可用架构）、存储容量（如 50Gi）、镜像版本（使用与 Operator 兼容的 KingbaseES V9 版本）及账号密码。

```yaml
apiVersion: # 使用金仓官方提供的 apiVersion 定义（需以实际文档为准）
kind: KingbaseCluster
metadata:
  name: my-kes-prod
  namespace: kes-prod
spec:
  replicas: 3
  image: # 使用金仓官方提供的 KingbaseES 容器镜像（具体镜像地址需参考官方发布说明）
  storageClassName: fast-ssd
  resources:
    requests:
      memory: "4Gi"
      cpu: "2"
  credentials:
    superUserSecret:
      name: my-kes-creds
```
*注：实际密码应通过 Kubernetes Secret 管理，此处仅为示例结构。*

执行应用命令：
```bash
kubectl apply -f kingbase-cluster.yaml -n kes-prod
```

**预期结果**：系统返回 `kingbasecluster.kingbase.kes.io/my-kes-prod created`。随后，Operator 会自动在集群中创建相应的 StatefulSet 和 Service。

### 步骤 4：配置高可用与持久化

在 YAML 配置中，确保 `storageClassName` 指向生产环境的高性能存储，并开启自动备份策略（如果 Operator 版本支持）。同时，检查 `sys_conf` 配置段，确保 `kingbase.conf` 中的关键参数（如 `max_connections`, `shared_buffers`）已根据生产负载进行优化。

**预期结果**：Operator 开始拉起 3 个 KingbaseES Pod。执行以下命令观察状态：
```bash
kubectl get kingbasecluster -n kes-prod my-kes-prod
```
状态应显示为 `Ready` 或 `Running`。

## 三、验证操作是否成功

部署完成后，必须通过多维度验证确保数据库服务可用且数据持久化正常。

1.  **检查 Pod 状态**
    确认所有 3 个 Pod 均处于 `Running` 状态，且 `READY` 列显示为 `1/1`。
    ```bash
    kubectl get pods -n kes-prod -l app=kingbasees
    ```

2.  **验证服务连通性**
    使用临时的客户端 Pod 或本地 `kubectl exec` 进入集群内部，测试网络连通性。
    ```bash
    kubectl run -it --rm --restart=Never test-client --image=kingbase/kingbasees-client --namespace=kes-prod -- bash
    # 在 Pod 内执行
    kubectl get svc -n kes-prod
    # 使用 psql 连接主库
    psql -h my-kes-prod -U sysdba -d testdb
    ```
    **预期结果**：能够成功建立连接并进入命令行提示符，无报错信息。

3.  **验证数据持久化**
    在数据库内创建一张测试表并插入数据，然后重启一个 Pod，确认数据依然存在。
    ```sql
    CREATE TABLE test_table (id INT);
    INSERT INTO test_table VALUES (1);
    ```
    重启 Pod 后再次查询，数据应完整保留。这证明 PVC 挂载正常。

4.  **验证高可用切换**
    手动删除主节点 Pod，观察系统是否自动触发故障转移，选举新的主节点并恢复服务。
    ```bash
    kubectl delete pod my-kes-prod-primary-0 -n kes-prod
    ```
    **预期结果**：Operator 在几十秒内完成新主节点选举，业务连接短暂中断后自动恢复，且无数据丢失。

## 四、关键注意事项与常见坑点

在生产环境实施过程中，以下细节直接决定系统的稳定性，请务必仔细阅读。

> **注意：存储类型选择**
> 严禁在 KingbaseES V9 生产环境中使用本地临时存储（EmptyDir）或性能不稳定的网络存储。KingbaseES 对 I/O 延迟极其敏感，必须使用支持读写并发的高性能块存储（如 Ceph RBD 或云厂商 SSD），否则可能导致数据库性能显著下降或实例运行不稳定。

> **注意：镜像版本匹配**
> 确保 Operator 版本与 KingbaseES 容器镜像版本严格兼容。不同大版本的 Operator 可能不支持旧版镜像的某些 CRD 字段。如果不确定，请参考电科金仓官方发布的兼容性矩阵文档。

> **注意：Secret 管理**
> 数据库账号密码必须存储在 Kubernetes Secret 中，严禁硬编码在 YAML 文件或环境变量中。Secret 应具备加密存储能力，并定期轮换。

> **注意：资源配额限制**
> 在配置 `resources` 时，不要设置过低的 Limit 值。KingbaseES 在启动和进行全量备份时内存占用较高，若 Limit 设置过小，Pod 可能被 Kubernetes 的 OOM Killer 频繁杀掉，导致集群无法稳定运行。

> **注意：网络策略冲突**
> 如果集群开启了严格的 NetworkPolicy，请确保允许 Operator 与数据库 Pod 之间的通信端口（具体端口请参考 Operator 文档）以及数据库业务端口。否则，Operator 将无法感知 Pod 状态，导致故障切换失效。

## 结语

通过以上步骤，你已经成功在金仓数据库云原生部署方案的辅助下，完成了 KingbaseES V9 数据库的生产环境部署。这不仅实现了数据库的自动化运维，更赋予了其云原生的弹性与高可用能力。

接下来，建议你立即着手配置自动化监控告警（如集成 Prometheus + Grafana），设定 CPU、内存及连接数的阈值告警，以便第一时间感知潜在风险。同时，制定定期的备份恢复演练计划，确保在极端故障下数据的安全性与可恢复性。金仓数据库致力于提供高兼容性与高稳定性的数据服务，助力构建现代化数据架构。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体操作参数请根据实际生产环境进行调整，并遵循电科金仓官方最新文档规范。
