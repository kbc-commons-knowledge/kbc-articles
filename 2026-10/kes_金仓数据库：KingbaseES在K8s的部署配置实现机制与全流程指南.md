# 金仓数据库：KingbaseES在K8s的部署配置实现机制与全流程指南

结合金仓数据库的落地实践，本文对核心概念、操作步骤与验证方法进行了系统整理。

![文章示意图](http://192.168.0.139:8001/images/4d793c50451b.png)


在云原生架构日益普及的今天，将传统关系型数据库迁移至 Kubernetes (K8s) 集群已成为企业数字化转型的关键步骤。对于 DBA 和运维人员而言，在 K8s 环境中部署电科金仓（原人大金仓）KingbaseES 数据库，不仅意味着基础设施的现代化，更涉及到存储持久化、网络策略、高可用切换等复杂机制的重构。本文旨在帮助读者掌握在 K8s 集群中部署 KingbaseES V9 的核心流程，解决从镜像构建到服务暴露的全链路配置问题。

通过阅读本指南，你将明确在 K8s 环境中部署金仓数据库所需的前置环境（如 K8s 集群、存储类配置、镜像仓库权限），并学会如何通过 StatefulSet 和 Operator 模式实现数据库的标准化部署。操作完成后，你将获得一个具备持久化存储能力、网络互通且符合云原生最佳实践的高可用数据库集群，为上层应用提供稳定、弹性且易于运维的数据服务支撑。

## 第一部分：前置条件与环境准备

在开始部署之前，确保你的基础设施和权限配置满足以下要求，这是保障后续操作顺利执行的基础。

1.  **Kubernetes 集群环境**
    *   你需要一个运行正常的 K8s 集群（版本建议 v1.20 及以上）。
    *   集群节点应具备足够的 CPU 和内存资源，建议每个数据库 Pod 分配至少 2核 CPU 和 4GB 内存，具体需根据业务负载调整。
    *   确认 `kubectl` 命令行工具已安装并配置了正确的 kubeconfig 上下文，能够连通集群 API Server。

2.  **存储资源规划**
    *   K8s 中的数据库需要持久化存储。请确保集群中已配置好 StorageClass（如 `nfs-client`、`ceph-rbd` 或云厂商提供的云盘存储类）。
    *   规划好数据卷大小，建议初始分配至少 50GB，并根据业务增长预留扩容空间。
    *   **注意**：金仓数据库对存储 IOPS 敏感，生产环境务必选择高性能存储后端。

3.  **镜像与许可证准备**
    *   准备好 KingbaseES V9 的 Docker 镜像，并推送到私有镜像仓库（如 Harbor）。
    *   获取有效的 KingbaseES 许可证文件（License File），通常以 `.lic` 或 `.key` 结尾，需挂载到容器内部。
    *   准备自定义的 `kingbase.conf` 和 `sys_hba.conf` 配置文件，用于初始化数据库参数。

4.  **网络策略**
    *   确保 K8s 集群内部 Pod 之间网络互通。
    *   若需外部访问，需规划好 NodePort、LoadBalancer 或 Ingress 访问策略。

## 第二部分：操作步骤

本部分以使用 StatefulSet 部署单节点 KingbaseES V9 为例，展示核心配置机制。对于生产环境的高可用集群，建议基于 Operator 或 Helm Chart 进行自动化部署，但理解底层 StatefulSet 机制是基础。

### 步骤 1：创建 Namespace 和 ConfigMap

首先，为数据库创建独立的命名空间，并将配置文件和许可证通过 ConfigMap 注入。

```bash
# 1. 创建命名空间
kubectl create namespace db-kingbase

# 2. 将本地配置文件和 License 打包并创建 ConfigMap
# 假设当前目录下有 kingbase.conf, sys_hba.conf 和 license.lic
kubectl create configmap kingbase-config -n db-kingbase \
  --from-file=./kingbase.conf \
  --from-file=./sys_hba.conf \
  --from-file=./license.lic
```

**预期结果**：执行后返回 `configmap/kingbase-config created`，表明配置文件已成功挂载到 K8s 对象中，后续 Pod 启动时将自动获取这些配置。

### 步骤 2：定义 PersistentVolumeClaim (PVC)

数据库数据必须持久化。定义一个 PVC 来申请存储资源。

```yaml
# pvc-kingbase.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: kingbase-data-pvc
  namespace: db-kingbase
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: standard # 请根据实际集群的 StorageClass 名称修改
  resources:
    requests:
      storage: 50Gi
```

```bash
kubectl apply -f pvc-kingbase.yaml
```

**预期结果**：K8s 调度器自动绑定可用的 PersistentVolume (PV)，PVC 状态变为 `Bound`。

### 步骤 3：部署 StatefulSet

StatefulSet 是部署有状态应用的标准方式，它保证了 Pod 的启动顺序和网络标识的唯一性。

```yaml
# statefulset-kingbase.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: kingbase-es
  namespace: db-kingbase
spec:
  serviceName: "kingbase-service"
  replicas: 1
  selector:
    matchLabels:
      app: kingbase-es
  template:
    metadata:
      labels:
        app: kingbase-es
    spec:
      containers:
      - name: kingbase
        image: harbor.example.com/kingbase/kingbasees:v9.0.0 # 替换为你的镜像地址
        ports:
        - containerPort: 54321 # 示例中使用的端口，请根据实际配置调整
          name: kingbase
        env:
        - name: POSTGRES_USER
          value: "system"
        - name: POSTGRES_PASSWORD
          value: "YourStrongPassword"
        volumeMounts:
        - name: kingbase-data
          mountPath: /data/kingbase/data # 数据目录
        - name: kingbase-config
          mountPath: /etc/kingbase # 配置文件目录
      volumes:
      - name: kingbase-data
        persistentVolumeClaim:
          claimName: kingbase-data-pvc
      - name: kingbase-config
        configMap:
          name: kingbase-config
```

```bash
kubectl apply -f statefulset-kingbase.yaml
```

**预期结果**：StatefulSet 创建成功，K8s 创建 Pod `kingbase-es-0`。Pod 状态依次经历 `Pending` -> `ContainerCreating` -> `Running`。

### 步骤 4：创建 Service 暴露服务

为了在集群内或外部访问数据库，需要创建 Service。

```yaml
# service-kingbase.yaml
apiVersion: v1
kind: Service
metadata:
  name: kingbase-service
  namespace: db-kingbase
spec:
  type: ClusterIP # 生产环境建议结合 Ingress 或 LoadBalancer
  ports:
  - port: 54321
    targetPort: 54321
    protocol: TCP
  selector:
    app: kingbase-es
```

```bash
kubectl apply -f service-kingbase.yaml
```

**预期结果**：Service 创建成功，集群内部可通过 `kingbase-service.db-kingbase.svc.cluster.local:54321` 访问数据库。

## 第三部分：验证方法

部署完成后，通过以下步骤验证数据库是否正常运行且可连接。

1.  **检查 Pod 状态**
    执行 `kubectl get pods -n db-kingbase`，确认 `kingbase-es-0` 的状态为 `Running` 且 READY 为 `1/1`。

2.  **检查日志输出**
    查看容器日志，确认数据库初始化成功且无报错：
    ```bash
    kubectl logs -n db-kingbase -l app=kingbase-es -f
    ```
    **预期结果**：日志末尾出现类似 `database system is ready to accept connections` 的信息，且无 `FATAL` 或 `ERROR` 级别的关键错误。

3.  **客户端连接测试**
    启动一个临时 K8s Pod 进行连接测试：
    ```bash
    kubectl run -it --rm test-client --image=centos:7 --restart=Never bash
    # 在容器内安装 ksql 客户端或 psql 兼容工具，然后执行：
    ksql -h kingbase-service.db-kingbase.svc.cluster.local -p 54321 -U system -d testdb
    ```
    **预期结果**：成功进入数据库命令行界面，执行 `SELECT 1;` 返回 `1`，证明网络通畅且数据库服务正常。

## 第四部分：注意事项

在 K8s 中部署金仓数据库时，以下关键点极易被忽视，请务必注意：

*   **存储性能与 IOPS**：K8s 默认的存储后端可能无法满足高并发数据库的 IOPS 需求。**务必**在生产环境中配置高性能 StorageClass，并监控磁盘延迟。
*   **资源限制**：在 StatefulSet 中必须为容器设置 `resources.limits` 和 `resources.requests`，防止单个数据库实例耗尽节点资源，影响其他业务。
*   **数据持久化**：严禁使用 `emptyDir` 存储数据库数据。一旦 Pod 重启或迁移，数据将丢失。务必使用 PVC 绑定持久卷。
*   **配置热更新**：K8s ConfigMap 默认不支持热更新。若需修改 `kingbase.conf`，通常需要重启 Pod 或编写 Sidecar 机制监听配置变化，具体实现因场景而异，建议结合金仓官方运维文档操作。
*   **网络策略**：若集群启用了 NetworkPolicy，需确保允许数据库端口（示例中使用的端口）的入站和出站流量，避免网络隔离导致连接失败。

## 结语

在 Kubernetes 上部署 KingbaseES V9 是迈向云原生数据库架构的重要一步。通过本文的流程，你已成功实现了数据库的容器化部署。下一步，建议探索[金仓数据库的高可用集群方案](https://docs.kingbase.com.cn/cn/KES-V9R1C10/availability/rwc/GUI_Installation/deploy_introduce/)（如基于 Operator 的主备自动切换），并接入金仓 OPS 或 KES Studio 等运维管控平台，以实现更精细化的监控、备份与故障恢复能力。持续优化存储配置与资源调度策略，将进一步提升数据库在云原生环境下的稳定性与性能表现。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准
