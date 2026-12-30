# 金仓数据库：KingbaseES KES RAC 共享存储集群 K8s 部署命令

在信创与数据库国产化替代持续推进的背景下，金仓数据库在核心系统中的应用日益广泛，本文对此展开说明。

![文章示意图](http://192.168.0.139:8001/images/3a81cb39267e.png)


在云原生架构日益普及的今天，将传统企业级数据库迁移至 Kubernetes (K8s) 平台已成为提升资源利用率、实现弹性伸缩和自动化运维的关键路径。对于电科金仓（原人大金仓）的 KingbaseES 而言，其共享存储集群（KES RAC）方案通过共享存储架构消除了数据冗余，显著提升了高并发场景下的读写性能与故障恢复速度。本文旨在为 DBA 和运维人员提供一套基于 K8s 部署金仓共享存储集群的实操指南，帮助你在云环境中快速构建高可用、易扩展的企业级数据库底座。

通过本文的操作，你将掌握在 K8s 环境中初始化金仓集群资源、配置共享存储卷以及启动集群节点的核心命令。预期结果是，你能够独立部署一个包含至少一主一备节点的金仓共享存储集群，并通过验证命令确认集群状态正常，具备承载核心业务的能力。

## 第一部分：前置条件

在开始部署金仓共享存储集群之前，确保你的环境满足以下基础要求，这是避免后续部署失败的关键。

1.  **Kubernetes 集群环境**
    *   你需要一个已就绪的 Kubernetes 集群（版本建议较新的稳定版本，具体兼容性请以金仓官方文档为准），且具备 `kubectl` 命令行工具的正确配置。
    *   集群中需部署好存储插件（CSI Driver），金仓共享存储集群依赖底层存储提供持久化卷（PV）。确保集群支持动态卷供给（Dynamic Provisioning）或已预置足够的静态 PV。

2.  **KingbaseES V9 镜像准备**
    *   获取电科金仓官方提供的 KingbaseES V9 Docker 镜像。
    *   确保镜像已推送到你的私有镜像仓库（Image Registry），并配置好 K8s 的 `imagePullSecrets`，以便 K8s 节点能够拉取镜像。
    *   注意：请确认镜像标签与你要部署的具体 V9 小版本一致（如具体的 V9 小版本号，具体以官方发布为准）。

3.  **权限与配置**
    *   拥有 K8s 集群的 `cluster-admin` 或具有创建 Namespace、Deployment、StatefulSet、Service 和 PersistentVolumeClaim 权限的服务账户。
    *   准备好 KingbaseES 的授权文件（License），通常以 Secret 或 ConfigMap 形式挂载到容器中。
    *   规划好集群的网络策略，确保主备节点之间以及客户端与集群 Service 之间的端口通信畅通（通常使用 54321 端口，具体以实际配置为准）。

4.  **共享存储资源**
    *   金仓共享存储集群（KES RAC）的核心在于“共享存储”。你需要确保底层存储系统（如 NFS、Ceph、GlusterFS 或云厂商提供的分布式存储）已就绪，并且 K8s 能够正确挂载这些共享目录供多个 Pod 同时读写。

## 第二部分：操作步骤

以下步骤演示如何在 K8s 中通过 YAML 资源和命令部署一个基础的金仓共享存储集群。为了简化流程，我们将重点放在核心资源的创建上。

### 步骤 1：创建部署命名空间与密钥

首先，创建一个独立的命名空间以隔离资源，并将 License 文件创建为 Kubernetes Secret。

```bash
# 1. 创建命名空间
kubectl create namespace kingbase-es-rac

# 2. 创建 License Secret
# 假设你的 license 文件在当前目录名为 kingbase.lic
kubectl create secret generic kingbase-license \
  --from-file=kingbase.lic=/path/to/your/license.lic \
  -n kingbase-es-rac
```

**预期结果**：执行 `kubectl get secret -n kingbase-es-rac` 应能看到 `kingbase-license` 创建成功。

### 步骤 2：配置共享存储持久卷（PV）和持久卷声明（PVC）

金仓共享存储集群需要所有节点访问同一份数据目录。以下 YAML 示例展示了如何定义一个基于 NFS 的共享存储 PVC（具体存储类型需根据实际环境调整）。

```yaml
# pv-pvc-rac.yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: kingbase-rac-data
spec:
  capacity:
    storage: 100Gi
  accessModes:
    - ReadWriteMany  # 关键：必须支持多节点读写
  nfs:
    server: <your-nfs-server-ip>
    path: /data/kingbase/rac
  persistentVolumeReclaimPolicy: Retain
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: kingbase-rac-pvc
  namespace: kingbase-es-rac
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 100Gi
  volumeName: kingbase-rac-data
  storageClassName: "" # 如果使用静态PV，留空；若用动态供给需指定SC
```

```bash
# 应用 PVC 配置
kubectl apply -f pv-pvc-rac.yaml -n kingbase-es-rac
```

**预期结果**：执行 `kubectl get pvc -n kingbase-es-rac`，状态应为 `Bound`，表示存储卷已挂载。

### 步骤 3：部署金仓共享存储集群（StatefulSet）

使用 StatefulSet 控制器来管理金仓集群的有状态副本。以下是一个简化的部署模板，包含主节点和备节点的配置逻辑（实际生产中通常通过配置文件或环境变量区分角色，此处展示基础结构）。

```yaml
# kingbase-rac-deployment.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: kingbase-rac-cluster
  namespace: kingbase-es-rac
spec:
  serviceName: "kingbase-rac-headless"
  replicas: 2  # 例如：1主1备
  selector:
    matchLabels:
      app: kingbase-rac
  template:
    metadata:
      labels:
        app: kingbase-rac
    spec:
      containers:
      - name: kingbase
        image: <your-registry>/kingbasees:v9-r6-c002
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 54321
          name: kingbase-port
        env:
        - name: LICENSE_FILE
          value: "/data/license/kingbase.lic"
        volumeMounts:
        - name: kingbase-data
          mountPath: /data/kingbase/data
        - name: license-volume
          mountPath: /data/license
        resources:
          requests:
            memory: "4Gi"
            cpu: "2"
          limits:
            memory: "8Gi"
            cpu: "4"
      volumes:
      - name: license-volume
        secret:
          secretName: kingbase-license
  volumeClaimTemplates:
  - metadata:
      name: kingbase-data
    spec:
      accessModes: ["ReadWriteMany"]
      resources:
        requests:
          storage: 100Gi
```

```bash
# 创建无头服务（Headless Service），用于内部节点发现
kubectl apply -f - <<EOF
apiVersion: v1
kind: Service
metadata:
  name: kingbase-rac-headless
  namespace: kingbase-es-rac
spec:
  clusterIP: None
  selector:
    app: kingbase-rac
  ports:
  - port: 54321
    targetPort: 54321
EOF

# 应用 StatefulSet 部署
kubectl apply -f kingbase-rac-deployment.yaml
```

**预期结果**：执行 `kubectl get pods -n kingbase-es-rac`，应看到两个 Pod 处于 `Running` 状态。

### 步骤 4：配置金仓集群参数

金仓共享存储集群的初始化通常需要在数据库启动前或首次启动时进行特定的初始化操作。这通常通过挂载一个初始化脚本或修改 `kingbase.conf` 来实现。

1.  进入第一个运行的 Pod（通常为主节点候选，具体 Pod 名称取决于 StatefulSet 配置）：
    ```bash
    kubectl exec -it -n kingbase-es-rac kingbase-rac-cluster-0 -- /bin/bash
    ```
2.  在容器内执行金仓的初始化或集群引导命令（具体命令取决于金仓提供的 Operator 或初始化脚本逻辑，以下为通用逻辑示意）：
    ```bash
    # 假设使用 kingbase 提供的初始化脚本，具体路径请以实际安装目录为准
    /opt/Kingbase/ES/V9/bin/initkingbase -D /data/kingbase/data
    # 或者启动数据库并配置共享内存参数，2GB仅为示例，生产环境请根据硬件配置调整
    /opt/Kingbase/ES/V9/bin/kingbase -D /data/kingbase/data -c shared_buffers=2GB
    ```
    *注意：在实际企业级部署中，强烈建议使用金仓提供的 K8s Operator 或自动化运维平台（如 KES OPS）来管理这些复杂的初始化步骤，以确保配置的一致性。*

**预期结果**：数据库进程在容器内启动，日志显示 `database system is ready to accept connections`。

## 第三部分：验证方法

部署完成后，需要通过以下步骤验证集群是否正常工作。

1.  **检查 Pod 状态**
    ```bash
    kubectl get pods -n kingbase-es-rac
    ```
    确保所有 Pod 状态为 `Running` 且 `READY` 为 `1/1`。

2.  **检查集群服务连通性**
    创建临时客户端容器进行测试：
    ```bash
    kubectl run -it --rm --restart=Never test-client --image=busybox -- sh
    # 在临时容器内，如果安装了金仓客户端，使用 ksql 连接
    # 若无客户端，可使用 telnet 测试端口
    telnet kingbase-rac-headless.kingbase-es-rac.svc.cluster.local 54321
    ```
    如果连接成功，说明网络和服务暴露正常。

3.  **验证数据库功能**
    使用金仓客户端工具（如 KES Studio 或命令行 `ksql`）连接 Service 地址：
    ```bash
    ksql -h kingbase-rac-headless.kingbase-es-rac.svc.cluster.local -p 54321 -U system -w password
    ```
    执行 `SELECT version();`，若能返回 KingbaseES V9 的版本信息，则部署成功。

4.  **验证共享存储**
    在主备节点中分别查看数据目录，确认文件一致性。在金仓 RAC 架构下，数据存储在共享存储卷上，主备节点通过特定机制同步数据。

## 第四部分：注意事项

1.  **共享存储的性能瓶颈**
    金仓共享存储集群的性能高度依赖底层存储的性能。在 K8s 环境中，确保 CSI 驱动高效，避免存储 IOPS 成为集群瓶颈。建议使用高性能的分布式存储或 NVMe SSD 类型的云盘。

2.  **网络延迟敏感性**
    共享存储集群对节点间的网络延迟非常敏感。确保 K8s 节点位于同一可用区（Availability Zone）内，且网络带宽充足，以避免脑裂或同步延迟导致的故障切换失败。

3.  **资源限制与 QoS**
    在 StatefulSet 中明确设置 `resources.requests` 和 `resources.limits`。金仓数据库是内存密集型应用，建议根据实际负载合理分配内存，避免 OOM（内存溢出）被 K8s 杀死。

4.  **备份与恢复**
    共享存储架构下，数据集中存放。务必配置底层存储的快照功能或金仓自带的备份策略（如使用 KFS 进行数据同步和备份），以防存储层故障导致数据丢失。

5.  **License 管理**
    确保 License 文件的有效期和授权节点数符合集群规模。在 K8s 中，建议将 License 存入 Secret 并通过环境变量或卷挂载方式安全传递，避免硬编码在镜像中。

## 结语

通过上述步骤，你已成功在金仓共享存储集群的 K8s 部署上迈出了第一步。这种部署方式不仅提升了数据库的可用性和弹性，还简化了运维复杂度。

**下一步建议**：
*   **引入 Operator**：对于生产环境，建议评估并部署金仓提供的 Kubernetes Operator 或 KES OPS 平台，以实现更自动化的故障转移、备份和扩缩容管理。
*   **监控集成**：集成 Prometheus 和 Grafana，监控金仓数据库的关键指标（如连接数、事务吞吐量、锁等待时间等），实现可观测性。
*   **压力测试**：在业务切换前，务必在 K8s 环境中进行充分的压测，验证共享存储在真实负载下的表现。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准
