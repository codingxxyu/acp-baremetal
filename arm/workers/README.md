# ARM64 裸金属业务集群：加 Worker、扩缩容（ACP 4.5）

集群 `arm-workloadcluster` 建好以后的节点操作。集群建好后**不要**改 `install-config.yaml` 再 `create`，节点变化都按本文改集群对象。

官方文档：https://docs.alauda.io/container_platform/4.5/configure/workers/alauda_os/bare-metal.html

## 先选场景

| 场景 | 什么情况 | 做哪几步 |
|---|---|---|
| **C. 加第一个 Worker 组** | 集群按 `install/08-cluster-masters-only` 装的，只有 Master | 第 1、2、3、4 步 |
| **D. 再加一个 Worker 组** | 已经有 Worker 组，要加一组不同的主机（如不同型号） | 第 1、2、3、4 步，组名换掉（见参数表） |
| **E. 扩容已有 Worker 组** | 已有 Worker 组，加几台 | 第 1、5 步 |
| **F. 缩容 Worker 组** | 减几台 | 第 6 步 |

判断有没有 Worker 组（没有输出就是没有，走场景 C）：

```bash
ac config use-cluster global
ac -n cpaas-system get machinedeployment -l cluster.x-k8s.io/cluster-name=arm-workloadcluster
```

## 文件

```text
workers/
├── README.md               # 本文件
├── 03-worker-pool.yaml     # 第 3 步（场景 C/D）：新 Worker 组的主机池
└── 04-worker-group.yaml    # 第 4 步（场景 C/D）：BaremetalMachineTemplate + KubeadmConfigTemplate + MachineDeployment
```

文件名前面的数字就是下面的步骤号。

## 要改的文件和参数

| 文件 | 参数 | 改成 | 去哪查 |
|---|---|---|---|
| `03-worker-pool.yaml` | `machineInventories[].name` | `<WORKER_INVENTORY_n>` 换成主机的 Inventory 名，几台写几项 | 第 1 步 |
| | `machineInventories[].hostname` | 节点名，可改 | — |
| `04-worker-group.yaml` | `<KUBERNETES_VERSION>` | 控制平面当前的 K8s 版本 | 第 2 步 |
| | `<SSH_AUTHORIZED_KEY>` | 节点 SSH 公钥 | 第 2 步 |
| | `<NTP_SERVERS_CONF>` | NTP 配置文件内容 | 第 2 步；KCP 里没有这个文件就填 `server 10.243.132.38 iburst` |
| | `<REPLICAS>` | Worker 数，不超过池里主机数 | — |
| 两个文件（只有场景 D） | 组名 `worker` | 新组名，如 `worker-gpu`：所有 `arm-workloadcluster-worker` 换成 `arm-workloadcluster-worker-gpu`（池名、三个对象名、`pool.name` 标签） | — |

改完检查没有漏填（在 `workers/` 下执行，应无输出）：

```bash
grep -nE '^[^#]*<[A-Z0-9_]+>' 03-worker-pool.yaml 04-worker-group.yaml
```

## 步骤

所有 `ac` 命令都在 global 上执行。

### 1. 准备主机

新主机用安装时的同一个 ISO 启动、选系统盘，做法同 `install/README.md` 第 5 步。然后列出可用主机：

```bash
ac config use-cluster global
ac -n cpaas-system get machineinventories.elemental.cattle.io \
  -o custom-columns='NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,PHASE:.status.install.phase,ARCH:.metadata.labels.os\.baremetal\.alauda\.io/arch,OS:.metadata.labels.os\.baremetal\.alauda\.io/id,POOL:.metadata.annotations.baremetal\.alauda\.io/pool'
```

可用主机：`READY=True`、`PHASE=Installed`、`POOL=<none>`、`ARCH=arm64`、`OS=alaudaos.k.25`。场景 C/D 把 `NAME` 填进 `03-worker-pool.yaml`；场景 E 记下来，第 5 步用。

### 2. 从控制平面读取版本、公钥和 NTP 配置

场景 C/D 做：

```bash
ac -n cpaas-system get kubeadmcontrolplane arm-workloadcluster-control-plane \
  -o jsonpath='{.spec.version}{"\n"}'
ac -n cpaas-system get kubeadmcontrolplane arm-workloadcluster-control-plane \
  -o jsonpath='{range .spec.kubeadmConfigSpec.users[*]}{.name}{"\t"}{.sshAuthorizedKeys}{"\n"}{end}'
ac -n cpaas-system get kubeadmcontrolplane arm-workloadcluster-control-plane \
  -o jsonpath='{range .spec.kubeadmConfigSpec.files[*]}{.path}{"\n"}{end}'
ac -n cpaas-system get kubeadmcontrolplane arm-workloadcluster-control-plane -o yaml
```

- 第 1 条：`<KUBERNETES_VERSION>`。
- 第 2 条：`boot` 用户的公钥，填 `<SSH_AUTHORIZED_KEY>`。
- 第 3、4 条：有 `/etc/chrony.d/ntp-servers.conf` 就把它的 `content` 填进 `<NTP_SERVERS_CONF>`；没有（安装时写了 `ntpServers: []`）就填 `server 10.243.132.38 iburst`，让新 Worker 也跟现场 NTP 同步。同时对一下 `kubeletconfiguration0+strategic.json` 的内容，有差别以 KCP 为准。

场景 D 也可以从已有 Worker 组读：

```bash
ac -n cpaas-system get machinedeployment arm-workloadcluster-worker \
  -o jsonpath='{.spec.template.spec.version}{"\n"}{.spec.template.spec.bootstrap.configRef.name}{"\n"}'
ac -n cpaas-system get kubeadmconfigtemplate <上一条输出的第二行> -o yaml
```

### 3. 创建 Worker 池

```bash
ac apply -f 03-worker-pool.yaml
ac -n cpaas-system get machineinventorypools.infrastructure.cluster.x-k8s.io arm-workloadcluster-worker-pool \
  -o custom-columns='NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,TOTAL:.status.total,AVAILABLE:.status.available'
```

`READY=True`，`AVAILABLE` ≥ `<REPLICAS>`。

### 4. 创建 Worker 组

```bash
ac apply -f 04-worker-group.yaml
ac -n cpaas-system get machines.cluster.x-k8s.io -l cluster.x-k8s.io/deployment-name=arm-workloadcluster-worker
ac -n cpaas-system get baremetalmachines.infrastructure.cluster.x-k8s.io -w
```

`BaremetalMachine` 依次经过 `Pending → Allocated → Reprovisioning → Running`。然后在业务集群上看节点：

```bash
ac config sync
ac config use-cluster arm-workloadcluster
ac get nodes -L kubernetes.io/arch
ac config use-cluster global
```

### 5. 扩容已有 Worker 组

场景 E。先把第 1 步的新主机加进池（在 `machineInventories` 末尾追加），再改副本数：

```bash
ac -n cpaas-system edit machineinventorypool arm-workloadcluster-worker-pool
ac -n cpaas-system get machineinventorypools.infrastructure.cluster.x-k8s.io arm-workloadcluster-worker-pool

ac -n cpaas-system patch machinedeployment arm-workloadcluster-worker \
  --type='json' -p='[{"op":"replace","path":"/spec/replicas","value":<新副本数>}]'
ac -n cpaas-system get baremetalmachines.infrastructure.cluster.x-k8s.io -w
```

如果 `03-worker-pool.yaml` 是你维护的池文件，也可以把新主机加进文件后重新 `ac apply`。

### 6. 缩容 Worker 组

随机减几台：

```bash
ac -n cpaas-system patch machinedeployment arm-workloadcluster-worker \
  --type='json' -p='[{"op":"replace","path":"/spec/replicas","value":<新副本数>}]'
```

指定减哪几台：先给要删的 Machine 打标记，再把副本数减去**同样的数量**：

```bash
ac -n cpaas-system get machines.cluster.x-k8s.io -l cluster.x-k8s.io/deployment-name=arm-workloadcluster-worker
ac -n cpaas-system patch machine <machine-name> \
  --type='merge' -p='{"metadata":{"annotations":{"cluster.x-k8s.io/delete-machine":"true"}}}'
ac -n cpaas-system patch machinedeployment arm-workloadcluster-worker \
  --type='json' -p='[{"op":"replace","path":"/spec/replicas","value":<新副本数>}]'
```

释放出来的主机留在池里，变回可用；不会被删除，也不会重装，下次被选中时才重装。
