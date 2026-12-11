# ARM64 裸金属业务集群升级：ACP 4.5.0 → 4.5.1

把 `install/` 建好的业务集群 `arm-workloadcluster` 从 4.5.0 升到 4.5.1。**前提：global 已经升到 4.5.1**，业务集群只能升到 global 当前的版本。global 是非 Alauda OS（`setup.sh` 装的）时，按 acp-install 仓库的 `4.5.1/upgrade/README.md` 第 1–13 步升级 global；那篇的第 14–17 步（业务集群）对本集群不用做，改按本文做。

只有 3 个 Master（场景 B）和 Master + Worker（场景 A）都按本文升级，区别只在第 5 步。控制平面要 ≥ 3 台，只有 1 个 Master 的集群不能升级。升级后再加 Worker，按 `../workers/README.md` 做，K8s 版本从控制平面读出来就是 4.5.1 的版本。

升级过程中，主机会被**逐台重装**成 4.5.1 的系统；`/var/cpaas` 和其他数据盘保留，系统盘上其他位置的数据不保证保留。升级不能回滚。

官方文档：https://docs.alauda.io/container_platform/4.5/upgrade/workload/upgrade_workload_cluster.html

## 文件

```text
upgrade/
├── README.md                 # 本文件
├── 03-image-catalog.yaml     # 第 3 步：加入 4.5.1 的 image catalog key
└── 05-worker-rollout.yaml    # 第 5 步：Worker 滚动策略补丁（检查不通过时才用）
```

文件名前面的数字就是下面的步骤号。

## 要改的文件和参数

| 文件 | 参数 | 改成 | 去哪查 |
|---|---|---|---|
| `03-image-catalog.yaml` | Kubernetes 版本（2 处）、etcd tag | 已填 `v1.36.4-acp.4`、`v3.6.13-acp.6`，不用改 | — |
| | `<TARGET_OS_IMAGE_TAG>` | 4.5.1 KU arm64 OS 归档的文件名去掉 `.tar` | 从 Customer Portal 下载的 OS 归档 |
| `05-worker-rollout.yaml` | 不用改 | — | 只有 Worker 组检查不通过时才用 |
| 本文第 2 步命令 | `<os-archive>`、`<TARGET_OS_IMAGE_TAG>`、`<registry-username>` | 4.5.1 OS 归档路径、tag、仓库账号 | 从 Customer Portal 下载的 OS 归档 |

4.5.0 → 4.5.1 对照：Kubernetes `v1.36.4-acp.3` → `v1.36.4-acp.4`；etcd `v3.6.13-acp.5` → `v3.6.13-acp.6`；OS tag `alaudaos-45.ku.202611121351-0.aarch64` → 待填。两个版本的 K8s 不同，4.5.1 的 catalog key 不会和 4.5.0 的撞上。

改完检查没有漏填的占位符（在 `upgrade/` 下执行，应无输出）：

```bash
grep -nE '^[^#]*<[A-Z0-9_]+>' 03-image-catalog.yaml
```

## 步骤

所有命令都在**执行机**上执行：一台不属于任何集群、能访问平台和仓库的 Linux 机器。

### 1. 准备执行机

```bash
mkdir -p /root/cpaas-upgrade
tar -xvf <path-to-core-package>/<core-package-4.5.1-file> -C /root/cpaas-upgrade
cd /root/cpaas-upgrade/installer || exit 1
sudo cp res/<host-arch>/ac /usr/local/bin/ac     # <host-arch>：执行机架构 amd64 或 arm64

unset KUBECONFIG
ac login https://<platform-address> --name <session-name>
ac config use-cluster global
```

### 2. 推送 4.5.1 的 OS 镜像

在 `/root/cpaas-upgrade/installer/` 下执行，`/var/tmp` 剩余空间要大于归档大小：

```bash
read -rsp 'Registry password: ' REGISTRY_PASSWORD; echo
for repo in kubeos-rootfs kubeos-iso; do
  res/<host-arch>/packtool image push <os-archive> \
    "10.243.166.153/tkestack/${repo}:<TARGET_OS_IMAGE_TAG>" \
    --ref "${repo}:<TARGET_OS_IMAGE_TAG>" \
    -u "<registry-username>" -p "${REGISTRY_PASSWORD}"
  curl -sSk -u "<registry-username>:${REGISTRY_PASSWORD}" \
    "https://10.243.166.153/v2/tkestack/${repo}/tags/list"; echo
done
unset REGISTRY_PASSWORD
```

### 3. 加入 4.5.1 的 image catalog key

按上面的参数表改好 `03-image-catalog.yaml`，在本仓库 `upgrade/` 目录下执行：

```bash
ac config use-cluster global
ac -n cpaas-system patch configmap elemental-image-catalog --type merge --patch-file 03-image-catalog.yaml
ac -n cpaas-system get configmap elemental-image-catalog -o yaml
```

输出里 4.5.0 和 4.5.1 的 key 都在。

### 4. 检查 etcd 备份

最近一条记录要是 `Success`：

```bash
ac config use-cluster arm-workloadcluster
ac get etcdbackupconfiguration etcd-backup-default \
  -o jsonpath='{range .status.records[*]}{.backupTimestamp}{"\t"}{.result}{"\n"}{end}'
ac config use-cluster global
```

### 5. 检查控制平面数量和 Worker 滚动策略

```bash
ac config use-cluster global
KCP=$(ac -n cpaas-system get clusters.cluster.x-k8s.io arm-workloadcluster -o jsonpath='{.spec.controlPlaneRef.name}')
ac -n cpaas-system get kubeadmcontrolplane "${KCP}" -o jsonpath='replicas={.spec.replicas}{"\n"}'
ac -n cpaas-system get machinedeployment -l cluster.x-k8s.io/cluster-name=arm-workloadcluster \
  -o custom-columns='NAME:.metadata.name,UNAVAILABLE:.spec.strategy.rollingUpdate.maxUnavailable'
```

`replicas` 要 ≥ 3。

只装了 Master 的集群（`install/08-cluster-masters-only`，还没加 Worker）第二条命令没有输出，跳过下面的补丁。

有 Worker 组时，每个组的 `UNAVAILABLE` 都要是 `1`；不是 `1` 时，在本仓库 `upgrade/` 目录下打补丁（`<md-name>` 换成那个组的名字）：

```bash
ac -n cpaas-system patch machinedeployment <md-name> --type merge --patch-file 05-worker-rollout.yaml
```

### 6. 检查主机 /persist 空间和时间同步

在每台节点上执行，`/persist` 可用空间要大于 22 GiB：

```bash
ssh boot@<node-ip> df -h /persist
```

所有节点和 global 都要跟 NTP `10.243.132.38` 同步，检查和手动配置按 `../install/README.md` 第 10 步的「时间同步」。节点时间不一致可能让 token、证书校验失败（`Unauthorized`），升级中带 Helm 任务的模块（如 `acp-business`）会因此卡住。没有同步的节点手动配好、`hwclock` 写进硬件时钟后再继续。

### 7. 预检

在 `/root/cpaas-upgrade/installer/` 下执行：

```bash
ac config use-cluster global
bash upgrade.sh --preflight --cluster=arm-workloadcluster     # Summary 为 Passed 或 PassedWithWarnings
```

`InfraClusterVersionPreflight` 有告警或失败时，看具体是哪一项：

```bash
ac -n cpaas-system get infraclusterversionpreflight -l upgrade.alauda.io/cluster=arm-workloadcluster
ac -n cpaas-system get infraclusterversionpreflight <preflight-name> \
  -o jsonpath='{range .status.checks[*]}{.name}{"\t"}{.severity}{"\t"}{.state}{"\t"}{.reason}{"\t"}{.message}{"\n"}{end}'
```

### 8. 发起升级

```bash
ac config use-cluster global
ac adm upgrade --cluster=arm-workloadcluster
ac adm upgrade --cluster=arm-workloadcluster --to=4.5.1
```

### 9. 查看进度

反复执行，直到 `Current` 是 `4.5.1`、`Ready` 为 `True`，并且 `infraclusterversion` 的 `CURRENT` 等于 `DESIRED`、`PHASE` 为 `Succeeded`：

```bash
ac adm upgrade status --cluster=arm-workloadcluster
ac -n cpaas-system get infraclusterversion arm-workloadcluster
```

升级期间不要改集群的 `KubeadmControlPlane`、`MachineDeployment`，也不要改 image catalog。停在 `ImageCatalogMiss` 时，补上第 3 步的 key 会自动继续，不要删 Machine。

### 10. 验证

```bash
ac config use-cluster global
ac adm upgrade status --cluster=arm-workloadcluster
ac get moduleinfo -l cpaas.io/cluster-name=arm-workloadcluster \
  -o custom-columns='MODULE:.metadata.labels.cpaas\.io/module-name,CURRENT:.status.version,TARGET:.spec.version,PHASE:.status.phase'
ac -n cpaas-system get baremetalcluster arm-workloadcluster \
  -o jsonpath='{range .status.conditions[?(@.type=="CoreAddonsHandedOff")]}{.status}{"\t"}{.reason}{"\n"}{end}'
ac -n cpaas-system get infraclusterversion arm-workloadcluster
ac -n cpaas-system get baremetalmachines.infrastructure.cluster.x-k8s.io -l cluster.x-k8s.io/cluster-name=arm-workloadcluster \
  -o custom-columns='NAME:.metadata.name,PHASE:.status.phase,INVENTORY:.status.machineInventoryRef.name,PLAN_SECRET:.status.planSecretRef.name'

ac config use-cluster arm-workloadcluster
ac version
ac get nodes -L kubernetes.io/arch
for h in <node-ip-1> <node-ip-2> <node-ip-3>; do ssh boot@$h "chronyc tracking | grep 'Reference ID'"; done
ac get pods --all-namespaces \
  | awk '{if ($4 != "Running" && $4 != "Completed")print}' \
  | awk -F'[/ ]+' '{if ($3 != $4)print}'
ac config use-cluster global
```

模块都是 `Running` 且 `CURRENT` 等于 `TARGET`；`CoreAddonsHandedOff` 为 `True`；`BaremetalMachine` 都是 `Running`；节点都是 `Ready`；每台的 `Reference ID` 都是 `10.243.132.38`（不是的话主机重装后丢了 NTP 配置，按第 6 步再配）；最后一条命令只输出表头。

### 11. 升级 Agnostic 扩展

升级请求不包含 Agnostic 扩展（如 Alauda AI、Alauda DevOps），集群上装了的话按各自的升级文档单独升级。
