# ARM64 裸金属业务集群安装（ACP 4.5.0）

在 ACP 4.5.0 上用 `ac` + `install-config.yaml` 创建一套全 ARM64 的裸金属业务集群，主机系统为 Alauda OS KU。

## 先选场景

| 场景 | 用哪个 install-config | 要建的池 | 以后加 Worker |
|---|---|---|---|
| **A. 3 Master + 3 Worker 一起装** | `08-cluster-masters-workers/` | `07-cp-pool.yaml` + `07-worker-pool.yaml` | 往 Worker 池加主机 + 改 replicas，见 `../workers/README.md` |
| **B. 只装 3 Master** | `08-cluster-masters-only/` | 只要 `07-cp-pool.yaml` | 新建一个 Worker 组，见 `../workers/README.md` |

- 先装 Master、以后再加 Worker：按场景 B 装。集群建好后**不要**改 `install-config.yaml` 再 `create`，加 Worker 走 `../workers/`。
- 控制平面必须是 3 台（或更多的奇数台）。官方允许 1 台，但 1 台的集群**不能升级**。

官方文档：https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/bare-metal/overview.html

## 文件

```text
install/
├── README.md                              # 本文件
├── 03-image-catalog.yaml                  # 第 3 步：image catalog 补丁
├── 04-registration-seedimage.yaml         # 第 4 步：主机注册配置 + ISO
├── 07-cp-pool.yaml                        # 第 7 步：Master 主机池
├── 07-worker-pool.yaml                    # 第 7 步：Worker 主机池（只有场景 A）
├── 08-cluster-masters-only/               # 第 8、9 步，场景 B：只有 3 个 Master
│   └── install-config.yaml
└── 08-cluster-masters-workers/            # 第 8、9 步，场景 A：3 Master + 3 Worker
    └── install-config.yaml
```

文件名前面的数字就是下面的步骤号。两个 `08-` 目录二选一，`ac` 会在选中的目录里生成 `manifests/` 和 `logs/`。

## 要改的文件和参数

| 文件 | 参数 | 现在的值 | 说明 |
|---|---|---|---|
| `03-image-catalog.yaml` | 两个 key 和值 | 4.5.0 + KU arm64 的值 | 已按 4.5.0 填好，一般不改 |
| `04-registration-seedimage.yaml` | `system-uri` | `10.243.166.153/tkestack/kubeos-rootfs:<tag>` | 仓库地址 + rootfs 镜像，tag 与第 2 步推送的一致 |
| | `SeedImage.spec.baseImage` | `10.243.166.153/tkestack/kubeos-iso:<tag>` | 仓库地址 + ISO 镜像，与 `system-uri` 同一个 tag |
| | `cloud-config` 里的 `location` | `10.243.166.153` | 现场补丁：Live ISO 拉 rootfs 时不校验仓库证书（自签），仓库地址变了才改 |
| `07-cp-pool.yaml` | `machineInventories[].name` | `<CP_INVENTORY_1/2/3>` | **第 6 步后填**，Inventory 的准确名字 |
| | `machineInventories[].hostname` | `arm-workloadcluster-cp01/02/03` | 节点名，可改 |
| `07-worker-pool.yaml`（场景 A） | `machineInventories[].name` | `<WORKER_INVENTORY_1/2/3>` | **第 6 步后填** |
| | `machineInventories[].hostname` | `arm-workloadcluster-worker01/02/03` | 节点名，可改 |
| `08-cluster-*/install-config.yaml` | `cluster.sshKeys` | `<SSH_AUTHORIZED_KEY>` | 节点 `boot` 用户的 SSH 公钥 |
| | `cluster.ntpServers` | `10.243.132.38` | 现场 NTP 服务器；换环境改成新的地址，没有就写 `ntpServers: []`（时间只能靠 BIOS 和第 10 步手动配） |
| | `cluster.network.podCIDR` / `serviceCIDR` / `kubeOVN.joinCIDR` | `100.150.0.0/16` / `100.151.0.0/16` / `100.64.0.0/16` | 三者不能重叠，也不能和 global、其他集群、主机网络重叠 |
| | `cluster.network.loadBalancer.address` / `port` | `10.243.166.153` / `6443` | 外部 LB 的 VIP |
| | `controlPlane.replicas` | `3` | 不超过 CP 池里的主机数 |
| | `computes[].replicas`（只有场景 A） | `3` | 不超过 Worker 池里的主机数 |

**集群名** `arm-workloadcluster` 出现在多处，改名要一起改：`install-config.yaml` 的 `cluster.clusterName`、池文件的 `spec.clusterName` 和 `metadata.name`（`install-config.yaml` 里引用的池名要和池文件一致）、`../workers/` 和 `../upgrade/` 里的命令和 YAML。

apply 之前检查没有漏填的占位符（在 `install/` 下执行，应无输出）：

```bash
grep -RnE '<[A-Z0-9_]+>' <集群目录> 03-*.yaml 04-*.yaml 07-cp-pool.yaml   # <集群目录> 见第 8 步
grep -nE '<[A-Z0-9_]+>' 07-worker-pool.yaml     # 只有场景 A
```

## 步骤

### 1. 准备环境

- **外部 LB**：VIP `10.243.166.153` 把 `6443` 和 `11780` 两个端口四层 TCP 透传到 3 台控制平面节点，健康检查用 `https://<节点 IP>:6443/healthz`。
- **网络放通**：主机 → 平台访问地址 443；主机和 global → 仓库 `10.243.166.153:443`；节点 → VIP 6443；global → VIP 6443、11780；DNS 53；主机和 global → NTP `10.243.132.38` UDP 123。
- **主机**：UEFI 启动、有 SMBIOS；在 BIOS/BMC 里把时间设准（误差 ≤ 10 秒）；清掉系统盘上的旧系统。
- **登录**：在执行命令的机器上用平台管理员登录。

```bash
ac login https://<platform-address> --name <session-name>
ac config use-cluster global
```

- **集群插件**：global 用 `setup.sh` 装的（不是 `ac` 在裸金属上装的），要自己装两个插件：**Alauda Container Platform Cluster Bootstrap Provider**、**Alauda Container Platform Infrastructure Provider for Bare Metal**。先查有没有装：

```bash
ac get moduleinfo -l 'cpaas.io/module-name in (cluster-api-provider-kubeadm,cluster-api-provider-baremetal)' \
  -o custom-columns='MODULE:.metadata.labels.cpaas\.io/module-name,VERSION:.status.version,PHASE:.status.phase'
```

两个都是 `Running` 就跳过。没有的话，从 Customer Portal 的 ACP Common Aligned Extensions 下载这两个包，推到平台，再在 Web 控制台 **Marketplace → Cluster Plugins** 里给 global 安装：

```bash
read -rsp 'Platform password: ' PLATFORM_PASSWORD; echo
read -rsp 'Registry password: ' REGISTRY_PASSWORD; echo
violet push <packages-dir> \
  --platform-address "https://<platform-address>" \
  --platform-username "<platform-username>" --platform-password "${PLATFORM_PASSWORD}" \
  --dest-repo "10.243.166.153" \
  --username "<registry-username>" --password "${REGISTRY_PASSWORD}"
unset PLATFORM_PASSWORD REGISTRY_PASSWORD
```

装好后 `elemental-operator` 要起来：

```bash
ac -n cpaas-system get pods | grep -E 'elemental|baremetal'
```

`elemental-operator` 起不来、日志报 `references non-existent secret key: ca.crt`：平台访问地址用的是自己的证书，按官方文档 [Prerequisites → Platform Certificate](https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/bare-metal/prerequisites.html) 给插件的 ModuleInfo 加 `elemental.tls.caCertSecretKey: tls.crt`。

### 2. 推送 OS 镜像

在一台 Linux 机器上，ACP 4.5.0 Core Package 解压后的 `installer/` 目录下执行。`<host-arch>` 是这台机器的架构（`amd64` 或 `arm64`）：

```bash
read -rsp 'Registry password: ' REGISTRY_PASSWORD; echo
for repo in kubeos-iso kubeos-rootfs; do
  res/<host-arch>/packtool image push <OS 归档.tar> \
    "10.243.166.153/tkestack/${repo}:alaudaos-45.ku.202611121351-0.aarch64" \
    --ref "${repo}:alaudaos-45.ku.202611121351-0.aarch64" \
    -u "<registry-username>" -p "${REGISTRY_PASSWORD}"
  curl -sSk -u "<registry-username>:${REGISTRY_PASSWORD}" \
    "https://10.243.166.153/v2/tkestack/${repo}/tags/list"; echo
done
unset REGISTRY_PASSWORD
```

只能用 `packtool` 推，不能用 `docker push` / `nerdctl push`。

### 3. 添加 image catalog key

```bash
ac -n cpaas-system patch configmap elemental-image-catalog --type merge --patch-file 03-image-catalog.yaml
ac -n cpaas-system get configmap elemental-image-catalog -o yaml
```

### 4. 创建主机注册配置并构建 ISO

```bash
ac apply -f 04-registration-seedimage.yaml
ac -n cpaas-system wait --for=condition=SeedImageReady=True seedimage/alaudaos-ku-arm64-iso --timeout=30m
ac -n cpaas-system get seedimage alaudaos-ku-arm64-iso \
  -o jsonpath='{.status.conditions[?(@.type=="SeedImageReady")].reason}{"\n"}{.status.downloadURL}{"\n"}{.status.checksumURL}{"\n"}'
```

第一行是 `SeedImageBuildSuccess`、后两行不为空，再下载 ISO 并比对哈希：

```bash
curl -sSk <checksum-url> | awk '{print $1}'
sha256sum <saved-iso-file> | awk '{print $1}'
```

下载地址 120 分钟后失效，失效后删掉 SeedImage 重新 apply：

```bash
ac -n cpaas-system delete seedimage alaudaos-ku-arm64-iso
ac apply -f 04-registration-seedimage.yaml
```

### 5. 启动主机并选系统盘

把 ISO 挂到每台主机，从光驱启动。主机会自动注册，然后停下来等你选盘。

Live ISO 拿不到 DHCP 地址时，在主机控制台配静态地址。控制台登录 Live ISO 的账号是 `root`，密码 `elemental`（只用于 Live ISO；装好后的系统用 `boot` 用户和 SSH 公钥登录）：

```bash
nmcli connection show                    # 看网卡连接名，默认是 "Wired connection 1"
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
```

输出示例（四列：磁盘 ID、能否当系统盘、设备路径、字节数）：

```text
serial:virtio:89411a87-d49c-41c9-9    true    /dev/vda    214748364800
```

`<disk-id>` 填第一列，整串照抄（含 `serial:` 前缀；virtio 盘的序列号只有 20 个字符，看着像截断是正常的；物理机上常见的是 `wwn:…`、`nvme-eui:…`）。例如（尖括号里的换成自己主机的值，执行时**去掉尖括号**）：

```bash
ac -n cpaas-system annotate machineinventories.elemental.cattle.io <alaudaos-ku-arm64-21d72441-bba3-4de9-893c-5470039a5d70> \
  baremetal.alauda.io/install-target-device=<serial:virtio:89411a87-d49c-41c9-9>
```

### 6. 记下 Inventory 名，填进池文件

等每台主机 `READY=True`、`PHASE=Installed`：

```bash
ac -n cpaas-system get machineinventories.elemental.cattle.io \
  -o custom-columns='NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,PHASE:.status.install.phase,ARCH:.metadata.labels.os\.baremetal\.alauda\.io/arch,OS:.metadata.labels.os\.baremetal\.alauda\.io/id,POOL:.metadata.annotations.baremetal\.alauda\.io/pool'
```

把 `NAME` 填进 `07-cp-pool.yaml`，场景 A 还要填 `07-worker-pool.yaml`。`global-` 开头的是 global 的主机，不要放进来。

### 7. 创建主机池

```bash
ac apply -f 07-cp-pool.yaml                  # 场景 A、B 都要
ac apply -f 07-worker-pool.yaml              # 只有场景 A
ac -n cpaas-system get machineinventorypools.infrastructure.cluster.x-k8s.io \
  -o custom-columns='NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,TOTAL:.status.total,AVAILABLE:.status.available'
```

### 8. 渲染并核对

按上面的参数表填好所选场景的 `install-config.yaml`，在 `install/` 下执行（`<集群目录>`：场景 B 是 `08-cluster-masters-only`，场景 A 是 `08-cluster-masters-workers`）：

```bash
ac adm alpha cluster manifests --dir <集群目录> --provider baremetal
```

### 9. 创建集群

```bash
ac adm alpha cluster create --dir <集群目录> --provider baremetal     # 询问是否复用 manifests 时答 n
ac adm alpha cluster status --cluster arm-workloadcluster
ac adm alpha cluster wait-for install-complete --cluster arm-workloadcluster
```

创建后保留 `<集群目录>/manifests/` 目录，不要手改：加密密钥只存在这里。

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

**时间同步**：所有节点和 global 都要跟 NTP `10.243.132.38` 同步，节点之间时间差太大可能让 token、证书校验失败（`Unauthorized`），升级时 Helm 任务也会因此失败。在执行机上检查：

```bash
for h in <node-ip-1> <node-ip-2> <node-ip-3>; do
  echo "== $h"; ssh boot@$h "date -u +%FT%T; chronyc tracking | grep -E 'Reference ID|System time'"
done
```

每台的 `Reference ID` 都是 `0AF38426 (10.243.132.38)`、`System time` 在毫秒级，就是同步好的。

没有同步的节点（例如安装时写了 `ntpServers: []`），**一台一台**手动配；控制平面每次只做一台，做完确认节点 `Ready`（`ac config use-cluster arm-workloadcluster && ac get nodes`）再做下一台：

```bash
ssh boot@<node-ip>
sudo mkdir -p /etc/chrony.d
echo 'server 10.243.132.38 iburst' | sudo tee /etc/chrony.d/ntp-servers.conf
sudo systemctl restart chronyd
sleep 15
chronyc -n sources                 # 10.243.132.38 那一行是 ^* 或 ^+、Reach 不是 0；^? 且 Reach 0 表示 UDP 123 不通
sudo chronyc makestep              # 立即把时间跳到准确值
chronyc tracking | grep -E 'Reference ID|System time'
sudo hwclock --systohc --utc       # 写进硬件时钟，主机重装后开机时间才准
```

global 不是 Alauda OS，配置写进 `/etc/chrony.conf`，其余命令相同：

```bash
grep -q '^server 10.243.132.38' /etc/chrony.conf || echo 'server 10.243.132.38 iburst' | sudo tee -a /etc/chrony.conf
sudo systemctl restart chronyd
```

手动加的配置不在集群的 `KubeadmControlPlane` 里，主机重装（比如升级）后可能丢失，升级后按这一步再查一次。

装好之后：加 Worker 或扩缩容见 `../workers/README.md`；升级见 `../upgrade/README.md`。

`BaremetalMachine` 停在 `ImageCatalogMiss` 时，补上第 3 步的 key 就会自动继续，不要删 Machine。
