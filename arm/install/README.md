# ARM64 裸金属业务集群安装（ACP 4.5.0）

在 ACP 4.5.0 上用 `ac` + `install-config.yaml` 创建一套全 ARM64 的裸金属业务集群，主机系统为 Alauda OS KU。

## 先选场景

| 场景 | 用哪个 install-config | 要建的池 | 以后加 Worker |
|---|---|---|---|
| **A. 3 Master + 3 Worker 一起装** | `cluster/cp-worker/` | `03-cp-pool.yaml` + `04-worker-pool.yaml` | 往 Worker 池加主机 + 改 replicas，见 `../nodes/README.md` |
| **B. 只装 3 Master** | `cluster/cp-only/` | 只要 `03-cp-pool.yaml` | 新建一个 Worker 组，见 `../nodes/README.md` |

- 先装 Master、以后再加 Worker：按场景 B 装。集群建好后**不要**改 `install-config.yaml` 再 `create`，加 Worker 走 `../nodes/`。
- 控制平面必须是 3 台（或更多的奇数台）。官方允许 1 台，但 1 台的集群**不能升级**。

官方文档：https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/bare-metal/overview.html

## 文件

```text
install/
├── README.md                              # 本文件：改哪些参数、按什么顺序执行
├── pre-stage/                             # ac 不管的资源，按编号顺序手动执行
│   ├── 01-image-catalog.yaml              # 第 3 步：image catalog 补丁
│   ├── 02-registration-seedimage.yaml     # 第 4 步：主机注册配置 + ISO
│   ├── 03-cp-pool.yaml                    # 第 7 步：控制平面主机池
│   └── 04-worker-pool.yaml                # 第 7 步：Worker 主机池（只有场景 A）
└── cluster/                               # 第 8、9 步：ac 渲染并创建集群，二选一
    ├── cp-only/install-config.yaml        # 场景 B：只有 3 个 Master
    └── cp-worker/install-config.yaml      # 场景 A：3 Master + 3 Worker
```

## 要改的文件和参数

| 文件 | 参数 | 现在的值 | 说明 |
|---|---|---|---|
| `pre-stage/01-image-catalog.yaml` | 两个 key 和值 | 4.5.0 + KU arm64 的值 | 已按 4.5.0 填好，一般不改 |
| `pre-stage/02-registration-seedimage.yaml` | `system-uri` | `10.243.166.36/tkestack/kubeos-rootfs:<tag>` | 仓库地址 + rootfs 镜像，tag 与第 2 步推送的一致 |
| | `SeedImage.spec.baseImage` | `10.243.166.36/tkestack/kubeos-iso:<tag>` | 仓库地址 + ISO 镜像，与 `system-uri` 同一个 tag |
| | `cloud-config` 里的 `location` | `10.243.166.36` | 现场 HTTP 仓库补丁，仓库地址变了才改 |
| `pre-stage/03-cp-pool.yaml` | `machineInventories[].name` | `<CP_INVENTORY_1/2/3>` | **第 6 步后填**，Inventory 的准确名字 |
| | `machineInventories[].hostname` | `arm-workloadcluster-cp01/02/03` | 节点名，可改 |
| `pre-stage/04-worker-pool.yaml`（场景 A） | `machineInventories[].name` | `<WORKER_INVENTORY_1/2/3>` | **第 6 步后填** |
| | `machineInventories[].hostname` | `arm-workloadcluster-worker01/02/03` | 节点名，可改 |
| `cluster/<场景>/install-config.yaml` | `cluster.sshKeys` | `<SSH_AUTHORIZED_KEY>` | 节点 `boot` 用户的 SSH 公钥 |
| | `cluster.ntpServers` | `<NTP_SERVER>` | 现场 NTP 服务器 |
| | `cluster.network.podCIDR` / `serviceCIDR` / `kubeOVN.joinCIDR` | `100.150.0.0/16` / `100.151.0.0/16` / `100.64.0.0/16` | 三者不能重叠，也不能和 global、其他集群、主机网络重叠 |
| | `cluster.network.loadBalancer.address` / `port` | `10.243.166.55` / `6443` | 外部 LB 的 VIP |
| | `controlPlane.replicas` | `3` | 不超过 CP 池里的主机数 |
| | `computes[].replicas`（只有 cp-worker） | `3` | 不超过 Worker 池里的主机数 |

**集群名** `arm-workloadcluster` 出现在多处，改名要一起改：`install-config.yaml` 的 `cluster.clusterName`、池文件的 `spec.clusterName` 和 `metadata.name`（`install-config.yaml` 里引用的池名要和池文件一致）、`../nodes/` 和 `../upgrade/` 里的命令和 YAML。

apply 之前检查没有漏填的占位符（在 `install/` 下执行，应无输出）：

```bash
grep -RnE '<[A-Z0-9_]+>' cluster/<场景> pre-stage/01* pre-stage/02* pre-stage/03*
grep -nE '<[A-Z0-9_]+>' pre-stage/04-worker-pool.yaml     # 只有场景 A
```

## 步骤

### 1. 准备环境

- **外部 LB**：VIP `10.243.166.55` 把 `6443` 和 `11780` 两个端口四层 TCP 透传到 3 台控制平面节点，健康检查用 `https://<节点 IP>:6443/healthz`。
- **网络放通**：主机 → 平台访问地址 443；主机 → 仓库 `10.243.166.36:80`；节点 → VIP 6443；global → VIP 6443、11780；DNS 53；NTP 123。
- **主机**：UEFI 启动、有 SMBIOS；在 BIOS/BMC 里把时间设准（误差 ≤ 10 秒）；清掉系统盘上的旧系统。
- **登录**：在执行命令的机器上用平台管理员登录。

```bash
ac login https://<platform-address> --name <session-name>
ac config use-cluster global
```

### 2. 推送 OS 镜像

在一台 Linux 机器上，ACP 4.5.0 Core Package 解压后的 `installer/` 目录下执行。`<host-arch>` 是这台机器的架构（`amd64` 或 `arm64`）：

```bash
read -rsp 'Registry password: ' REGISTRY_PASSWORD; echo
for repo in kubeos-iso kubeos-rootfs; do
  res/<host-arch>/packtool image push <OS 归档.tar> \
    "10.243.166.36/tkestack/${repo}:alaudaos-45.ku.202611121351-0.aarch64" \
    --ref "${repo}:alaudaos-45.ku.202611121351-0.aarch64" \
    -u "<registry-username>" -p "${REGISTRY_PASSWORD}"
  curl -sS -u "<registry-username>:${REGISTRY_PASSWORD}" \
    "http://10.243.166.36/v2/tkestack/${repo}/tags/list"; echo
done
unset REGISTRY_PASSWORD
```

只能用 `packtool` 推，不能用 `docker push` / `nerdctl push`。

### 3. 添加 image catalog key

```bash
ac -n cpaas-system patch configmap elemental-image-catalog --type merge --patch-file pre-stage/01-image-catalog.yaml
ac -n cpaas-system get configmap elemental-image-catalog -o yaml
```

### 4. 创建主机注册配置并构建 ISO

```bash
ac apply -f pre-stage/02-registration-seedimage.yaml
ac -n cpaas-system wait --for=condition=SeedImageReady=True seedimage/alaudaos-ku-arm64-iso --timeout=30m
ac -n cpaas-system get seedimage alaudaos-ku-arm64-iso \
  -o jsonpath='{.status.downloadURL}{"\n"}{.status.checksumURL}{"\n"}'
```

下载 ISO 并比对哈希：

```bash
curl -sSk <checksum-url> | awk '{print $1}'
sha256sum <saved-iso-file> | awk '{print $1}'
```

下载地址 120 分钟后失效，失效后删掉 SeedImage 重新 apply：

```bash
ac -n cpaas-system delete seedimage alaudaos-ku-arm64-iso
ac apply -f pre-stage/02-registration-seedimage.yaml
```

### 5. 启动主机并选系统盘

把 ISO 挂到每台主机，从光驱启动。主机会自动注册，然后停下来等你选盘。

Live ISO 拿不到 DHCP 地址时，在主机控制台配静态地址：

```bash
nmcli connection modify "Wired connection 1" ipv4.method manual \
  ipv4.addresses <host-ip>/<prefix-length> ipv4.gateway <gateway-ip> ipv4.dns <dns-ip> ipv4.ignore-auto-dns yes
nmcli connection up "Wired connection 1"
```

在 global 上列出主机，按 IP 对应到物理机：

```bash
ac -n cpaas-system get machineinventories.elemental.cattle.io \
  -o custom-columns='NAME:.metadata.name,PHASE:.status.install.phase,IP:.metadata.labels.elemental\.cattle\.io/registration-ip'
```

每台主机列出候选磁盘，用磁盘 **ID** 选系统盘（每台都要选，选了不能改）：

```bash
ac -n cpaas-system get machineinventories.elemental.cattle.io <inventory-name> \
  -o jsonpath='{range .status.install.candidates[*]}{.id}{"\t"}{.eligible}{"\t"}{.path}{"\t"}{.sizeBytes}{"\n"}{end}'

ac -n cpaas-system annotate machineinventories.elemental.cattle.io <inventory-name> \
  baremetal.alauda.io/install-target-device=<disk-id>
```

### 6. 记下 Inventory 名，填进池文件

等每台主机 `READY=True`、`PHASE=Installed`：

```bash
ac -n cpaas-system get machineinventories.elemental.cattle.io \
  -o custom-columns='NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,PHASE:.status.install.phase,ARCH:.metadata.labels.os\.baremetal\.alauda\.io/arch,OS:.metadata.labels.os\.baremetal\.alauda\.io/id,POOL:.metadata.annotations.baremetal\.alauda\.io/pool'
```

把 `NAME` 填进 `pre-stage/03-cp-pool.yaml`，场景 A 还要填 `pre-stage/04-worker-pool.yaml`。`global-` 开头的是 global 的主机，不要放进来。

### 7. 创建主机池

```bash
ac apply -f pre-stage/03-cp-pool.yaml                  # 场景 A、B 都要
ac apply -f pre-stage/04-worker-pool.yaml              # 只有场景 A
ac -n cpaas-system get machineinventorypools.infrastructure.cluster.x-k8s.io \
  -o custom-columns='NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,TOTAL:.status.total,AVAILABLE:.status.available'
```

### 8. 渲染并核对

按上面的参数表填好所选场景的 `install-config.yaml`，在 `install/` 下执行（`<场景>` 是 `cp-only` 或 `cp-worker`）：

```bash
ac adm alpha cluster manifests --dir cluster/<场景> --provider baremetal
```

### 9. 创建集群

```bash
ac adm alpha cluster create --dir cluster/<场景> --provider baremetal     # 询问是否复用 manifests 时答 n
ac adm alpha cluster status --cluster arm-workloadcluster
ac adm alpha cluster wait-for install-complete --cluster arm-workloadcluster
```

创建后保留 `cluster/<场景>/manifests/` 目录，不要手改：加密密钥只存在这里。

### 10. 验证

```bash
ac config sync
ac config use-cluster arm-workloadcluster
ac get nodes -L kubernetes.io/arch
ac config use-cluster global
ac -n cpaas-system get baremetalmachines.infrastructure.cluster.x-k8s.io
ac -n cpaas-system get machineinventorypools.infrastructure.cluster.x-k8s.io \
  -o custom-columns='NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,TOTAL:.status.total,AVAILABLE:.status.available'
```

节点都是 `Ready`、架构 `arm64`（场景 B 只有 3 个节点），`BaremetalMachine` 都是 `Running`，池都是 `READY=True`。

装好之后：加 Worker 或扩缩容见 `../nodes/README.md`；升级见 `../upgrade/README.md`。

`BaremetalMachine` 停在 `ImageCatalogMiss` 时，补上第 3 步的 key 就会自动继续，不要删 Machine。
