# Rocky Linux 9.8 通过 kubeadm 部署 Kubernetes 集群

> **集群版本**: Kubernetes v1.28.15（kubeadm 方式） | **OS**: Rocky Linux 9.8 | **运行时**: containerd（SystemdCgroup）

---

## 1. 环境准备

准备三台 Rocky Linux 9.8 机器，三台机器之间能相互通信，且能访问互联网（下载镜像和安装包）。

| 主机名 | IP | 规格 | 系统 |
|--------|-----|------|------|
| k8s-master | 192.168.56.10 | 2C4G | Rocky Linux 9.8 |
| k8s-worker1 | 192.168.56.11 | 2C2G | Rocky Linux 9.8 |
| k8s-worker2 | 192.168.56.12 | 2C2G | Rocky Linux 9.8 |

> **建议**：先按上表设置主机名，并在所有节点的 `/etc/hosts` 中加入三台机器的解析，避免 kubeadm 因主机名解析失败。

```bash
hostnamectl set-hostname k8s-master    # worker1/worker2 分别改为 k8s-worker1 / k8s-worker2
cat >>/etc/hosts <<EOF
192.168.56.10 k8s-master
192.168.56.11 k8s-worker1
192.168.56.12 k8s-worker2
EOF
```

> **注意**: IP 为示例地址，按实际环境修改。若使用云服务器，请确保安全组放行三台机器之间的通信端口（参考 https://kubernetes.io/docs/reference/ports-and-protocols/）。

---

## 2. 所有节点：安装 containerd、kubeadm、kubelet、kubectl

以下命令在所有节点上执行。可以直接把脚本保存为 `install-rocky.sh` 后执行，也可以逐段复制执行。

> 以下命令以 root 用户执行（或自行在命令前加 `sudo`）。

**install-rocky.sh**（对应原文档 install-cn.sh，已转换为 Rocky 命令）:

```bash
#!/bin/bash
set -e

echo "[TASK 0] 设置时区与时间同步（Ubuntu 用 ntpdate，Rocky 用 chrony）"
timedatectl set-timezone Asia/Shanghai
dnf install -y chrony
systemctl enable --now chronyd
chronyc makestep || true

echo "[TASK 1] 安装常用工具"
dnf install -y vim jq iputils net-tools

echo "[TASK 2] 关闭 swap"
sed -i '/swap/d' /etc/fstab
swapoff -a

echo "[TASK 3] 关闭防火墙（Ubuntu 用 ufw，Rocky 用 firewalld）"
systemctl disable --now firewalld

echo "[TASK 4] 加载内核模块"
cat >>/etc/modules-load.d/containerd.conf <<EOF
overlay
br_netfilter
EOF
modprobe overlay
modprobe br_netfilter

echo "[TASK 5] 内核参数"
cat >>/etc/sysctl.d/kubernetes.conf <<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables  = 1
net.ipv4.ip_forward                 = 1
EOF
sysctl --system

echo "[TASK 6] SELinux 置为 permissive（Rocky 特有，Ubuntu 无需此步）"
setenforce 0
sed -i 's/^SELINUX=.*/SELINUX=permissive/' /etc/selinux/config

echo "[TASK 7] 安装 containerd（对应 Ubuntu 的 docker apt 仓库，这里用 docker-ce yum 仓库）"
dnf install -y dnf-plugins-core
dnf config-manager --add-repo https://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
sed -i 's+https://download.docker.com+https://mirrors.aliyun.com/docker-ce+' /etc/yum.repos.d/docker-ce.repo
dnf install -y containerd.io

containerd config default >/etc/containerd/config.toml
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sed -i 's#registry.k8s.io/pause:3.6#registry.aliyuncs.com/google_containers/pause:3.9#g' /etc/containerd/config.toml
systemctl restart containerd
systemctl enable containerd

echo "[TASK 8] 添加 kubernetes yum 仓库（v1.28 使用清华 TUNA 镜像）"
cat >/etc/yum.repos.d/kubernetes.repo <<EOF
[kubernetes]
name=Kubernetes
baseurl=https://mirrors.tuna.tsinghua.edu.cn/kubernetes/core:/stable:/v1.28/rpm/
enabled=1
gpgcheck=1
gpgkey=https://mirrors.tuna.tsinghua.edu.cn/kubernetes/core:/stable:/v1.28/rpm/repodata/repomd.xml.key
EOF
dnf makecache
```

> **说明**:
> - Rocky 9 默认自带 firewalld 和 SELinux，必须关闭/放行（TASK 3、TASK 6）；
> - 清华 TUNA 镜像同步自官方 pkgs.k8s.io，包含 v1.28 的 kubeadm/kubelet/kubectl 及依赖（kubernetes-cni），国内下载速度快；
> - baseurl 用顶层地址即可，**不需要**加 `x86_64/` 子目录：RPM 文件在 `x86_64/` 下，但仓库元数据在顶层 `repodata/`，dnf 会自动解析架构。

脚本执行完成后，在 master 节点上查看可用版本：

```bash
dnf list kubeadm --showduplicates | grep 1.28
```

当前文档使用 v1.28 的最新补丁版本 `1.28.15`。在所有节点上安装，确保三台机器版本一致：

```bash
dnf install -y kubeadm-1.28.15 kubelet-1.28.15 kubectl-1.28.15
```

> 安装命令中的版本号以 `dnf list kubeadm --showduplicates` 查到的实际版本为准。TUNA 镜像的 RPM 包版本号与 Ubuntu apt 源的格式不同（apt 版本带 `-00` 后缀），不要照抄 apt 写法。

检查安装结果：

```bash
kubeadm version
kubelet --version
kubectl version --client
```

![kubeadm / kubelet / kubectl 版本检查输出示例](images/versions-check.png)

> **版本说明**: 本文按 v1.28 最新补丁（1.28.15，2024 年 10 月发布，也是 1.28 系列的最终版本）编写。1.28 已停止维护，仅建议学习环境使用。

---

## 3. 初始化 master 节点

> 以下操作都在 master 节点上进行。

可以先拉取集群所需镜像（可做可不做）：

```bash
kubeadm config images pull --image-repository=registry.aliyuncs.com/google_containers
```

成功会看到类似输出：

```text
[config/images] Pulled registry.aliyuncs.com/google_containers/kube-apiserver:v1.28.15
[config/images] Pulled registry.aliyuncs.com/google_containers/kube-controller-manager:v1.28.15
[config/images] Pulled registry.aliyuncs.com/google_containers/kube-scheduler:v1.28.15
[config/images] Pulled registry.aliyuncs.com/google_containers/kube-proxy:v1.28.15
...（etcd、coredns、pause 等组件版本以实际输出为准）
```

![kubeadm config images pull 输出示例](images/kubeadm-images-pull.png)

初始化 kubeadm：

- `--apiserver-advertise-address`: 本机用于和其他节点通信的 IP；
- `--pod-network-cidr`: Pod 网络地址空间。

```bash
kubeadm init \
  --image-repository registry.aliyuncs.com/google_containers \
  --apiserver-advertise-address=192.168.56.10 \
  --pod-network-cidr=10.244.0.0/16
```

![kubeadm init 初始化 master 节点输出示例](images/kubeadm-init-output.png)

**方式二：配置文件初始化（可选）**

也可以把 init 参数写进 `kubeadm-config.yaml`，用 `--config` 方式初始化，效果与方式一相同。在 master 节点当前目录直接生成：

```bash
cat > kubeadm-config.yaml <<EOF
apiVersion: kubeadm.k8s.io/v1beta3
kind: InitConfiguration
localAPIEndpoint:
  advertiseAddress: 192.168.56.10
---
apiVersion: kubeadm.k8s.io/v1beta3
kind: ClusterConfiguration
kubernetesVersion: v1.28.15
imageRepository: registry.aliyuncs.com/google_containers
networking:
  podSubnet: 10.244.0.0/16
EOF
```

> 也可以手动用 `vi kubeadm-config.yaml` 创建，内容与上面一致即可。注意 `apiVersion` 必须是 `kubeadm.k8s.io/v1beta3`（kubeadm 1.28 的默认格式）。

也可以让 kubeadm 自己生成模板，再改少量字段：

```bash
kubeadm config print init-defaults > kubeadm-config.yaml
```

> 生成后只需修改：`localAPIEndpoint.advertiseAddress`（master IP）、`kubernetesVersion`、`imageRepository`（改为阿里云镜像仓库）、`networking.podSubnet`（10.244.0.0/16）。模板里的其他默认项（bootstrapTokens、etcd 等）保持默认即可。

> **证书有效期说明**：kubeadm 1.28 使用 v1beta3 配置格式，**不支持**自定义证书有效期（`certificateValidityPeriod` / `caCertificateValidityPeriod` 字段是 kubeadm 1.31+ 的 v1beta4 才提供的）。1.28 生成的证书保持默认：组件证书 1 年、根 CA 10 年。如果必须自定义证书有效期，需要改用 kubeadm 1.31 以上版本。

然后初始化：

```bash
kubeadm init --config kubeadm-config.yaml
```

> `kubernetesVersion` 以 `kubeadm version` 实际输出为准；`advertiseAddress`、`podSubnet` 与命令行方式的 `--apiserver-advertise-address`、`--pod-network-cidr` 一一对应。

> 如果 init 中途失败需要重来，先执行 `kubeadm reset -f` 清理，再重新 init。

> 最后一段输出（`kubeadm join ... --token ... --discovery-token-ca-cert-hash ...`）要保存好，后面添加 worker 节点要用。

**配置 .kube**:

```bash
mkdir -p $HOME/.kube
cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
chown $(id -u):$(id -g) $HOME/.kube/config
```

> 如果是 root 用户，也可以直接 `export KUBECONFIG=/etc/kubernetes/admin.conf`。

检查状态：

```bash
kubectl get nodes
kubectl get pods -A
```

此时两个 coredns Pod 是 `Pending` 状态（还没部署 Pod 网络），属于正常现象：

```text
NAMESPACE     NAME                                 READY   STATUS    RESTARTS   AGE
kube-system   coredns-66f779496c-dgpt2             0/1     Pending   0          16m
kube-system   coredns-66f779496c-jfdq2             0/1     Pending   0          16m
kube-system   etcd-k8s-master                      1/1     Running   0          16m
kube-system   kube-apiserver-k8s-master            1/1     Running   0          16m
kube-system   kube-controller-manager-k8s-master   1/1     Running   0          16m
kube-system   kube-proxy-kqbhl                     1/1     Running   0          16m
kube-system   kube-scheduler-k8s-master            1/1     Running   0          16m
```

**Bash 自动补全**:

```bash
source <(kubectl completion bash)
echo "source <(kubectl completion bash)" >> ~/.bashrc
```

---

## 4. 部署 Pod 网络方案（flannel）

这里选择 overlay 方案 flannel。下载 manifest：

```bash
curl -LO https://raw.githubusercontent.com/flannel-io/flannel/v0.24.2/Documentation/kube-flannel.yml
```

国内网络无法直连 GitHub 时，可用代理镜像下载（内容相同）：

```bash
curl -LO https://v4.gh-proxy.org/https://raw.githubusercontent.com/flannel-io/flannel/v0.24.2/Documentation/kube-flannel.yml
```

确保 `net-conf.json` 中的 Network 是 `--pod-network-cidr` 配置的 `10.244.0.0/16`：

```yaml
net-conf.json: |
  {
    "Network": "10.244.0.0/16",
    "Backend": {
      "Type": "vxlan"
    }
  }
```

在 kube-flannel 容器的 `args` 里确保有 `--iface=<接口名>`，接口名是 `--apiserver-advertise-address=192.168.56.10` 所在网卡的接口名（Ubuntu 示例为 `enp0s8`；Rocky 上接口名可能是 `ens33`/`ens192`/`eth0` 等，用 `ip a` 确认）：

```yaml
args:
- --ip-masq
- --kube-subnet-mgr
- --iface=enp0s8
```

![k8s-master 上检查 kube-flannel.yml 的 Network/iface 及网卡接口](images/flannel-config-check.png)

查看本机接口名：

```bash
ip a
```

把修改好的文件保存为 `kube-flannel.yml`，上传到 master 节点，然后执行：

```bash
kubectl apply -f kube-flannel.yml
```

检查结果，当 coredns 和 flannel 的 Pod 都是 `Running` 时，说明网络方案部署成功：

```text
NAMESPACE     NAME                                 READY   STATUS    RESTARTS   AGE
kube-system   coredns-6d4b75cb6d-m5vms             1/1     Running   0          3h19m
kube-system   etcd-k8s-master                      1/1     Running   0          3h19m
kube-system   kube-apiserver-k8s-master            1/1     Running   0          3h19m
kube-system   kube-controller-manager-k8s-master   1/1     Running   0          3h19m
kube-system   kube-flannel-ds-blhqr                1/1     Running   0          3h18m
kube-system   kube-proxy-jh4w5                     1/1     Running   0          3h17m
kube-system   kube-scheduler-k8s-master            1/1     Running   0          3h19m
```

> **提示**：如果拉取 flannel 镜像慢或失败，可以修改 `kube-flannel.yml` 中的镜像地址，使用镜像代理加速拉取镜像，例如执行 `sed -i 's#docker.io#v4.gh-proxy.org/docker/docker.io#g' kube-flannel.yml` 替换后，再重新 `kubectl apply -f kube-flannel.yml`。

![修改 kube-flannel.yml 使用镜像代理并重新部署的效果示例](images/flannel-image-proxy.png)

---

## 5. 添加 worker 节点

在 worker 节点上直接执行 `kubeadm init` 输出的 join 命令（注意 `--token`）：

```bash
kubeadm join 192.168.56.10:6443 --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

> **忘记 token 和 hash 怎么办？**

token 用以下命令在 master 上获取：

```bash
kubeadm token list
```

discovery-token-ca-cert-hash 用以下命令计算：

```bash
openssl x509 -in /etc/kubernetes/pki/ca.crt -pubkey -noout |
  openssl pkey -pubin -outform DER |
  openssl dgst -sha256
```

最后在 master 上查看节点和 Pod：

```bash
kubectl get nodes
kubectl get pods -A
```

节点全部 `Ready`、每个节点都有 flannel 和 kube-proxy Pod 时，三节点集群搭建完成。

![节点 Internal IP 与集群状态验证示例](images/internal-ip-verify.png)
