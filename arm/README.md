# ARM64 裸金属业务集群部署手册（ACP 4.5.0）

本手册在 **ACP 4.5.0** 平台上部署一套**全 ARM64 的 Bare Metal Provider 业务集群**：主机使用 Alauda OS KU，集群用 `ac` CLI + `install-config.yaml` 渲染创建。
内容依据 ACP 4.5 官方文档（见[附录 F](#附录-f-官方文档索引)）；与 4.4.1 旧项目的差异见[附录 C](#附录-c-与-441-的差异)。

---

## 0. 开工前必读

### 0.1 现场值总表

| 项 | 值 | 状态 | 写在哪 |
|---|---|---|---|
| 集群名 | `arm-workloadcluster`（沿用旧项目命名；不能叫 `global`，不能以 `global-` 开头） | ⚠️ 确认是否沿用（改名要同步改右列三处） | `install-config.yaml` 的 `cluster.clusterName`；`pre-stage/02`、`03` 的 `spec.clusterName` |
| API VIP（外部 LB 前端） | `10.243.166.55:6443` | ✅ 已确认 | `install-config.yaml` 的 `cluster.network.loadBalancer.address` / `port` |
| 平台 registry | `10.243.166.36:80`（HTTP） | ⚠️ 待确认（见 0.2 第 1 条） | `pre-stage/01-registration-seedimage.yaml`（`system-uri`、`baseImage`、`registries.conf` 补丁）；第 2 步推送命令 |
| 镜像项目 | `tkestack` | ✅ 已确认 | 第 2 步推送命令；第 3 步 catalog；`pre-stage/01` |
| 镜像名 | `kubeos-iso` / `kubeos-rootfs` | ✅ 已确认 | 同上 |
| OS 镜像 tag | `alaudaos-45.ku.202611121351-0.aarch64` | ✅ 已确认 | 同上 |
| OS ID | `alaudaos.k.25` | ✅ 已确认 | `pre-stage/01` 的 `os.baremetal.alauda.io/id`；第 3 步 catalog key |
| Kubernetes | `v1.36.4-acp.3`（不写进 `install-config.yaml`，新集群使用 global 的版本） | ✅ 已确认 | 第 3 步 catalog key |
| etcd | `v3.6.13-acp.5` | ✅ 已确认 | 第 3 步 catalog 的 `v1.36.4-acp.3_etcd` 值 |
| Pod CIDR / Service CIDR | `100.150.0.0/16` / `100.151.0.0/16`（示例，沿用旧项目，按现场规划） | ⚠️ 待确认（不能重叠，见 0.2 第 2 条） | `install-config.yaml` 的 `cluster.network.podCIDR` / `serviceCIDR` |
| Join CIDR | `100.64.0.0/16` | ⚠️ 待确认（见 0.2 第 2 条） | `install-config.yaml` 的 `cluster.network.kubeOVN.joinCIDR` |
| NTP 服务器 | `<NTP_SERVER>` | ⏳ 待填 | `install-config.yaml` 的 `cluster.ntpServers` |
| SSH 公钥 | `<SSH_AUTHORIZED_KEY>`（节点 `boot` 用户） | ⏳ 待填 | `install-config.yaml` 的 `cluster.sshKeys` |
| CP Inventory 名 | `<CP_INVENTORY_1/2/3>`（`alaudaos-ku-arm64-<system-uuid>`） | ⏳ 待填（第 6 步后） | `pre-stage/02-cp-pool.yaml` |
| Worker Inventory 名 | `<WORKER_INVENTORY_1/2/3>` | ⏳ 待填（第 6 步后） | `pre-stage/03-worker-pool.yaml` |
| 6 台节点规划 IP | `<CP01_IP>` … `<WORKER03_IP>` | ⏳ 待填 | 仅本 README 目标拓扑表 |
| Registration 名 | `alaudaos-ku-arm64`（SeedImage `alaudaos-ku-arm64-iso`） | ✅ 已确认 | `pre-stage/01-registration-seedimage.yaml` |

**目标拓扑**（示例，按现场替换）：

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

检查占位符是否残留（在 `arm/` 目录下执行）：

```bash
grep -RInE '<[A-Z0-9_]+>' README.md install-config.yaml pre-stage
```

`<...>` 出现在待 apply 的 YAML 中时不要继续。Elemental 运行时表达式 `${System Information/UUID}`、`${System Information/Serial Number}`、`${Runtime/Architecture}` 是合法内容，不要替换。

### 0.2 待确认事项（开工前找研发/客户确认）

1. **HTTP 仓库**：本现场仓库是 HTTP（`10.243.166.36:80`），官方裸金属文档没有覆盖 HTTP 仓库；排障表中 `ImageResolved=False / Reason=RegistryUnavailable` 一条要求仓库能以 HTTPS 应答。部署前请研发确认三处是否都支持 HTTP：
   - global 解析 OS 镜像；
   - Live ISO 拉 rootfs；
   - 主机重装拉 OS 镜像。

   另需确认 `pre-stage/01-registration-seedimage.yaml` 里手写的 `registries.conf` 补丁是否还需要（官方 KU 模板没有这段，仓库配置由 elemental-operator 从 `public-registry-credential` 注入）。
2. **Join CIDR**：Pod、Service、Join 三个 CIDR 彼此不能重叠，也不能与主机网络、同一 global 下其他集群（包括 global 自己）的 CIDR 重叠。`100.64.0.0/16` 是 Kube-OVN join CIDR 的默认值，global 很可能也用的是它；开工前查 global 的 join CIDR，冲突就换。
3. **外部 LB**：是否已按 [1.3](#13-cluster-endpoint外部-lb) 配好（含 `6443` 和 `11780` 两个端口）。
4. **组件版本**：Kube-OVN、CoreDNS、Bare Metal Provider 的版本官方文档未列出，[附录 D](#附录-d-版本矩阵) 中的值仅为现场确认值。

### 0.3 总流程

| 步骤 | 做什么 | 在哪执行 | 通过标准 |
|---|---|---|---|
| 1 | 前提条件逐项确认 | global / 网络 / LB / 主机 | 第 1 节所有项打勾 |
| 2 | 推送 OS 镜像 | 有 Core Package 的 Linux 主机 | 两个镜像 `tags/list` 都返回目标 tag |
| 3 | 添加 image catalog key | global | 两个 key 精确查到期望值 |
| 4 | 创建 Registration 并构建 ISO | global | `SeedImageBuildSuccess`，ISO 哈希一致 |
| 5 | 启动主机并选系统盘 | 主机控制台 + global | 每台主机 phase 进入 `Installing` |
| 6 | 确认可用主机 | global | 每台 `READY=True`、`PHASE=Installed`、`POOL=<none>` 等 |
| 7 | 创建 MachineInventoryPool | global | 每个池 `READY=True`、`AVAILABLE` ≥ 副本数 |
| 8 | 填写 `install-config.yaml` 并渲染 | 本地 + global | 渲染出的 CAPI 资源核对无误 |
| 9 | 创建集群并监控 | global | 四个阶段全部就绪 |
| 10 | 验证 | 业务集群 + global + 外部 LB | 节点 Ready、Machine Running、LB 后端健康 |

### 0.4 文件清单

```text
arm/
├── README.md                 # 本文件
├── install-config.yaml       # 交给 ac adm alpha cluster create 渲染的集群配置
└── pre-stage/                # ac create 之前必须手动 apply 的资源
    ├── 01-registration-seedimage.yaml  # KU arm64 的 MachineRegistration + SeedImage（CP / Worker 共用）
    ├── 02-cp-pool.yaml                 # CP MachineInventoryPool
    └── 03-worker-pool.yaml             # Worker MachineInventoryPool
```

> `ac` 只会从 `install-config.yaml` 渲染并应用 `BaremetalCluster` / `Cluster` / `KubeadmControlPlane` / `BaremetalMachineTemplate` / `MachineDeployment` 等 CAPI 资源；`MachineRegistration`、`SeedImage`、`MachineInventoryPool` 这些**准备阶段资源仍需手动 apply**（它们承载了现场 Inventory 名、hostname 等无法模板化的值）。

---

## 1. 前提条件（逐项打勾）

### 1.1 平台与插件

- [ ] **`ac` 以平台管理员登录**：

  ```bash
  ac login https://<platform-address> --name <session-name>
  ```

- [ ] **global 上已装 Alauda Container Platform Cluster Bootstrap Provider**。
- [ ] **global 上已装 Alauda Container Platform Infrastructure Provider for Bare Metal**（umbrella chart，一并安装 bare-metal manager + elemental-operator）。

  若 global 集群本身就是用 `ac` 装在裸金属上的，这两个插件已经就绪；否则从 ACP Common Aligned Extensions 下载、`violet push` 上传、按集群插件安装。
- [ ] **平台证书**：仅当平台访问地址用的是用户自己提供的证书时需要检查；provider 已装好且 elemental-operator 在运行可跳过。

  ```bash
  ac config use-cluster global
  ac -n cpaas-system get secret dex.tls -o jsonpath='{.data}' | jq -r 'keys | join(",")'
  ```

  输出含 `ca.crt` 就继续；否则在 Infrastructure Provider for Bare Metal 的 ModuleInfo 的 `spec.valuesOverride` 里加：

  ```yaml
  spec:
    valuesOverride:
      acp/chart-cluster-api-provider-baremetal:
        elemental:
          tls:
            caCertSecretKey: tls.crt
  ```

  插件已装时先找 ModuleInfo 名字再编辑，保留 `valuesOverride` 下其他 key：

  ```bash
  ac get moduleinfo -l cpaas.io/module-name=cluster-api-provider-baremetal
  ac edit moduleinfo <name>
  ```

  不这样做时 elemental-operator 起不来（见[附录 A](#附录-a-排障速查)）。

### 1.2 网络放通

- [ ] 首台主机启动 ISO 前，按下表放通：

| 源 | 目的 | 端口 | 用途 |
|---|---|---|---|
| 每台主机（Live ISO 首次启动） | 平台访问地址 | 443 | `elemental-register` 注册主机 |
| 每台业务集群主机（装机期间与稳定运行） | 平台访问地址，路径 `/kubernetes/global` | 443 | `elemental-system-agent` 通过平台 ingress 轮询自己的 plan |
| 每台主机（首次装机、以后每次重装） | 平台镜像仓库 `10.243.166.36` | 80（本现场；端口即仓库地址中的端口） | 拉 Alauda OS 镜像 |
| 业务集群所有节点 | Cluster Endpoint `10.243.166.55` | 6443 | kubeadm join、kubelet 访问 API server |
| 业务集群所有节点 | 平台镜像仓库 | 80 | 拉 CoreDNS、kube-proxy、Kube-OVN 等镜像 |
| global 节点 | Cluster Endpoint | 6443、11780 | Cluster API 管理集群；平台流量 |
| 所有节点 | DNS 服务器 | 53 UDP+TCP | 解析平台访问地址、仓库等 |
| 所有节点 | NTP 服务器 | 123 UDP | 时间同步 |
| 集群内部 | 集群内部 | etcd 2379/2380、Kube-OVN 隧道、kubelet 等 | 裸金属环境内集群内部流量，见官方通信矩阵 Within a Cluster |

> ⚠️ 只放通 443 的防火墙审批会导致主机注册成功、却在安装或加入集群时失败。

- [ ] 若改用自建 VIP（`type: internal`）：VIP 必须与控制平面节点同一 Layer 2 域、VRID 域内唯一、允许 VRRP 与 gratuitous ARP。本项目使用外部 LB，见 1.3。

### 1.3 Cluster Endpoint（外部 LB）

本项目 `install-config.yaml` 中 `loadBalancer.type: external`，必须在运行 `ac adm alpha cluster create` **之前**配好外部 LB。

- [ ] **监听**：四层 TCP 转发、TLS 透传（API server 自己终止 TLS）。
- [ ] **前端**：一个固定 VIP `10.243.166.55`（必须是 IP 地址，不能用域名/FQDN），转发两个端口，后端为所有控制平面节点：
  - `6443`：业务集群 Kubernetes API，global 节点和业务集群所有节点访问；
  - `11780`：global 到业务集群的平台流量（如监控），global 节点访问。
- [ ] **后端**：每个控制平面节点 IP，两个端口都要；不要加 Worker。
- [ ] **健康检查**：优先 HTTPS `https://<control-plane-node-ip>:6443/healthz`，要求 HTTP 200；设备不支持时才用 TCP 检查。
- [ ] **后端维护**：控制平面节点增加、替换、移除时由 LB 管理方更新后端，provider 不管外部 LB。升级/替换节点时会从同一个池取主机，池里备机的 IP 要能及时加入后端。
- [ ] **可达性**：所有控制平面节点和 global 集群都要能访问前端。
- [ ] **证书**：endpoint 上不能挂客户自签/自有证书。

### 1.4 镜像仓库（⚠️ 创建后不可更改）

`ac create` 前必须确定集群从哪个仓库拉镜像：

- [ ] 默认用 global 集群的 registry，地址从 `cpaas-system/public-registry-credential` 的 `registry` 键读取；**即使仓库无需认证，该 Secret 也必须存在**。
- [ ] 也可用专用仓库；用专用仓库时还需把 OS 镜像推入其中。
- 每次重装主机都从集群 registry 拉 OS 镜像、使用集群 registry 账户。
- ISO 例外：global 按 `SeedImage.spec.baseImage` 原样构建。

> ⚠️ 本现场仓库是 HTTP，风险与待确认项见 [0.2 第 1 条](#02-待确认事项开工前找研发客户确认)。

### 1.5 主机

按官方「准备 Alauda OS」准备系统、按「注册主机」注册（见附录 F）。

- [ ] **主机数** = `controlPlane.replicas` + 所有 `computes` 副本数之和（示例：3 CP + 3 Worker = 6 台）。每台主机唯一 UUID，UEFI 启动，系统盘建议 ≥100 GiB（现场经验值，官方文档未规定）。
- [ ] **SMBIOS**：arm64 主机必须提供 SMBIOS 数据。没有 SMBIOS 的 arm64 机器无法注册（Registration 中的 `${System Information/UUID}` 等也取自 SMBIOS）。
- [ ] **磁盘与启动顺序**：启动 ISO 前给每块盘分类，记下系统盘和必须保留数据的盘。清掉系统盘和废弃的旧启动盘，确保主机从 ISO 而不是旧系统启动。其他盘上残留的旧系统分区（`COS_*` 标签）安装时会被清掉；无法安全清除时主机在安装前停下，并在 `status.install.staleSystemDisks` 中列出该盘（`action: Blocked`）。启动顺序光驱优先；虚拟机上弹出光驱不生效时，改为硬盘优先、光驱其次。
- [ ] **时钟**：主机启动 ISO 时时间必须正确，所有节点同一时区、相互误差 ≤ 10 秒，否则控制平面起不来，流程中没有任何一步替你检查。在 BIOS/UEFI 或 BMC 中设置时间（系统盘会被清空，不能在 OS 里设），硬件时钟用 UTC。现场 NTP 放通 UDP 123，并写进 `install-config.yaml` 的 `cluster.ntpServers`。节点 Ready 后用 `timedatectl`、`chronyc tracking` 确认。

> ⚠️ 不要从安装 global 集群期间构建的 ISO 启动业务主机，否则主机会注册到 bootstrap 节点。

---

## 2. 推送 OS 镜像

**在哪执行**：以 root 在一台 Linux 主机上，Core Package 解压出的 `installer/` 目录下。

4.5.0 的 Bare Metal OS 下载文件是一个归档，**同一 tag 下同时含两个镜像**，必须两个都导入、来自同一归档：

| 镜像 | 用途 |
|---|---|
| `kubeos-iso` | 喂给 `SeedImage.spec.baseImage`，构建主机初始安装/注册的 Live ISO |
| `kubeos-rootfs` | 喂给 `elemental-image-catalog`，用于 CAPI reprovision / 升级 |

执行主机须满足：

- 能访问平台 registry；
- 已解压**当前 ACP 版本的 Core Package**（用其中的 `packtool`）；
- `/var/tmp` 剩余空间 ≥ 归档大小；
- registry 中 `tkestack` 项目已存在，使用能推送到该项目的账号。

`<host-arch>` 是执行主机自身的架构，`amd64` 或 `arm64`：

```bash
read -rsp 'Registry password: ' REGISTRY_PASSWORD; echo
for repo in kubeos-iso kubeos-rootfs; do
  res/<host-arch>/packtool image push <OS 归档.tar> \
    "10.243.166.36/tkestack/${repo}:alaudaos-45.ku.202611121351-0.aarch64" \
    --ref "${repo}:alaudaos-45.ku.202611121351-0.aarch64" \
    -u "<registry-username>" -p "${REGISTRY_PASSWORD}"
  # 官方命令用 https://；本现场仓库为 HTTP，改用 http://
  curl -sS -u "<registry-username>:${REGISTRY_PASSWORD}" \
    "http://10.243.166.36/v2/tkestack/${repo}/tags/list"; echo
done
unset REGISTRY_PASSWORD
```

> ⚠️ **不要用 `docker push`、`nerdctl push` 或其他会改写镜像 manifest 的工具**：Alauda OS KU 安装程序按归档里的原始 manifest 读取。不要混用不同归档的镜像，不要替换为独立构建的镜像，不要让集群资源指向构建 registry。

**✅ 通过标准**：

- `kubeos-iso` 和 `kubeos-rootfs` 的 `tags/list` 都返回 `alaudaos-45.ku.202611121351-0.aarch64`。

**❌ 不通过**：检查 registry 地址、账号、`tkestack` 项目和推送输出。

---

## 3. 添加 image catalog key

**在哪执行**：global 集群。

`cpaas-system` 中的 `elemental-image-catalog` ConfigMap 把 `Machine.spec.version` 映射到 reprovision 镜像。缺少「Kubernetes 版本 + 架构 + OS」对应的 key 时，主机会一直等待，不会被安装。global 若是用 `ac` 装在裸金属上，安装时已为 global 主机的 OS/架构写过 key；ARM KU 主机的 key 要按下面核对，缺哪条补哪条。

先看现有条目：

```bash
ac config use-cluster global
ac -n cpaas-system get configmap elemental-image-catalog -o yaml
```

用 **merge patch**（不要 replace）加入目标版本，保留现有条目，前导 `v` 不能丢。**两条都加**：一条三段式 OS 镜像 key（值**不含 registry 地址**，provider 用集群 registry），一条 `<版本>_etcd` key 指向 etcd 镜像：

```bash
ac -n cpaas-system patch configmap elemental-image-catalog \
  --type merge \
  -p '{"data":{"v1.36.4-acp.3_arm64_alaudaos.k.25":"tkestack/kubeos-rootfs:alaudaos-45.ku.202611121351-0.aarch64","v1.36.4-acp.3_etcd":"acp/k8s/etcd:v3.6.13-acp.5"}}'
```

精确核对（key 里的点要用 `\.` 转义，否则 jsonpath 会当成多层路径、查不到值）：

```bash
ac -n cpaas-system get configmap elemental-image-catalog \
  -o jsonpath='{.data.v1\.36\.4-acp\.3_arm64_alaudaos\.k\.25}{"\n"}'
ac -n cpaas-system get configmap elemental-image-catalog \
  -o jsonpath='{.data.v1\.36\.4-acp\.3_etcd}{"\n"}'
```

> 三段式 key 是 `<k8s版本>_<架构>_<os版本>`，架构用 `arm64`；`<k8s版本>` 用带点的 `v1.36.4-acp.3`。OS 镜像条目的值**只写 `项目/镜像:tag`，不写 registry 地址**（provider 用集群 registry 拉取）。etcd 镜像按官方文档单独存为 `<版本>_etcd` 键（值 `acp/k8s/etcd:v3.6.13-acp.5`）。
>
> ⚠️ 不要删除已有的 key（加节点、替换故障节点还要用）；升级进行中不要改 catalog。

**✅ 通过标准**：

- 第一条输出 `tkestack/kubeos-rootfs:alaudaos-45.ku.202611121351-0.aarch64`；
- 第二条输出 `acp/k8s/etcd:v3.6.13-acp.5`。

**❌ 不通过**：重新执行 patch。若建集群后才发现缺 key，`BaremetalMachine` 会停在 `Allocated`（`ImageResolved=False / Reason=ImageCatalogMiss`）；补上 key 后会**自动继续，不要删除 Machine**（附录 A `ImageCatalogMiss`）。

---

## 4. 创建 Registration 并构建 ISO

**在哪执行**：global 集群；ISO 哈希在保存 ISO 的机器上比对。

一种 OS + 一种架构只要一份 Registration 和一个 ISO（本项目 `alaudaos-ku-arm64`）。CP 和 Worker 共用同一个 ISO，以后其他 ARM KU 业务集群也共用；主机是 CP 还是 Worker，由第 7 步把它放进哪个池决定。

按 `pre-stage/01-registration-seedimage.yaml` 核对现场值后 apply：

- `install.device-selection: inventory`：必须保留，否则第 5 步的选盘流程不生效；
- `SeedImage.spec.baseImage` → `kubeos-iso`；`install.system-uri` → 配对的 `kubeos-rootfs`（同一归档、同一 tag）；
- `targetPlatform: linux/arm64`；
- `registration.tpm-mode: auto`：有可用的硬件 TPM 就用，没有就用模拟 TPM。

```bash
ac config use-cluster global
ac apply -f pre-stage/01-registration-seedimage.yaml
ac -n cpaas-system wait --for=condition=SeedImageReady=True \
  seedimage/alaudaos-ku-arm64-iso --timeout=30m
ac -n cpaas-system get seedimage alaudaos-ku-arm64-iso \
  -o jsonpath='{.status.conditions[?(@.type=="SeedImageReady")].reason}{"\n"}{.status.downloadURL}{"\n"}{.status.checksumURL}{"\n"}'
```

下载 ISO 后比对哈希（ISO 原文件名含冒号，`sha256sum -c` 往往找不到文件，直接比哈希）：

```bash
curl -sSk <checksum-url> | awk '{print $1}'    # 期望值
sha256sum <saved-iso-file> | awk '{print $1}'  # 实际值
```

`cleanupAfterMinutes`（120 分钟）后下载地址会被清空，但 `SeedImageReady` 可能仍为 `True`。需要新地址时删掉 SeedImage 再 apply，然后重复上面的 `wait` 和 `get`：

```bash
ac config use-cluster global
ac -n cpaas-system delete seedimage alaudaos-ku-arm64-iso
ac apply -f pre-stage/01-registration-seedimage.yaml
```

已经从旧 ISO 启动的主机会继续注册，其余主机用新 ISO 启动。

> 现场 DNS 若需特殊配置才能注册，加到 `MachineRegistration.spec.config.cloud-config`；不要把 `/etc/resolv.conf` 写进 `SeedImage.spec.cloud-config`。

**✅ 通过标准**：

- `get` 输出第一行是 `SeedImageBuildSuccess`，两个 URL 都不为空；
- 两个哈希一致，再把 ISO 挂到主机。

**❌ 不通过**：见附录 A「SeedImage 无下载地址」。

---

## 5. 启动主机并选系统盘

**在哪执行**：主机控制台（BMC 挂 ISO、必要时配静态地址）；global 集群（查 Inventory、选盘）。

把 SeedImage ISO 挂到主机虚拟光驱并从光驱启动。主机进入 Live OS 后，`elemental-register` 自动注册为 `MachineInventory`（名字为 `alaudaos-ku-arm64-<system-uuid>`），随后停在 `AwaitingTarget`、上报它发现的磁盘候选，**等待你逐台选系统盘**。

Live ISO 里拿不到 DHCP 地址时，在主机控制台配静态地址：

```bash
nmcli connection show
nmcli connection modify "Wired connection 1" \
  ipv4.method manual \
  ipv4.addresses <host-ip>/<prefix-length> \
  ipv4.gateway <gateway-ip> \
  ipv4.dns <dns-ip> \
  ipv4.ignore-auto-dns yes
nmcli connection up "Wired connection 1"
```

列出主机，用 `IP`（主机访问 global 用的地址）把 Inventory 和物理机对上：

```bash
ac config use-cluster global
ac -n cpaas-system get machineinventories.elemental.cattle.io \
  -o custom-columns='NAME:.metadata.name,PHASE:.status.install.phase,IP:.metadata.labels.elemental\.cattle\.io/registration-ip'
```

> 4.4.1 的「注册文件里写死通用盘符 `/dev/elemental-install-target`」在 4.5.0 已弃用：选盘改为对 `MachineInventory` 打 annotate，**每台主机都要选一次，即使只有一块盘**。annotate 的值必须是候选列表里的磁盘 **ID**，`/dev/sdX`、`wwn:0x…` 形式都会被拒绝。

列候选磁盘（看 `id` / `eligible` / `path` / `sizeBytes` / 不可选原因）：

```bash
ac -n cpaas-system get machineinventories.elemental.cattle.io <inventory-name> \
  -o jsonpath='{range .status.install.candidates[*]}{.id}{"\t"}{.eligible}{"\t"}{.path}{"\t"}{.sizeBytes}{"\t"}{.reasons}{"\n"}{end}'
```

按大小/路径识别系统盘，选一个 `eligible=true` 的、用它的 **ID** annotate：

```bash
ac -n cpaas-system annotate machineinventories.elemental.cattle.io <inventory-name> \
  baremetal.alauda.io/install-target-device=<disk-id>
```

选中后主机把 Alauda OS 装到该盘并重启，**选择不可更改**。选盘需要 `cpaas-system` 中 `machineinventories` 的 `patch` 和 `machineinventories/installtarget` 的 `update` 权限，用平台管理员执行。

**✅ 通过标准**：

- 每台主机都已注册为 `alaudaos-ku-arm64-<system-uuid>`；
- annotate 后 phase 变为 `Installing`。

**❌ 不通过**：提示主机最近未上报时，确认主机仍在 Live ISO 中再执行一次 annotate；其他情况见附录 A「注册」阶段各行。

---

## 6. 确认可用主机

**在哪执行**：global 集群。

```bash
ac config use-cluster global
ac -n cpaas-system get machineinventories.elemental.cattle.io \
  -o custom-columns='NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,PHASE:.status.install.phase,PLAN:.status.plan.secretRef.name,ARCH:.metadata.labels.os\.baremetal\.alauda\.io/arch,OS:.metadata.labels.os\.baremetal\.alauda\.io/id,POOL:.metadata.annotations.baremetal\.alauda\.io/pool'
```

记下准确的 Inventory 名，填进 0.1 和第 7 步的池文件。`global-*` 开头的是 global 集群的主机，不要放进业务集群的池。

**✅ 通过标准**（每台主机）：

- `READY=True`、`PHASE=Installed`、`PLAN` 不是 `<none>`、`POOL` 为 `<none>`；
- `ARCH=arm64`、`OS=alaudaos.k.25`；
- 需要每次重装都保持注册时 IP 的，`spec.observedNetwork` 与预期网卡一致。

**❌ 不通过**：见附录 A「Inventory 未 Ready」「`OSFamilyUnknown`」。

---

## 7. 创建 MachineInventoryPool

**在哪执行**：global 集群。

按 `pre-stage/02-cp-pool.yaml` 与 `pre-stage/03-worker-pool.yaml` 填入真实 Inventory 名与 hostname 后 apply。关键约束：

- 每个角色一个池，池名与 `install-config.yaml` 里引用的名字一致；
- 主机数 ≥ 对应节点组副本数；
- **一台主机只能属于一个池，两个节点组不能共用一个池**；
- `spec.clusterName` 写业务集群名 `arm-workloadcluster`；
- 池成员字段：`name`（必填，Inventory 准确名字）、`hostname`（可选，不填用 Inventory 名）、`networkDevice`（可选，按主机覆盖网卡，只有各主机网卡名不一致时才需要）。

```bash
ac config use-cluster global
ac apply -f pre-stage/02-cp-pool.yaml -f pre-stage/03-worker-pool.yaml
ac -n cpaas-system get machineinventorypools.infrastructure.cluster.x-k8s.io \
  -o custom-columns='NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,TOTAL:.status.total,AVAILABLE:.status.available'
```

**✅ 通过标准**（每个池）：

- `READY=True`；
- `TOTAL` 等于所列 Inventory 数；
- `AVAILABLE` ≥ 对应节点组 `replicas`。

**❌ 不通过**：看池的 `MembersValid` condition，它会点名出问题的 Inventory；另见附录 A「Pool 不可用」。

---

## 8. 填写 install-config.yaml 并渲染

**在哪执行**：在 `arm/` 目录编辑文件；渲染命令以 global 为目标执行。

按 `install-config.yaml` 模板填好：

- `controlPlane.baremetal.machineInventoryPool` → CP 池名；
- 每个 `computes[].baremetal.machineInventoryPool` → 对应 Worker 池名；
- LB `address` / `port` / `vrid`（用 external LB 时删掉 `vrid`）；
- `cluster.sshKeys` → 节点 SSH 公钥；`cluster.ntpServers` → 现场 NTP；
- `cluster.network` 的三个 CIDR 按 0.2 第 2 条确认。

节点组**只接受 `replicas` 和 `baremetal.machineInventoryPool`**；不要填 `cpuCore` / `memoryGiB` / `network` / `disks` / `hosts`，也不要填 `provider.baremetal` / `credentialRef`。

> SSH 公钥：4.4.1 里是手写进 `KubeadmControlPlane` / `KubeadmConfigTemplate`；4.5.0 写在 `install-config.yaml` 的 `cluster.sshKeys`，`ac` 把它渲染给节点上的 `boot` 用户（登录：`ssh boot@<节点 IP>`）。不要手改 `manifests/` 里渲染出的文件。私钥不得进入仓库。

先渲染核对（推荐）：

```bash
ac config use-cluster global
ac adm alpha cluster manifests --dir . --provider baremetal
```

**✅ 通过标准**：

- 0.1 的占位符检查没有残留；
- 渲染出的 CAPI 资源符合预期（集群名、引用、LB、CIDR 等）。

**❌ 不通过**：改 `install-config.yaml` 后重新渲染；字段名报错见附录 A。

---

## 9. 创建集群并监控

**在哪执行**：global 集群，在 `arm/` 目录下。

> 前提：外部 LB 已按 1.3 配好。

```bash
ac config use-cluster global
ac adm alpha cluster create --dir . --provider baremetal
```

- **第 8 步已渲染过 `manifests/`，`create` 询问是否复用时答 `n` 重新渲染**：复用会跳过创建前检查（provider CRD、池及容量、registry）。集群还没创建时重新渲染是安全的。（直接回车是复用；非交互执行时传 `--reuse-manifests=false`。）
- `ac` 先检查 global 上的 provider CRD、池及容量、registry；检查失败不改任何东西，错误信息会指出失败项。
- `create` 应用对象后立即返回，集群随后继续构建。想阻塞等就绪加 `--wait`；`--timeout` 默认 `2h`，只限制等待时间。
- 若 `create` 中途停止，**再次运行相同命令**即可，已完成的步骤会跳过。`create` 只用于创建，集群建好后不要再跑。
- ⚠️ **创建后保留 `manifests/` 目录，不要手改**：未设置 `cluster.encryptionProviderConfig` 时，生成的加密密钥只存在这里；不保留就重新渲染会生成新密钥，`manifests/` 里就不再是集群实际使用的密钥。

监控进度：

```bash
ac config use-cluster global
ac adm alpha cluster status --cluster arm-workloadcluster       # 打印四个阶段
ac adm alpha cluster wait-for install-complete --cluster arm-workloadcluster  # 等四个阶段全部就绪
```

**✅ 通过标准**：

- 创建前检查全部通过；
- `status` 中四个阶段全部就绪。

**❌ 不通过**：看 `BaremetalMachine` / `MachineInventory` / `BaremetalCluster` 上的 condition 排查，对照附录 A「创建」阶段各行。

---

## 10. 验证

**在哪执行**：业务集群（节点）、global 集群（池）、外部 LB 管理界面。

```bash
ac config sync
ac config use-cluster arm-workloadcluster
ac get nodes -L kubernetes.io/arch
ac config use-cluster global
ac -n cpaas-system get baremetalmachines.infrastructure.cluster.x-k8s.io
ac -n cpaas-system get machineinventorypools.infrastructure.cluster.x-k8s.io \
  -o custom-columns='NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,TOTAL:.status.total,AVAILABLE:.status.available'
```

外部 LB：在 LB 上核对前端 `10.243.166.55`（`6443`、`11780`）和每个后端。

**✅ 通过标准**：

- 每个节点 `Ready`，`ARCH` 列为 `arm64`；
- 每个 `BaremetalMachine` 报 `Running`；
- 每个 `MachineInventoryPool` 的 `READY=True`；
- 外部 LB：当前每个控制平面节点都在后端里，且每个后端 HTTPS `/healthz` 返回 HTTP 200；
- 节点时间：`timedatectl`、`chronyc tracking` 正常（见 1.5）；
- CP 标签 `kube-ovn/role=master`、Worker 标签 `kube-ovn/role=worker`；
- kube-ovn、CoreDNS、etcd 与系统 Pod 正常；
- Pod-to-Pod / Pod-to-Service / Node-to-Node / API 访问正常；
- 没有 `ImageCatalogMiss`、`OSFamilyUnknown`、Inventory 未就绪、错误网卡或重复 IP。

**❌ 不通过**：对照附录 A「运行」阶段及对应症状。

---

## 附录 A 排障速查

| 阶段 | 症状 | 排查方向 |
|---|---|---|
| 注册 | elemental-operator 起不来，报 `MountVolume.SetUp failed for volume "elemental-ca-cert": references non-existent secret key: ca.crt` | 平台访问地址用的是自有证书、`dex.tls` 里没有 `ca.crt`：按 1.1 在 ModuleInfo `spec.valuesOverride` 里设 `caCertSecretKey: tls.crt` |
| 注册 | SeedImage 无下载地址 | `SeedImageReady` 的 reason 不是 `SeedImageBuildSuccess` 时，先确认仓库里有 `kubeos-iso` 镜像（第 2 步）；超过 `cleanupAfterMinutes` 后 URL 会被清空，按第 4 步重建 |
| 注册 | `kubeos install requires elemental.install.system-uri` | Registration 缺 `install.system-uri`：改好后 apply、重建 ISO、主机用新 ISO 启动 |
| 注册 | 主机停在 `AwaitingTarget` | 等你选系统盘，按第 5 步 annotate；装机中途断电重启后也会回到这里，重新选盘 |
| 注册 | `staleSystemDisks` 中有盘 `action: Blocked` | 该盘有旧系统分区无法安全清除：在控制台清掉，或直接把它选为系统盘（盘上数据全部清除），然后重新选盘 |
| 注册 | rootfs 拉取失败 | 核对 `system-uri`、Live ISO registry 配置、交付包导入方式 |
| 注册 | 反复启动 ISO | 弹出虚拟介质并把 BMC 启动顺序改为 disk-first |
| 注册 | Inventory 未 Ready | 是否仍从 Live ISO 启动、网络可达、时间同步、TPM、SMBIOS/DMI |
| 建池 | Pool 不可用 | 检查 Inventory 名、owner、Ready、OS/arch 标签、`observedNetwork` |
| 创建 | 字段名报错 | 节点组里填了 `replicas` + `machineInventoryPool` 以外的字段，删掉即可 |
| 创建 | CIDR 冲突 | 停止，重新选不与 Global / 其他 Workload / 物理网络冲突的 Pod/Service/Join CIDR（见 0.2 第 2 条） |
| 创建 | `ImageCatalogMiss` | 确认三段式 key `v1.36.4-acp.3_arm64_alaudaos.k.25` 指向 `kubeos-rootfs` 而非 ISO，且 `v1.36.4-acp.3_etcd` 已加；补上后 `BaremetalMachine` 自动继续，不要删 Machine |
| 创建 | `ImageResolved=False / RegistryUnavailable` | global 连不上集群仓库，或仓库不以 HTTPS 应答（本现场是 HTTP，见 0.2 第 1 条） |
| 创建 | `OSFamilyUnknown` | 检查 Inventory 的 `os.baremetal.alauda.io/id` 是否为 `alaudaos.k.25` |
| 运行 | API 不通 | 检查 `10.243.166.55` 的 `6443` 和 `11780` 是否都 TCP 透传到三台 CP，Worker 不进 API LB（见 1.3） |

---

## 附录 B ARM 镜像关系

三类引用不能互换：

| 引用 | 镜像 | 用途 |
|---|---|---|
| `SeedImage.spec.baseImage` | `kubeos-iso` | 构建 Live ISO |
| `MachineRegistration.spec.config.elemental.install.system-uri` | `kubeos-rootfs` | Live ISO 首次写入系统 |
| `elemental-image-catalog` | `kubeos-rootfs` | CAPI reprovision / upgrade |

不要把 ISO 写进 catalog，也不要把 rootfs 写成 SeedImage 的 `baseImage`。ISO 与 rootfs 必须来自**同一 4.5.0 ARM64 交付包**。六台节点全部 ARM64，无需旧项目里 x86/ARM 混布时切换 catalog 的步骤。

---

## 附录 C 与 4.4.1 的差异

本项目是 `baremetal-workloadcluster-arm`（ACP 4.4.1 版）的 4.5.0 升级版。4.5.0 起，裸金属业务集群的创建方式从「手写 CAPI YAML 逐个 apply」改为「`ac` CLI + `install-config.yaml` 渲染」。4.4.1 版手写的 `cp/`、`worker/` 下 11 个 CAPI YAML，在 4.5.0 中不再逐个手写，改由 `ac adm alpha cluster create` 从一份 `install-config.yaml` 自动渲染生成。

| 维度 | 4.4.1（旧项目） | 4.5.0（本项目） |
|---|---|---|
| 创建方式 | 手写 11 个 CAPI YAML 逐个 `kubectl apply` | `ac adm alpha cluster create --dir <dir> --provider baremetal` |
| 集群资源定义 | 手写 `Cluster` / `BaremetalCluster` / `KubeadmControlPlane` / `MachineDeployment` 及各类模板 | 由 `ac` 从 `install-config.yaml` 渲染生成，不再手写 |
| 节点组字段 | 分散在各 CAPI 资源中 | `controlPlane.baremetal.machineInventoryPool` / `computes[].baremetal.machineInventoryPool` |
| Kubernetes 版本 | KCP/MachineDeployment 写死 `v1.35.6-acp.9` | 不写，新集群使用 global 集群的 Kubernetes 版本（4.5.0 为 `v1.36.4-acp.3`） |
| 主机注册 | CP / Worker 各一份 Registration + ISO | 每种 OS + 架构一份 Registration + ISO（本项目 `alaudaos-ku-arm64`），所有业务集群共用；主机角色由它进哪个池决定 |
| OS 镜像名 | `tkestack/kubeos-iso:baremetal` + `tkestack/kubeos-rootfs:baremetal` | `kubeos-iso` + `kubeos-rootfs`（镜像名不变，tag 换为 `alaudaos-45.ku.…-0.aarch64`） |
| 磁盘选择 | Live ISO 手工 `lsblk` + 软链接 `/dev/elemental-install-target` | 主机注册后停在 `AwaitingTarget`，逐台 `annotate install-target-device` 选系统盘 |
| registry 来源 | `Cluster` annotation `cpaas.io/registry-address` 手写 | 从 `cpaas-system/public-registry-credential` 读取，创建后不可改 |
| 节点组其它字段 | 可手写 CPU/内存/网络/磁盘 | 只接受 `replicas` + `baremetal.machineInventoryPool`，其余报错 |
| OS 镜像推送 | — | 只能用 Core Package 的 `packtool image push`，不能用 docker/nerdctl push |

仍沿用不变的约束：`targetPlatform: linux/arm64`；三段式 catalog key 格式 `v<k8s>_<arch>_<os>`；管理 namespace `cpaas-system`；集群名不能叫 `global`，也不能以 `global-` 开头。

---

## 附录 D 版本矩阵

4.4.1 的确定值列在左列作对照。4.5.0 中 **Kubernetes / Kube-OVN / CoreDNS / etcd / OS 镜像 tag / registry / Bare Metal Provider 已现场确认**；OS ID 按官方文档为 `alaudaos.k.25`，以 OS Support Matrix / 交付包为准，不要沿用旧值、不要猜。

> Kubernetes 与 etcd 版本已与官方 Version Mapping 核对一致；Kube-OVN、CoreDNS、Bare Metal Provider 的版本官方文档未列出，✅ 仅表示现场确认值。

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
| 平台 registry | `10.243.166.5:11443` | `10.243.166.36:80`（HTTP） ✅（HTTP 支持待确认，见 0.2） |

---

## 附录 E 安全注意事项

密码、registry 凭据、kubeconfig、私钥、Registration URL、临时令牌不得写入本项目。SSH 公钥可以写入 YAML，私钥不能进入仓库。`cleanupAfterMinutes` 相关的临时下载地址不要提交到 Git。

---

## 附录 F 官方文档索引

ACP 4.5 官方文档（`https://docs.alauda.io/container_platform/4.5/`）：

| 内容 | 链接 |
|---|---|
| 裸金属概览 | https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/bare-metal/overview.html |
| 前提条件 | https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/bare-metal/prerequisites.html |
| 准备 Alauda OS | https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/bare-metal/prepare_os.html |
| 注册主机 | https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/bare-metal/register_hosts.html |
| 创建集群 | https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/bare-metal/create_cluster.html |
| 排障 | https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/bare-metal/troubleshooting.html |
| 裸金属 install-config 参数 | https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/bare-metal/reference/install-config-parameters.html |
| install-config 公共字段 | https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/reference.html |
| 通信矩阵（网络放通、外部 LB 要求） | https://docs.alauda.io/container_platform/4.5/install/prepare/communication_matrix.html |
| Alauda OS Support Matrix | https://docs.alauda.io/container_platform/4.5/overview/alauda_os_support_matrix.html |
