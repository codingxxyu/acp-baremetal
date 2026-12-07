# ARM Bare Metal Workload Cluster（ACP 4.5.0）

本项目用于在 **ACP 4.5.0** 平台上部署一套 **全 ARM64 的 Bare Metal Provider Workload Cluster**。

> 说明：本项目是 `baremetal-workloadcluster-arm`（ACP 4.4.1 版）的 4.5.0 升级版。4.5.0 起，裸金属业务集群的创建方式从「手写 CAPI YAML 逐个 apply」改为「`ac` CLI + `install-config.yaml` 渲染」。4.4.1 版手写的 `cp/`、`worker/` 下 11 个 CAPI YAML，在 4.5.0 中不再逐个手写，改由 `ac adm alpha cluster create` 从一份 `install-config.yaml` 自动渲染生成。

## 0. 与 4.4.1 版的关键差异（先读这段）

| 维度 | 4.4.1（旧项目） | 4.5.0（本项目） |
|---|---|---|
| 创建方式 | 手写 11 个 CAPI YAML 逐个 `kubectl apply` | `ac adm alpha cluster create --dir <dir> --provider baremetal` |
| 集群资源定义 | 手写 `Cluster` / `BaremetalCluster` / `KubeadmControlPlane` / `MachineDeployment` 及各类模板 | 由 `ac` 从 `install-config.yaml` 渲染生成，不再手写 |
| 节点组字段 | 分散在各 CAPI 资源中 | `controlPlane.baremetal.machineInventoryPool` / `computes[].baremetal.machineInventoryPool` |
| Kubernetes 版本 | KCP/MachineDeployment 写死 `v1.35.6-acp.9` | 不写，`ac` 自动安装平台支持的最新版 |
| OS 镜像名 | `tkestack/kubeos-iso:baremetal` + `tkestack/kubeos-rootfs:baremetal` | `kubeos-iso` + `kubeos-rootfs`（镜像名不变，tag 换为 `alaudaos-45.ku.…-0.aarch64`） |
| 磁盘选择 | Live ISO 手工 `lsblk` + 软链接 `/dev/elemental-install-target` | 主机注册后停在 `AwaitingTarget`，逐台 `annotate install-target-device` 选系统盘 |
| registry 来源 | `Cluster` annotation `cpaas.io/registry-address` 手写 | 从 `cpaas-system/public-registry-credential` 读取，创建后不可改 |
| 节点组其它字段 | 可手写 CPU/内存/网络/磁盘 | 只接受 `replicas` + `baremetal.machineInventoryPool`，其余报错 |

仍沿用不变的约束：CP 与 Worker 必须使用**独立**的 `MachineRegistration` 与 `SeedImage`；`targetPlatform: linux/arm64`；三段式 catalog key 格式 `v<k8s>_<arch>_<os>`；管理 namespace `cpaas-system`；集群名不能叫 `global`。

---

## 1. 目标拓扑（示例，按现场替换）

集群名固定为（示例，沿用旧项目命名）：

```text
arm-workloadcluster
```

| 角色 | 主机名 | 节点 IP |
|---|---|---|
| Control Plane 1 | `arm-workloadcluster-cp01` | `<CP01_IP>` |
| Control Plane 2 | `arm-workloadcluster-cp02` | `<CP02_IP>` |
| Control Plane 3 | `arm-workloadcluster-cp03` | `<CP03_IP>` |
| Worker 1 | `arm-workloadcluster-worker01` | `<WORKER01_IP>` |
| Worker 2 | `arm-workloadcluster-worker02` | `<WORKER02_IP>` |
| Worker 3 | `arm-workloadcluster-worker03` | `<WORKER03_IP>` |
| API VIP | — | `10.243.166.55:6443` |

`10.243.166.55` 是 Kubernetes API 的 External Load Balancer 前端地址，不是任何节点地址。

## 2. 项目结构

```text
4.5.1/
├── README.md                 # 本文件
├── install-config.yaml       # 交给 ac adm alpha cluster create 渲染的集群配置
└── pre-stage/                # ac create 之前必须手动 apply 的资源
    ├── 01-cp-registration-seedimage.yaml     # CP MachineRegistration + SeedImage
    ├── 02-worker-registration-seedimage.yaml # Worker MachineRegistration + SeedImage
    ├── 03-cp-pool.yaml                       # CP MachineInventoryPool
    └── 04-worker-pool.yaml                   # Worker MachineInventoryPool
```

> `ac` 只会从 `install-config.yaml` 渲染并应用 `BaremetalCluster` / `Cluster` / `KubeadmControlPlane` / `BaremetalMachineTemplate` / `MachineDeployment` 等 CAPI 资源；`MachineRegistration`、`SeedImage`、`MachineInventoryPool` 这些**准备阶段资源仍需手动 apply**（它们承载了现场 Inventory 名、hostname 等无法模板化的值）。

## 3. 版本矩阵（4.5.0）

4.4.1 的确定值列在左列作对照。4.5.0 中 **Kubernetes / Kube-OVN / CoreDNS / etcd / OS 镜像 tag / registry / Bare Metal Provider 已现场确认**；OS ID 按官方文档为 `alaudaos.k.25`，以 OS Support Matrix / 交付包为准，不要沿用旧值、不要猜。

| 项目 | 4.4.1（旧，仅供对照） | 4.5.0 |
|---|---|---|
| Kubernetes | `v1.35.6-acp.9` | `v1.36.4-acp.3` ✅ |
| Alauda OS ID | `alaudaos.k.25` | `alaudaos.k.25` ✅ |
| catalog key | `v1.35.6-acp.9_arm64_alaudaos.k.25` | `v1.36.4-acp.3_arm64_alaudaos.k.25` |
| Kube-OVN chart | `v4.4.12` | `v1.16.18` ✅ |
| CoreDNS | `1.14.7-v4.4.7` | `1.14.3-v4.5.3` ✅ |
| etcd | `v3.6.13-acp.2` | `v3.6.13-acp.5` ✅ |
| Bare Metal Provider | `v1.0.0-feat.5…feat-cni-network-device` | `v4.5.11` ✅ |
| OS 镜像（ISO） | `tkestack/kubeos-iso:baremetal` | `kubeos-iso:alaudaos-45.ku.202611121351-0.aarch64` ✅ |
| OS 镜像（rootfs/reprovision） | `tkestack/kubeos-rootfs:baremetal` | `kubeos-rootfs:alaudaos-45.ku.202611121351-0.aarch64` ✅ |
| 平台 registry | `10.243.166.5:11443` | `10.243.166.36:80`（HTTP） ✅ |

## 4. 部署总流程

```text
阶段 0  前提条件：装 provider、导入 OS 镜像、填 catalog、网络、registry
   ↓
阶段 1  主机准备：MachineRegistration + SeedImage → 主机从 ISO 启动 → 注册为 MachineInventory → 安装 OS
   ↓
阶段 2  建池：为 CP / Worker 各建一个 MachineInventoryPool（手动 apply pre-stage）
   ↓
阶段 3  渲染创建：ac adm alpha cluster create（install-config.yaml）
   ↓
阶段 4  监控：ac adm alpha cluster status / wait-for install-complete
   ↓
阶段 5  验证：节点 Ready、BaremetalMachine Running、Pool READY
```

---

## 5. 阶段 0：前提条件

### 5.1 安装所需插件（在 global 集群上）

- Alauda Container Platform **Cluster Bootstrap Provider**
- Alauda Container Platform **Infrastructure Provider for Bare Metal**（umbrella chart，一并安装 bare-metal manager + elemental-operator）

若 global 集群本身就是用 `ac` 装在裸金属上的，这两个插件已经就绪；否则从 ACP Common Aligned Extensions 下载、`violet push` 上传、按集群插件安装。

### 5.2 导入 OS 镜像（两个都要，缺一不可）

4.5.0 的 Bare Metal OS 下载文件是一个归档，**同一 tag 下同时含两个镜像**，必须两个都导入、来自同一归档：

| 镜像 | 用途 |
|---|---|
| `kubeos-iso` | 喂给 `SeedImage.spec.baseImage`，构建主机初始安装/注册的 Live ISO |
| `kubeos-rootfs` | 喂给 `elemental-image-catalog`，用于 CAPI reprovision / 升级 |

以 root 在装有 containerd、能访问平台 registry 的主机（如 global 控制平面节点）上导入。Alauda OS 自带 `ctr` 但**不含 skopeo**。`/var/lib/containerd` 可用空间至少等于归档大小。导入（`nerdctl load -i <归档>`）后用 `nerdctl images` 列出 `kubeos-rootfs:alaudaos-45.ku.202611121351-0.aarch64` 与 `kubeos-iso:alaudaos-45.ku.202611121351-0.aarch64`，把两个镜像 retag + push 到平台 registry，并确认 registry 里两个 tag 都在。

> 不要混用不同归档的镜像，不要替换为独立构建的镜像，不要让集群资源指向构建 registry。

### 5.3 填充镜像目录（patch，不要 replace）

`cpaas-system` 中的 `elemental-image-catalog` ConfigMap 把 `Machine.spec.version` 映射到 reprovision 镜像。provider chart 创建的 ConfigMap 是**空的**，不加目标版本条目就无法配置任何节点。

先看现有条目：

```bash
kubectl -n cpaas-system get configmap elemental-image-catalog -o yaml
```

用 **merge patch** 加入目标版本（保留现有条目，前导 `v` 不能丢）。**两条都加**：一条三段式 OS 镜像 key（值**不含 registry 地址**，provider 用集群 registry），一条 `<版本>_etcd` key 指向 etcd 镜像：

```bash
kubectl -n cpaas-system patch configmap elemental-image-catalog \
  --type merge \
  -p '{"data":{"v1.36.4-acp.3_arm64_alaudaos.k.25":"tkestack/kubeos-rootfs:alaudaos-45.ku.202611121351-0.aarch64","v1.36.4-acp.3_etcd":"acp/k8s/etcd:v3.6.13-acp.5"}}'
```

精确核对：

```bash
kubectl -n cpaas-system get configmap elemental-image-catalog \
  -o jsonpath='{.data.v1.36.4-acp.3_arm64_alaudaos.k.25}{"\n"}'
kubectl -n cpaas-system get configmap elemental-image-catalog \
  -o jsonpath='{.data.v1.36.4-acp.3_etcd}{"\n"}'
```

> 三段式 key 是 `<k8s版本>_<架构>_<os版本>`，架构用 `arm64`；`<k8s版本>` 用带点的 `v1.36.4-acp.3`。OS 镜像条目的值**只写 `项目/镜像:tag`，不写 registry 地址**（provider 用集群 registry 拉取）。etcd 镜像按官方文档单独存为 `<版本>_etcd` 键（值 `acp/k8s/etcd:v3.6.13-acp.5`）。若 key 缺失，`BaremetalMachine` 会进入 `Failed / Reason=ImageCatalogMiss`；事后补条目不会自动清除该状态，需删除受影响的 `Machine` 让其重建。

### 5.4 网络连通性

首台主机启动 ISO 前放通：裸金属环境内所有流量、Infrastructure Services 的 DNS/NTP、etcd 2379/2380、Kube-OVN 隧道、kubelet 等集群内部流量。**只开 443 不够。**

- 自建 VIP：必须与控制平面节点同一 Layer 2 域、VRID 域内唯一、允许 VRRP 与 gratuitous ARP。
- 用外部 LB：运行 `ac create` 前先配好监听器与后端。

### 5.5 镜像仓库（⚠️ 创建后不可更改）

`ac create` 前必须确定集群从哪个仓库拉镜像：

- 默认用 global 集群的 registry，地址从 `cpaas-system/public-registry-credential` 的 `registry` 键读取；**即使仓库无需认证，该 Secret 也必须存在**。
- 也可用专用仓库；用专用仓库时还需把 OS 镜像推入其中。
- 每次重装主机都从集群 registry 拉 OS 镜像、使用集群 registry 账户。

### 5.6 主机准备

按「准备 Alauda OS」准备系统、按「注册主机」注册。主机数 = `controlPlane.replicas` + 所有 `computes` 副本数之和（示例：3 CP + 3 Worker = 6 台）。每台主机唯一 UUID，UEFI 启动，系统盘建议 ≥100 GiB。

> ⚠️ 不要从安装 global 集群期间构建的 ISO 启动业务主机，否则主机会注册到 bootstrap 节点。

---

## 6. 阶段 1：构建 SeedImage 并注册主机

### 6.1 创建 MachineRegistration + SeedImage

按 `pre-stage/01-cp-registration-seedimage.yaml` 与 `pre-stage/02-worker-registration-seedimage.yaml` 修改现场值后 apply：

- `SeedImage.spec.baseImage` 设为导入的 `kubeos-iso` 的最终平台 registry 引用；
- `install.system-uri` 指向配对的 `kubeos-rootfs`；
- `targetPlatform: linux/arm64`；
- CP 与 Worker 的 Registration/SeedImage 名称必须唯一且互相独立。

```bash
kubectl apply --dry-run=server -f pre-stage/01-cp-registration-seedimage.yaml
kubectl apply -f pre-stage/01-cp-registration-seedimage.yaml
```

取生成 ISO 的下载/校验地址：

```bash
kubectl -n cpaas-system get seedimage <cp-seedimage> -o jsonpath='{.status.downloadURL}{"\n"}'
kubectl -n cpaas-system get seedimage <cp-seedimage> -o jsonpath='{.status.checksumURL}{"\n"}'
```

确认 `SeedImageReady=True`、`downloadURL` / `checksumURL` 非空，再把生成的 ARM64 ISO 挂到主机。

### 6.2 启动主机、注册并选系统盘

把 SeedImage ISO 挂到主机虚拟光驱并从光驱启动。主机进入 Live OS 后，`elemental-register` 自动注册为 `MachineInventory`，随后停在 `AwaitingTarget`、上报它发现的磁盘候选，**等待你逐台选系统盘**。

> 4.4.1 的「注册文件里写死通用盘符 `/dev/elemental-install-target`」在 4.5.0 已弃用：选盘改为对 `MachineInventory` 打 annotate，**每台主机都要选一次，即使只有一块盘**。annotate 的值必须是候选列表里的磁盘 **ID**，`/dev/sdX`、`wwn:0x…` 形式都会被拒绝。

列候选磁盘（看 `id` / `eligible` / `path` / `sizeBytes` / 不可选原因）：

```bash
ac config use-cluster global
ac -n cpaas-system get machineinventories.elemental.cattle.io <inventory-name> \
  -o jsonpath='{range .status.install.candidates[*]}{.id}{"\t"}{.eligible}{"\t"}{.path}{"\t"}{.sizeBytes}{"\t"}{.reasons}{"\n"}{end}'
```

按大小/路径识别系统盘，选一个 `eligible=true` 的、用它的 **ID** annotate：

```bash
ac -n cpaas-system annotate machineinventories.elemental.cattle.io <inventory-name> \
  baremetal.alauda.io/install-target-device=<disk-id>
```

选中后 phase 变为 `Installing`，主机把 Alauda OS 装到该盘并重启，选择不可更改。安装成功后弹出 ISO、改 disk-first 启动。

从 global 核对 Inventory：

```bash
ac -n cpaas-system get machineinventories.elemental.cattle.io -o wide
```

每台 Inventory 需满足：`Ready=True`、`PHASE=Installed`、`os.baremetal.alauda.io/arch=arm64`、`os.baremetal.alauda.io/id=alaudaos.k.25`、`observedNetwork` 已发现、UUID/MAC 与规划对应。

---

## 7. 阶段 2：创建 MachineInventoryPool

按 `pre-stage/03-cp-pool.yaml` 与 `pre-stage/04-worker-pool.yaml` 填入真实 Inventory 名与 hostname 后 apply。

关键约束：

- 每个角色一个池，池名与 `install-config.yaml` 里引用的名字一致；
- 主机数 ≥ 对应节点组副本数；
- **一台主机只能属于一个池，两个节点组不能共用一个池**；
- 池成员字段以 4.5.0 CRD 为准（4.5.0 官方示例中成员为 `name` + `hostname`；旧项目的 `networkDevice` 字段在 4.5.0 的 `install-config` 路径下不再暴露，网络设备由主机 `observedNetwork` 决定）。

```bash
kubectl apply --dry-run=server -f pre-stage/03-cp-pool.yaml
kubectl apply -f pre-stage/03-cp-pool.yaml
kubectl -n cpaas-system get machineinventorypool <cp-pool> -o yaml
```

健康池应报 `Ready=True`、`total = len(spec.machineInventories)`、`available = total - allocated - preparing - reprovisioning - unavailable`。

---

## 8. 阶段 3：渲染并创建集群

### 8.1 修改 install-config.yaml

按 `install-config.yaml` 模板填好：

- `controlPlane.baremetal.machineInventoryPool` → CP 池名；
- 每个 `computes[].baremetal.machineInventoryPool` → 对应 Worker 池名；
- LB `address` / `port` / `vrid`（用 external LB 时删掉 `vrid`）。

节点组**只接受 `replicas` 和 `baremetal.machineInventoryPool`**；不要填 `cpuCore` / `memoryGiB` / `network` / `disks` / `hosts`，也不要填 `provider.baremetal` / `credentialRef`。

> SSH 公钥：4.4.1 里是手写进 `KubeadmControlPlane` / `KubeadmConfigTemplate`；4.5.0 这些资源由 `ac` 渲染生成。若 `install-config.yaml` 不提供 SSH key 字段，则在 `ac adm alpha cluster manifests` 渲染出的 KubeadmConfigTemplate 里补上 `<SSH_AUTHORIZED_KEY>`（或按 4.5.0 文档指定的接入方式）。私钥不得进入仓库。

### 8.2 先渲染核对（推荐）

```bash
ac config use-cluster global
ac adm alpha cluster manifests --dir . --provider baremetal
```

核对渲染出的 CAPI 资源是否符合预期（集群名、引用、LB、CIDR 等），确认无误再创建。

### 8.3 创建集群

```bash
ac config use-cluster global
ac adm alpha cluster create --dir . --provider baremetal
```

- `ac` 先检查 global 上的 provider CRD、池及容量、registry；检查失败不改任何东西，错误信息会指出失败项。
- `create` 应用对象后立即返回，集群随后继续构建。
- 想阻塞等就绪加 `-wait`；`--timeout` 默认 `2h`，只限制等待时间。
- 若 `create` 中途停止，**再次运行相同命令**即可（幂等）。

---

## 9. 阶段 4：监控创建进度

```bash
ac config use-cluster global
ac adm alpha cluster status --cluster arm-workloadcluster       # 打印四个阶段
ac adm alpha cluster wait-for install-complete --cluster arm-workloadcluster  # 等四个阶段全部就绪
```

四个阶段全部就绪后再进入验证；否则看 `BaremetalMachine` / `MachineInventory` / `BaremetalCluster` 上的 condition 排查。

---

## 10. 阶段 5：验证

```bash
ac config sync
ac config use-cluster arm-workloadcluster
ac get nodes
ac config use-cluster global
```

确认：

- 每个节点 `Ready`，`ARCH` 为 `arm64`；
- 每个 `BaremetalMachine` 报 `Running`；
- 每个 `MachineInventoryPool` 的 `READY=True`。

```bash
ac -n cpaas-system get machineinventorypools.infrastructure.cluster.x-k8s.io \
  -o custom-columns='NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,TOTAL:.status.total,AVAILABLE:.status.available'
```

最终验收（对应旧项目第 8 节）：

- CP 标签 `kube-ovn/role=master`、Worker 标签 `kube-ovn/role=worker`；
- kube-ovn、CoreDNS、etcd 与系统 Pod 正常；
- Pod-to-Pod / Pod-to-Service / Node-to-Node / API 访问正常；
- 没有 `ImageCatalogMiss`、`OSFamilyUnknown`、Inventory 未就绪、错误网卡或重复 IP。

---

## 11. 现场值清单（apply 前必须全部确认）

已确认的组件版本（Kubernetes `v1.36.4-acp.3`、Kube-OVN `v1.16.18`、CoreDNS `1.14.3-v4.5.3`、etcd `v3.6.13-acp.5`）见第 3 节，下方不再重复列出。其余已确认：API VIP `10.243.166.55`、registry `10.243.166.36:80`（HTTP）、镜像名 `kubeos-iso`/`kubeos-rootfs`、镜像 tag `alaudaos-45.ku.202611121351-0.aarch64`、OS ID `alaudaos.k.25`。

```text
<PROJECT>                    镜像 project（默认沿用 tkestack，待 4.5.0 文档确认）
<OS_ID>                      Alauda OS ID（alaudaos.k.25，官方文档）
<SSH_AUTHORIZED_KEY>         写入节点的 SSH 公钥（4.5.0 由 ac 渲染 KubeadmConfigTemplate，接入方式见 8.1）
<CP_INVENTORY_1/2/3>         三台 CP 注册后的真实 Inventory 名
<WORKER_INVENTORY_1/2/3>     三台 Worker 注册后的真实 Inventory 名
<CP01_IP> … <WORKER03_IP>    六台节点的规划 IP
```

检查占位符是否残留：

```bash
grep -RInE '<[A-Z0-9_]+>' README.md install-config.yaml pre-stage
```

`<...>` 出现在待 apply 的 YAML 中时不要继续。Elemental 运行时表达式 `${System Information/UUID}`、`${System Information/Serial Number}`、`${Runtime/Architecture}` 是合法内容，不要替换。

---

## 12. ARM 镜像关系（三类引用不能互换）

| 引用 | 镜像 | 用途 |
|---|---|---|
| `SeedImage.spec.baseImage` | `kubeos-iso` | 构建 Live ISO |
| `MachineRegistration.spec.config.elemental.install.system-uri` | `kubeos-rootfs` | Live ISO 首次写入系统 |
| `elemental-image-catalog` | `kubeos-rootfs` | CAPI reprovision / upgrade |

不要把 ISO 写进 catalog，也不要把 rootfs 写成 SeedImage 的 `baseImage`。ISO 与 rootfs 必须来自**同一 4.5.0 ARM64 交付包**。六台节点全部 ARM64，无需旧项目里 x86/ARM 混布时切换 catalog 的步骤。

---

## 13. 故障排查边界

| 症状 | 排查方向 |
|---|---|
| SeedImage 无下载地址 | 检查 ARM ISO 导入、默认 StorageClass/PVC、Bare Metal Provider；`cleanupAfterMinutes` 后 URL 可能被清理 |
| Inventory 未 Ready | 是否仍从 Live ISO 启动、网络可达、时间同步、TPM、SMBIOS/DMI |
| 反复启动 ISO | 弹出虚拟介质并把 BMC 启动顺序改为 disk-first |
| `ImageCatalogMiss` | 确认三段式 key `v1.36.4-acp.3_arm64_alaudaos.k.25` 指向 `kubeos-rootfs` 而非 ISO，且 `v1.36.4-acp.3_etcd` 已加 |
| `OSFamilyUnknown` | 检查 Inventory 的 `os.baremetal.alauda.io/id` 是否为 `alaudaos.k.25` |
| rootfs 拉取失败 | 核对 `system-uri`、Live ISO registry 配置、交付包导入方式 |
| Pool 不可用 | 检查 Inventory 名、owner、Ready、OS/arch 标签、`observedNetwork` |
| API 不通 | 检查 `10.243.166.55:6443` 是否 TCP 透传到三台 CP，Worker 不进 API LB |
| CIDR 冲突 | 停止，重新选不与 Global / 其他 Workload / 物理网络冲突的 Pod/Service/Join CIDR |
| 字段名报错 | 节点组里填了 `replicas` + `machineInventoryPool` 以外的字段，删掉即可 |

---

## 14. 安全注意事项

密码、registry 凭据、kubeconfig、私钥、Registration URL、临时令牌不得写入本项目。SSH 公钥可以写入 YAML，私钥不能进入仓库。`cleanupAfterMinutes` 相关的临时下载地址不要提交到 Git。
