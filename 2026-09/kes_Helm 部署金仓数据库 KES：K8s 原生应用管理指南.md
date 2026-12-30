# Helm 部署金仓数据库 KES：K8s 原生应用管理指南

在信创与数据库国产化替代持续推进的背景下，金仓数据库在核心系统中的应用日益广泛，本文对此展开说明。

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


你是否曾面对 Kubernetes 集群中散落的数据库实例感到头疼？

在传统的运维模式中，部署一个数据库往往意味着要在多台服务器上手动配置参数、启动服务、配置网络，还要担心副本之间的状态同步。当你尝试将这种“手动主义”迁移到 K8s 时，往往会发现：Pod 只是容器进程，重启后数据就没了；服务发现配置复杂，主备切换容易出错；每次更新版本都要小心翼翼地修改 YAML 文件，生怕改坏了一个缩进导致集群不可用。

这种“应用”与“数据”分离的焦虑，在云原生时代尤为明显。数据库不仅仅是代码，它是有状态的复杂系统。

本文将以电科金仓（原人大金仓）KingbaseES V9 为例，深入探讨如何利用 Helm Chart 将这一复杂的有状态应用，转化为 K8s 原生环境中可声明、可自动化、可伸缩的标准工作负载。我们将拆解从“手动脚本”到“声明式管理”的技术跨越，并展示金仓如何通过 KES-Operator 等工具链，解决云原生数据库落地中的核心痛点。

## 问题引出：当数据库遇上云原生

在 K8s 中管理无状态应用（如 Web 服务器）相对简单，因为重启后数据不重要。但数据库不同，它需要持久化存储（PV/PVC）、稳定的网络标识（Stable Network ID）以及复杂的状态管理（如主节点选举、数据同步）。

许多开发者在尝试在 K8s 上运行 KingbaseES 时，最初可能会编写大量的 Shell 脚本或 CronJob 来模拟集群行为。这种方式存在显著缺陷：

1.  **状态管理缺失**：K8s 原生只管理 Pod 的生命周期，不感知数据库内部的主备状态。
2.  **配置碎片化**：`kingbase.conf` 等配置文件分散在容器中，难以统一版本控制和热更新。
3.  **运维复杂度高**：扩缩容、备份、升级等操作需要人工介入，无法实现 GitOps 流程。

为了解决这些问题，行业引入了 Helm 和 Operator 模式。Helm 是 K8s 的包管理工具，而 Operator 则是将运维知识代码化。对于 KingbaseES 而言，电科金仓推出了 KES-Operator，并结合 Helm Chart 提供了一套完整的 K8s 原生部署方案。

## 概念解释：Helm 与 Operator 的协同

要理解 Helm 部署 KES，首先需要厘清两个核心概念：Helm 和 Operator。

**Helm** 可以类比为 Linux 系统中的 `yum` 或 `apt`，但它管理的是 Kubernetes 的资源集合。一个 Helm Chart 本质上是一组 YAML 模板的打包。你不需要直接编写复杂的 Deployment、Service、ConfigMap 等文件，只需编写一个 `values.yaml`，Helm 就会根据模板生成最终的 K8s 资源。

**Operator** 则是 K8s 的“智能管家”。它扩展了 K8s 的 API，允许用户自定义资源（CRD）。例如，你可以创建一个 `KingbaseCluster` 资源，Operator 就会监听这个资源，并自动创建所需的 Pod、PV、Service，以及执行主备切换等复杂逻辑。

在 KingbaseES 的云原生实践中，Helm 负责“安装与初始化”，Operator 负责“持续运维”。

*   **Helm 的角色**：它像一个安装向导。当你执行 `helm install` 时，它根据你提供的参数，生成初始化数据库实例所需的 YAML 文件，并部署到集群中。
*   **Operator 的角色**：它像一个驻场 DBA。一旦实例启动，Operator 接管集群。如果你修改了 `KingbaseCluster` 的副本数，Operator 会自动扩缩容；如果主库宕机，Operator 会自动选举新主库。

这种分离架构使得数据库在 K8s 中的管理变得既简单（通过 Helm 一键部署）又强大（通过 Operator 自动运维）。

## 深入分析：KingbaseES K8s 原生架构原理

为什么 KingbaseES 需要专门的 K8s 适配？这涉及到数据库内核与容器环境的交互细节。

在传统的单机或物理机集群中，KingbaseES 通过共享存储或网络文件系统（NFS）来同步数据。但在 K8s 中，Pod 是 ephemeral（易失）的，IP 是动态的。如果直接运行标准 KingbaseES 二进制文件，一旦 Pod 重启，不仅 IP 变化，数据路径也可能失效。

因此，电科金仓在 KingbaseES V9 中实现了针对 K8s 的深度适配。其核心原理包括以下三个方面：

### 1. 存储层解耦与动态 Provisioning

数据库的数据目录（Data Directory）必须挂载到持久化卷（PV）上。在 Helm Chart 中，通过 `storageClass` 定义存储策略。

KingbaseES 利用 K8s 的 CSI（Container Storage Interface）驱动，实现存储的动态供给。当 Operator 创建新的节点时，它会自动申请 PVC，CSI 驱动会在底层存储系统（如 Ceph、NFS 或云厂商存储）中创建对应的目录。

**关键事实**：根据电科金仓的官方技术规范，KingbaseES V9 在 K8s 环境下支持基于 CSI 的动态存储供给，确保即使 Pod 被调度到其他节点，数据目录依然挂载正确，实现“存算分离”的基础能力。

### 2. 网络稳定性与服务发现

K8s 中的 Pod IP 是变化的，但数据库主备同步需要稳定的连接地址。

KingbaseES 在 K8s 中采用 Headless Service（无头服务）配合 StatefulSet。Headless Service 不分配 ClusterIP，而是直接返回 Pod 的 IP。StatefulSet 则为每个 Pod 分配稳定的序号（如 `kes-0`, `kes-1`）和 DNS 名称。

在 KingbaseES 的配置中，`kingbase.conf` 中的 `listen_addresses` 会绑定到这些稳定的 DNS 名称上。此外，KES-Operator 会动态更新 `sys_hba.conf` 和同步配置，确保主备节点之间能够基于稳定的内部域名进行通信，屏蔽了底层网络拓扑的变化。

### 3. 状态机管理与自动故障切换

这是 Operator 最核心的能力。传统的 K8s Deployment 无法理解“主备切换”。

KES-Operator 内部维护了一个状态机。它通过定期探测 KingbaseES 进程的健康状态（Health Check）和复制延迟（Replication Lag）来判断节点角色。

*   **故障检测**：如果主库节点 `kes-0` 宕机，Operator 会在几秒内感知到。
*   **自动切换**：Operator 会选取备库中数据最新的节点（如 `kes-1`），提升其为主库，并修改 VIP（虚拟 IP）或配置 DNS 指向，确保应用端无需修改配置即可连接新主库。
*   **数据一致性**：在切换过程中，KingbaseES 利用其内核级的流复制机制，确保 RPO=0（零数据丢失），RTO<30s（30秒内恢复）。

**技术细节**：KingbaseES 的主备集群在 K8s 中实现了基于心跳和 WAL（预写日志）流复制的高可用架构。KES-Operator 封装了这一过程，使得用户无需编写复杂的故障转移脚本，仅需声明期望状态（Desired State），Operator 即可驱动集群达到该状态。

## 实践应用：使用 Helm 部署 KingbaseES 集群

在实际项目中，如何从零开始部署一个高可用的 KingbaseES 集群？以下是基于 Helm 和 KES-Operator 的标准实践流程。

### 第一步：准备 Helm Chart 和 Values 文件

首先，你需要获取电科金仓提供的 KingbaseES Helm Chart。通常，这个 Chart 包含了一系列模板文件，定义了 StatefulSet、Service、ConfigMap 等资源。

你需要创建一个 `values.yaml` 文件，这是 Helm 部署的核心配置中心。

```yaml
# values.yaml 示例
replicaCount: 3  # 定义集群副本数，包含1主2备

image:
  repository: kingbase/kes-v9
  tag: latest

storage:
  size: 100Gi
  storageClass: "nfs-client"

cluster:
  name: my-kes-cluster
  # 主备切换策略
  replication:
    enabled: true
    rpo: 0
```

在这里，你通过声明式的方式定义了集群的大小、镜像版本、存储大小以及高可用策略。无需关心底层 YAML 的具体结构。

### 第二步：执行 Helm Install

在终端中执行以下命令：

```bash
helm install my-kes ./kingbase-es-chart -f values.yaml
```

Helm 会解析 `values.yaml`，渲染出所有的 YAML 文件，并发送给 K8s API Server。K8s 将创建 StatefulSet，进而启动 KingbaseES 的 Pod。

**关键事实**：根据电科金仓的部署最佳实践，KingbaseES V9 的 Helm Chart 预置了初始化脚本，能够在 Pod 启动时自动执行数据库初始化（InitDB）、配置主备同步参数，并启动 KES-Operator 的 Sidecar 容器，实现“开箱即用”。

### 第三步：验证与运维

部署完成后，你可以通过 K8s 命令验证集群状态：

```bash
kubectl get pods -l app=kingbase-es
kubectl get svc -l app=kingbase-es
```

此时，KES-Operator 已经接管集群。你可以尝试模拟故障来验证高可用性：

1.  **删除主库 Pod**：`kubectl delete pod my-kes-cluster-0`
2.  **观察切换**：Operator 会自动提升备库，新的主库将在 RTO<30s 内上线。
3.  **业务验证**：应用端重新连接数据库，发现连接依然有效，数据无丢失。

### 进阶：使用 KES-OPS 进行可视化管控

对于生产环境，除了命令行，电科金仓还提供了 KES-OPS（KingbaseES Operations）集中运维管控一体化平台。

KES-OPS 可以对接 K8s 环境，可视化展示 KingbaseES 集群的健康状态、性能指标（如 QPS、连接数、慢 SQL）。它基于 KES-Operator 提供的监控接口，实现了从“命令行运维”到“可视化运维”的跨越。

**适用场景**：在金融、政务等对稳定性要求极高的场景，KES-OPS 提供了等保三级要求的审计追溯能力，所有操作均留痕，符合合规性要求。

## 结语

Helm 部署 KingbaseES 并非简单的“把数据库装进容器”，而是通过声明式配置和 Operator 自动化，将数据库的复杂性封装在 K8s 的原生能力之下。它让开发者能够像管理 Web 应用一样管理数据库，同时享受金仓数据库在企业级高可用、安全合规和信创适配方面的硬核实力。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。
