# Kubernetes 二进制部署文档

> **集群版本**: Kubernetes v1.36.3 | **OS**: Rocky Linux 9.8 | **运行时**: containerd v2.3.3  
> **网络插件**: Calico v3.32.0 (tigera-operator) | **etcd**: v3.7.1  
> **文档基于**: 2026-08-08 实际部署操作记录还原

---

## 集群拓扑

| 主机名 | IP | 别名 | 角色 | 组件 |
|--------|-----|------|------|------|
| kubernetes-master-001 | 10.0.0.195 | m1 | master | etcd, apiserver, controller-manager, scheduler, kubelet, kube-proxy |
| kubernetes-master-002 | 10.0.0.194 | m2 | master | etcd, apiserver, controller-manager, scheduler, kubelet, kube-proxy |
| kubernetes-master-003 | 10.0.0.193 | m3 | master | etcd, apiserver, controller-manager, scheduler, kubelet, kube-proxy |
| kubernetes-node-001 | 10.0.0.196 | n1 | worker | kubelet, kube-proxy |

### 网络规划

| 参数 | 值 |
|------|-----|
| Pod CIDR | `172.16.0.0/12` |
| Service CIDR | `192.168.0.0/16` |
| Cluster DNS IP | `192.168.0.10` |
| NodePort 范围 | `30000-32767` |
| Calico 封装模式 | `VXLANCrossSubnet` |
| kube-proxy 模式 | `ipvs` |

### 证书体系

```
Kubernetes CA (kubernetes-ca.pem / kubernetes-ca-key.pem)
├── apiserver 证书 (server + client)
├── controller-manager 证书 (client)
├── scheduler 证书 (client)
├── admin 证书 (client)
└── kube-proxy 证书 (client)

聚合层 CA (front-proxy-ca.pem / front-proxy-ca-key.pem) — 独立自签
└── front-proxy-client 证书

etcd CA (etcd-ca.pem / etcd-ca-key.pem) — 独立自签
└── etcd 节点证书 (server + client, 含所有节点 IP)

Service Account 密钥对 (sa.key / sa.pub) — openssl 生成，非 CA 签发
```

> **设计说明**: etcd 使用独立 CA，实现与 Kubernetes 的证书隔离。

### 部署变量（按需修改）

以下变量贯穿整篇文档，在每台节点上执行前先设置：

```bash
# ===== 集群规划参数（按实际环境修改）=====
export POD_CIDR="172.16.0.0/12"
export SERVICE_CIDR="192.168.0.0/16"
export CLUSTER_DNS_IP="192.168.0.10"
export NODE_PORT_RANGE="30000-32767"
export SERVICE_NODE_PORT_RANGE="30000-32767"
export CLUSTER_DOMAIN="cluster.local"

# ===== 节点主机名（按实际环境修改）=====
export MASTER01_NAME="kubernetes-master-001"
export MASTER02_NAME="kubernetes-master-002"
export MASTER03_NAME="kubernetes-master-003"
export NODE01_NAME="kubernetes-node-001"

# ===== Master 节点 IP（按实际环境修改）=====
export MASTER01_IP="10.0.0.195"
export MASTER02_IP="10.0.0.194"
export MASTER03_IP="10.0.0.193"
export NODE01_IP="10.0.0.196"

# ===== 集群 Service IP（Service 网段第一个地址，即 kubernetes.default.svc 的 ClusterIP）=====
export CLUSTER_SERVICE_IP="192.168.0.1"

# ===== 端口号 =====
export APISERVER_PORT="6443"
export ETCD_CLIENT_PORT="2379"
export ETCD_PEER_PORT="2380"

# ===== API Server 负载均衡地址（单 master 用 master01，多 master 用 LB VIP）=====
export APISERVER_VIP="${MASTER01_IP}"              # 本集群使用首个 master IP
export APISERVER_URL="https://${APISERVER_VIP}:${APISERVER_PORT}"

# ===== etcd 端点列表 =====
export ETCD_ENDPOINTS="https://${MASTER01_IP}:${ETCD_CLIENT_PORT},https://${MASTER02_IP}:${ETCD_CLIENT_PORT},https://${MASTER03_IP}:${ETCD_CLIENT_PORT}"
export ETCD_INITIAL_CLUSTER="${MASTER01_NAME}=https://${MASTER01_IP}:${ETCD_PEER_PORT},${MASTER02_NAME}=https://${MASTER02_IP}:${ETCD_PEER_PORT},${MASTER03_NAME}=https://${MASTER03_IP}:${ETCD_PEER_PORT}"
```

---

## 1. 环境准备（所有节点）

### 1.1 安装基础依赖包

```bash
yum -y install wget psmisc vim net-tools nfs-utils telnet yum-utils device-mapper-persistent-data lvm2 git tar curl lrzsz chrony ipvsadm ipset sysstat conntrack libseccomp sshpass
```

### 1.2 关闭 swap

```bash
# 注释 /etc/fstab 中的 swap 行（重启后不恢复）
sed -ri 's/.*swap.*/#&/' /etc/fstab
swapoff -a && sysctl -w vm.swappiness=0
```

### 1.3 配置时间同步

```bash
timedatectl set-timezone Asia/Shanghai
cat > /etc/chrony.conf << EOF
pool ntp.aliyun.com iburst
driftfile /var/lib/chrony/drift
makestep 1.0 3
rtcsync
keyfile /etc/chrony.keys
leapsectz right/UTC
logdir /var/log/chrony
EOF

systemctl restart chronyd ; systemctl enable chronyd
```

### 1.4 配置 ulimit

```bash
ulimit -SHn 65535

cat >> /etc/security/limits.conf <<EOF
* soft nofile 655360
* hard nofile 131072
* soft nproc 655350
* hard nproc 655350
* soft memlock unlimited
* hard memlock unlimited
EOF
```

### 1.5 配置免密登录

```bash
# 在 master-001 上执行，用 root 密码向各节点推送公钥
export IP="${MASTER01_IP} ${MASTER02_IP} ${MASTER03_IP} ${NODE01_IP}"
export SSHPASS=CAdFaR6X6Ffs2v2
for HOST in $IP; do
    sshpass -e ssh-copy-id -o StrictHostKeyChecking=no $HOST
done
```

### 1.6 主机名与 hosts 配置

```bash
# 每台节点设置对应的主机名
hostnamectl set-hostname ${MASTER01_NAME}   # master-001 (${MASTER01_IP})
hostnamectl set-hostname ${MASTER02_NAME}   # master-002 (${MASTER02_IP})
hostnamectl set-hostname ${MASTER03_NAME}   # master-003 (${MASTER03_IP})
hostnamectl set-hostname ${NODE01_NAME}     # node-001   (${NODE01_IP})

# 所有节点添加 hosts 解析
cat >> /etc/hosts << EOF
${MASTER03_IP} ${MASTER03_NAME} m3
${MASTER02_IP} ${MASTER02_NAME} m2
${MASTER01_IP} ${MASTER01_NAME} m1
${NODE01_IP} ${NODE01_NAME}   n1
EOF
```

### 1.7 关闭 SELinux 和 firewalld

```bash
# 临时关闭 SELinux
setenforce 0

# 永久关闭 SELinux
sed -i 's/^SELINUX=enforcing/SELINUX=disabled/' /etc/selinux/config

# 关闭 firewalld
systemctl disable firewalld --now
```

**验证**:
```bash
getenforce                    # 期望: Disabled
systemctl status firewalld    # 期望: inactive (dead)
```

### 1.8 配置内核模块

创建模块加载配置:

```bash
cat > /etc/modules-load.d/kubernetes.conf << 'EOF'
overlay
br_netfilter
ip_vs
ip_vs_lc
ip_vs_wlc
ip_vs_rr
ip_vs_wrr
ip_vs_lblc
ip_vs_lblcr
ip_vs_dh
ip_vs_sh
ip_vs_fo
ip_vs_nq
ip_vs_sed
ip_vs_ftp
nf_conntrack
ip_tables
ip_set
xt_set
ipt_set
ipt_rpfilter
ipt_REJECT
ipip
vxlan
EOF

# 立即加载模块
for mod in overlay br_netfilter ip_vs ip_vs_rr ip_vs_wrr nf_conntrack vxlan; do
    modprobe $mod
done
```

**验证**:
```bash
lsmod | grep -E "overlay|br_netfilter|vxlan|ip_vs"
```

### 1.9 配置内核参数

```bash
cat > /etc/sysctl.d/kubernetes.conf << 'EOF'
net.bridge.bridge-nf-call-iptables=1
net.bridge.bridge-nf-call-ip6tables=1
net.ipv4.ip_forward=1
net.ipv4.tcp_tw_recycle=0
net.ipv4.neigh.default.gc_thresh1=1024
net.ipv4.neigh.default.gc_thresh2=2048
net.ipv4.neigh.default.gc_thresh3=4096
vm.swappiness=0
vm.overcommit_memory=1
vm.panic_on_oom=0
fs.inotify.max_user_instances=8192
fs.inotify.max_user_watches=1048576
fs.file-max=52706963
fs.nr_open=52706963
net.ipv6.conf.all.disable_ipv6=1
net.netfilter.nf_conntrack_max=2310720
EOF

sysctl --system
```

**验证**:
```bash
sysctl net.bridge.bridge-nf-call-iptables    # 期望: 1
sysctl net.ipv4.ip_forward                    # 期望: 1
```

---

## 2. 安装 containerd 和 runc（所有节点）

> **最终运行版本**: containerd v2.3.3, crictl v1.36.0, CNI plugins v1.9.1

### 2.1 下载并安装二进制

```bash
# 下载 containerd（实际部署初装 v2.0.5，后升级至 v2.3.3）
wget https://v4.gh-proxy.org/https://github.com/containerd/containerd/releases/download/v2.3.3/containerd-2.3.3-linux-amd64.tar.gz

# 下载 runc
wget https://v4.gh-proxy.org/https://github.com/opencontainers/runc/releases/download/v1.5.1/runc.amd64

# 安装 containerd 到 /usr/local
tar -xzf containerd-*-linux-amd64.tar.gz -C /usr/local/

# 安装 runc
install -m 755 runc.amd64 /usr/local/sbin/runc
cp -p /usr/local/sbin/runc /usr/local/bin/runc
cp -p /usr/local/sbin/runc /usr/bin/runc
```

### 2.2 生成并修改 containerd 配置

```bash
# 创建默认配置
mkdir -p /etc/containerd
containerd config default | tee /etc/containerd/config.toml
```

**关键修改项**:

**① 替换 pause 镜像为国内源**（避免 sandbox 容器拉取失败）:

```bash
sed -i 's#registry.k8s.io/pause:3.10.2#registry.aliyuncs.com/google_containers/pause:3.9#g' /etc/containerd/config.toml
```
> 最终生效值: `sandbox = 'registry.aliyuncs.com/google_containers/pause:3.9'`

**② 配置 systemd cgroup 驱动**:

```bash
sed -i "s#SystemdCgroup\ \=\ false#SystemdCgroup\ \=\ true#g" /etc/containerd/config.toml
```

**③ 配置 CNI 插件目录**（默认值已正确，确认即可）:

```toml
[plugins.'io.containerd.cri.v1.runtime'.cni]
  bin_dirs = ['/opt/cni/bin']
  conf_dir = '/etc/cni/net.d'
```

### 2.3 安装 CNI 插件

```bash
# https://github.com/containernetworking/plugins/releases/
wget https://v4.gh-proxy.org/https://github.com/containernetworking/plugins/releases/download/v1.9.1/cni-plugins-linux-amd64-v1.9.1.tgz

# 创建目录并解压
mkdir -p /opt/cni/bin /etc/cni/net.d
tar xf cni-plugins-linux-amd64-v*.tgz -C /opt/cni/bin/
```

### 2.4 安装 crictl

```bash
# https://github.com/kubernetes-sigs/cri-tools/releases/
wget https://v4.gh-proxy.org/https://github.com/kubernetes-sigs/cri-tools/releases/download/v1.36.0/crictl-v1.36.0-linux-amd64.tar.gz

# 解压到 /usr/bin/
tar xf crictl-v*-linux-amd64.tar.gz -C /usr/bin/

# 生成配置文件
cat > /etc/crictl.yaml << EOF
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
debug: false
EOF
```

### 2.5 创建 containerd systemd 服务

```bash
cat > /etc/systemd/system/containerd.service << 'EOF'
[Unit]
Description=containerd container runtime
Documentation=https://containerd.io
After=network.target local-fs.target

[Service]
ExecStartPre=-/sbin/modprobe overlay
ExecStart=/usr/local/bin/containerd
Type=notify
Delegate=yes
KillMode=process
Restart=always
RestartSec=5
LimitNPROC=infinity
LimitCORE=infinity
LimitNOFILE=1048576
TasksMax=infinity
OOMScoreAdjust=-999

[Install]
WantedBy=multi-user.target
EOF
```

containerd 是所有组件的基础，需立即启动：

```bash
systemctl daemon-reload
systemctl enable containerd --now
systemctl restart containerd
```

**验证**:
```bash
containerd --version
crictl version
crictl info
```

---

## 3. 安装 Kubernetes 二进制（所有节点）

> **版本**: v1.36.3

### 3.1 下载二进制包

```bash
# 所有节点: 下载 Node 包（包含 kubelet, kube-proxy, kubectl, kubeadm）
wget https://files.m.daocloud.io/dl.k8s.io/v1.36.3/kubernetes-node-linux-amd64.tar.gz

# Master 节点: 额外下载 Server 包（kube-apiserver, kube-controller-manager, kube-scheduler 等）
wget https://files.m.daocloud.io/dl.k8s.io/v1.36.3/kubernetes-server-linux-amd64.tar.gz
```

### 3.2 安装二进制

```bash
# 所有节点:
tar xzf kubernetes-node-linux-amd64.tar.gz
cp kubernetes/node/bin/* /usr/local/bin/

# Master 节点（控制面组件）:
tar xzf kubernetes-server-linux-amd64.tar.gz
cp kubernetes/server/bin/kube-apiserver /usr/local/bin/
cp kubernetes/server/bin/kube-controller-manager /usr/local/bin/
cp kubernetes/server/bin/kube-scheduler /usr/local/bin/
cp kubernetes/server/bin/kube-proxy /usr/local/bin/
```

**验证**:
```bash
kubectl version --client
kubelet --version
kube-proxy --version
ls -lh /usr/local/bin/kube*
```

**安装结果示例**:

![Kubernetes 二进制安装结果示例](images/k8s-binaries.png)

---

## 4. 生成证书（在 master-001 操作，再分发）

### 4.0 证书设计总览

| 层级 | 颁发 CA | 证书 CN | 相关文件 | 类型 | 用途 | 所属组件 |
|------|--------|---------|---------|------|------|---------|
| 根 CA | 自签 | `kubernetes` | `kubernetes-ca.pem` / `kubernetes-ca-key.pem` | CA | 签发 K8s 内部所有证书 | — |
| K8s 组件 | kubernetes CA | `kube-apiserver` | `apiserver.pem` / `apiserver-key.pem` | server+client | API Server TLS | kube-apiserver |
| K8s 组件 | kubernetes CA | `system:kube-controller-manager` | `controller-manager.pem` / `controller-manager-key.pem` | client | CM 认证 | kube-controller-manager |
| K8s 组件 | kubernetes CA | `system:kube-scheduler` | `scheduler.pem` / `scheduler-key.pem` | client | Scheduler 认证 | kube-scheduler |
| K8s 组件 | kubernetes CA | `admin` | `admin.pem` / `admin-key.pem` | client | kubectl 管理 | 运维终端 |
| K8s 组件 | kubernetes CA | `system:kube-proxy` | `kube-proxy.pem` / `kube-proxy-key.pem` | client | kube-proxy 认证 | kube-proxy |
| 聚合层 CA | 自签 | `front-proxy-ca` | `front-proxy-ca.pem` / `front-proxy-ca-key.pem` | CA | 签发 API 聚合代理证书 | — |
| 聚合层客户端 | front-proxy-ca | `front-proxy-client` | `front-proxy-client.pem` / `front-proxy-client-key.pem` | client | 聚合代理认证 | kube-apiserver |
| etcd CA | 自签 | `etcd` | `etcd-ca.pem` / `etcd-ca-key.pem` | CA | 签发 etcd 所有证书（与 K8s 隔离） | — |
| etcd 节点 | etcd CA | `etcd` | `etcd.pem` / `etcd-key.pem` | server+client | etcd 节点间 TLS | etcd |
| SA 密钥对 | — | — | `sa.key` / `sa.pub` | 密钥对 | Service Account Token 签名 | — |

**证书文件层级总览**:
```text
Kubernetes 根 CA（自签）
└── kubernetes-ca.pem / kubernetes-ca-key.pem
    ├── apiserver.pem / apiserver-key.pem                # kube-apiserver
    ├── controller-manager.pem / controller-manager-key.pem
    ├── scheduler.pem / scheduler-key.pem
    ├── admin.pem / admin-key.pem
    └── kube-proxy.pem / kube-proxy-key.pem

聚合层 CA（自签，独立于 K8s 根 CA）
└── front-proxy-ca.pem / front-proxy-ca-key.pem
    └── front-proxy-client.pem / front-proxy-client-key.pem

etcd 独立 CA（自签，与 K8s 隔离）
└── etcd-ca.pem / etcd-ca-key.pem
    └── etcd.pem / etcd-key.pem                          # etcd 节点证书

Service Account 密钥对（openssl 生成，非证书）
└── sa.key / sa.pub
```

**证书申请流程（按 CA 体系分组）**:

| 体系 | 输入文件 | 执行操作 | 输出文件 | 用途 | 详见 |
|------|---------|---------|---------|------|------|
| Kubernetes | `ca-config.json` + `kubernetes-ca-csr.json` | `cfssl -initca` 自签根 CA | `kubernetes-ca.pem` / `kubernetes-ca-key.pem` | 签发 K8s 组件证书 | 4.2 → 4.4 |
| Kubernetes | `apiserver-csr.json` + kubernetes-ca | kubernetes-ca 签发（server+client） | `apiserver.pem` / `apiserver-key.pem` | API Server TLS | 4.6 |
| Kubernetes | `manager-csr.json` + kubernetes-ca | kubernetes-ca 签发（client） | `controller-manager.pem` / `controller-manager-key.pem` | controller-manager 认证 | 4.8 |
| Kubernetes | `scheduler-csr.json` + kubernetes-ca | kubernetes-ca 签发（client） | `scheduler.pem` / `scheduler-key.pem` | scheduler 认证 | 4.9 |
| Kubernetes | `admin-csr.json` + kubernetes-ca | kubernetes-ca 签发（client） | `admin.pem` / `admin-key.pem` | kubectl 管理员 | 4.10 |
| Kubernetes | `kube-proxy-csr.json` + kubernetes-ca | kubernetes-ca 签发（client） | `kube-proxy.pem` / `kube-proxy-key.pem` | kube-proxy 认证 | 4.11 |
| etcd | `etcd-ca-csr.json` | `cfssl -initca` 自签 | `etcd-ca.pem` / `etcd-ca-key.pem` | 签发 etcd 证书 | 4.3 |
| etcd | `etcd-csr.json` + etcd-ca | etcd-ca 签发（server+client） | `etcd.pem` / `etcd-key.pem` | etcd 节点间 TLS | 4.7 |
| 聚合层 | `front-proxy-ca-csr.json` | `cfssl -initca` 自签 | `front-proxy-ca.pem` / `front-proxy-ca-key.pem` | 签发聚合层证书 | 4.5 |
| 聚合层 | `front-proxy-client-csr.json` + front-proxy-ca | front-proxy-ca 签发（client） | `front-proxy-client.pem` / `front-proxy-client-key.pem` | 聚合 API 认证 | 4.12 |
| SA | — | `openssl genrsa` + `openssl rsa` | `sa.key` / `sa.pub` | 签名/验证 SA Token | 4.13 |

> **说明**: 执行顺序按章节编号 4.2 → 4.13，上表按 CA 体系分组便于理解签发关系；完整命令见各章节。`cfssljson -bare <前缀>` 除 `.pem` / `-key.pem` 外还会顺带生成 `.csr` 和 `.json` 中间文件，后续组件只使用 `.pem` 与 `-key.pem`。

> **设计要点**:  
> ① etcd 使用独立 CA，即使 K8s CA 泄露也不会影响 etcd 安全  
> ② front-proxy-ca 是独立的聚合层 CA，apiserver 通过 front-proxy-client 证书代理外部 API 请求

### 4.1 安装 cfssl 工具

```bash
wget https://v4.gh-proxy.org/https://github.com/cloudflare/cfssl/releases/download/v1.6.5/cfssl_1.6.5_linux_amd64
wget https://v4.gh-proxy.org/https://github.com/cloudflare/cfssl/releases/download/v1.6.5/cfssljson_1.6.5_linux_amd64
wget https://v4.gh-proxy.org/https://github.com/cloudflare/cfssl/releases/download/v1.6.5/cfssl-certinfo_1.6.5_linux_amd64

chmod +x cfssl_*_linux_amd64
mv cfssl_1.6.5_linux_amd64 /usr/local/bin/cfssl
mv cfssljson_1.6.5_linux_amd64 /usr/local/bin/cfssljson
mv cfssl-certinfo_1.6.5_linux_amd64 /usr/local/bin/cfssl-certinfo
```

### 4.2 创建 CA 配置文件

**为什么要创建这个文件**:

`ca-config.json` 不是证书，而是 cfssl 的**签发规则配置文件**，相当于给后面所有证书申请定的一套"统一模板"。cfssl 在签发每张证书时都通过 `-config=ca-config.json -profile=kubernetes` 读取它，并按里面的规则决定：

- **有效期**：证书签发后多长时间到期；
- **用途**：证书允许做什么（写入证书的 X.509 扩展 `usages`）。

**ca-config.json**（所有证书共用）:
```bash
mkdir -p /etc/kubernetes/pki
cat > /etc/kubernetes/pki/ca-config.json << EOF
{
  "signing": {
    "default": {
      "expiry": "876000h"
    },
    "profiles": {
      "kubernetes": {
        "usages": ["signing", "key encipherment", "server auth", "client auth"],
        "expiry": "876000h"
      }
    }
  }
}
EOF
```

**字段说明**:

- `signing.default.expiry`：未指定 profile 时使用的默认有效期，`876000h` = 100 年（8760h = 1 年）；
- `profiles.kubernetes`：定义了一套名为 `kubernetes` 的签发规则，后续命令用 `-profile=kubernetes` 选择它；
- `usages`：证书允许的用途——
  - `server auth`：可作 TLS 服务端证书（如 apiserver 对外提供 HTTPS）；
  - `client auth`：可作 TLS 客户端证书（如 apiserver 访问 etcd、各组件访问 apiserver）；
  - `signing` / `key encipherment`：签名与密钥加密用途。

**怎么被使用**:

该配置覆盖后续所有证书申请（apiserver、controller-manager、scheduler、admin、kube-proxy、etcd、front-proxy-client）；etcd 证书使用复制到 `/etc/etcd/ssl/` 的同一份配置（见 4.3）。所有证书共用一份，好处是统一管理——以后想改有效期或用途，只需修改这一个文件，不用逐个改动 CSR。

> **一句话类比**: `ca-csr.json` 是"申请材料"（我是谁、用什么算法），`ca-config.json` 是"审批规则"（签发的证书有效期多久、允许哪些用途），`kubernetes-ca.pem / kubernetes-ca-key.pem` 是"印章"（CA 私钥实际签发）。

### 4.3 生成 etcd CA（独立 CA）

**etcd-ca-csr.json**:
```bash
mkdir -p /etc/etcd/ssl
cat > /etc/etcd/ssl/etcd-ca-csr.json << EOF
{
  "CN": "etcd",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "Beijing",
      "L": "Beijing",
      "O": "etcd",
      "OU": "Etcd Security"
    }
  ],
  "ca": {
    "expiry": "876000h"
  }
}
EOF
```

```bash
mkdir -p /etc/etcd/ssl

# 复制 ca-config.json 到 etcd 目录
cp /etc/kubernetes/pki/ca-config.json /etc/etcd/ssl/

# 生成 etcd CA
cfssl gencert -initca /etc/etcd/ssl/etcd-ca-csr.json | cfssljson -bare /etc/etcd/ssl/etcd-ca
```

### 4.4 生成 Kubernetes CA

**kubernetes-ca-csr.json**（实际部署使用的原始模板）:
```bash
cat > /etc/kubernetes/pki/kubernetes-ca-csr.json << EOF
{
  "CN": "kubernetes",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "Beijing",
      "L": "Beijing",
      "O": "Kubernetes",
      "OU": "Kubernetes-manual"
    }
  ],
  "ca": {
    "expiry": "876000h"
  }
}
EOF
```

```bash
cfssl gencert -initca /etc/kubernetes/pki/kubernetes-ca-csr.json | cfssljson -bare /etc/kubernetes/pki/kubernetes-ca
```

### 4.5 生成 front-proxy CA

**front-proxy-ca-csr.json**:
```bash
cat > /etc/kubernetes/pki/front-proxy-ca-csr.json << EOF
{
  "CN": "front-proxy-ca",
  "key": {
     "algo": "rsa",
     "size": 2048
  },
  "ca": {
    "expiry": "876000h"
  }
}
EOF
```
> ⚠️ 原始部署中 CN 为 `kubernetes`，与根 CA 同名易混淆，文档已修正为 `front-proxy-ca`

```bash
cfssl gencert -initca /etc/kubernetes/pki/front-proxy-ca-csr.json | cfssljson -bare /etc/kubernetes/pki/front-proxy-ca
```

### 4.6 生成 apiserver 证书

**apiserver-csr.json**（实际部署使用的原始模板）:
```bash
cat > /etc/kubernetes/pki/apiserver-csr.json << EOF
{
  "CN": "kube-apiserver",
  "hosts": [
    "${CLUSTER_SERVICE_IP}",
    "127.0.0.1",
    "${MASTER01_IP}",
    "${MASTER02_IP}",
    "${MASTER03_IP}",
    "${NODE01_IP}",
    "kubernetes",
    "kubernetes.default",
    "kubernetes.default.svc",
    "kubernetes.default.svc.cluster",
    "kubernetes.default.svc.cluster.local"
  ],
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "Beijing",
      "L": "Beijing",
      "O": "Kubernetes",
      "OU": "Kubernetes-manual"
    }
  ]
}
EOF
```

```bash
cfssl gencert \
  -ca=/etc/kubernetes/pki/kubernetes-ca.pem \
  -ca-key=/etc/kubernetes/pki/kubernetes-ca-key.pem \
  -config=/etc/kubernetes/pki/ca-config.json \
  -profile=kubernetes \
  /etc/kubernetes/pki/apiserver-csr.json | cfssljson -bare /etc/kubernetes/pki/apiserver
```

### 4.7 生成 etcd 节点证书

**etcd-csr.json**:
```bash
cat > /etc/etcd/ssl/etcd-csr.json << EOF
{
  "CN": "etcd",
  "hosts": [
    "127.0.0.1",
    "${MASTER01_NAME}",
    "${MASTER02_NAME}",
    "${MASTER03_NAME}",
    "${MASTER01_IP}",
    "${MASTER02_IP}",
    "${MASTER03_IP}"
  ],
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "Beijing",
      "L": "Beijing",
      "O": "etcd",
      "OU": "Etcd Security"
    }
  ]
}
EOF
```

```bash
cfssl gencert \
  -ca=/etc/etcd/ssl/etcd-ca.pem \
  -ca-key=/etc/etcd/ssl/etcd-ca-key.pem \
  -config=/etc/etcd/ssl/ca-config.json \
  -profile=kubernetes \
  /etc/etcd/ssl/etcd-csr.json \
  | cfssljson -bare /etc/etcd/ssl/etcd
```

### 4.8 生成 controller-manager 证书

**manager-csr.json**（实际部署使用的原始模板）:
```bash
cat > /etc/kubernetes/pki/manager-csr.json << EOF
{
  "CN": "system:kube-controller-manager",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "Beijing",
      "L": "Beijing",
      "O": "system:kube-controller-manager",
      "OU": "Kubernetes-manual"
    }
  ]
}
EOF
```

```bash
cfssl gencert \
  -ca=/etc/kubernetes/pki/kubernetes-ca.pem \
  -ca-key=/etc/kubernetes/pki/kubernetes-ca-key.pem \
  -config=/etc/kubernetes/pki/ca-config.json \
  -profile=kubernetes \
  /etc/kubernetes/pki/manager-csr.json \
  | cfssljson -bare /etc/kubernetes/pki/controller-manager
```

### 4.9 生成 scheduler 证书

**scheduler-csr.json**（实际部署使用的原始模板）:
```bash
cat > /etc/kubernetes/pki/scheduler-csr.json << EOF
{
  "CN": "system:kube-scheduler",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "Beijing",
      "L": "Beijing",
      "O": "system:kube-scheduler",
      "OU": "Kubernetes-manual"
    }
  ]
}
EOF
```

```bash
cfssl gencert \
  -ca=/etc/kubernetes/pki/kubernetes-ca.pem \
  -ca-key=/etc/kubernetes/pki/kubernetes-ca-key.pem \
  -config=/etc/kubernetes/pki/ca-config.json \
  -profile=kubernetes \
  /etc/kubernetes/pki/scheduler-csr.json \
  | cfssljson -bare /etc/kubernetes/pki/scheduler
```

### 4.10 生成 admin 客户端证书

**admin-csr.json**（实际部署使用的原始模板）:
```bash
cat > /etc/kubernetes/pki/admin-csr.json << EOF
{
  "CN": "admin",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "Beijing",
      "L": "Beijing",
      "O": "system:masters",
      "OU": "Kubernetes-manual"
    }
  ]
}
EOF
```

```bash
cfssl gencert \
  -ca=/etc/kubernetes/pki/kubernetes-ca.pem \
  -ca-key=/etc/kubernetes/pki/kubernetes-ca-key.pem \
  -config=/etc/kubernetes/pki/ca-config.json \
  -profile=kubernetes \
  /etc/kubernetes/pki/admin-csr.json \
  | cfssljson -bare /etc/kubernetes/pki/admin
```

### 4.11 生成 kube-proxy 证书

**kube-proxy-csr.json**（实际部署使用的原始模板）:
```bash
cat > /etc/kubernetes/pki/kube-proxy-csr.json << EOF
{
  "CN": "system:kube-proxy",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "Beijing",
      "L": "Beijing",
      "O": "system:kube-proxy",
      "OU": "Kubernetes-manual"
    }
  ]
}
EOF
```

```bash
cfssl gencert \
  -ca=/etc/kubernetes/pki/kubernetes-ca.pem \
  -ca-key=/etc/kubernetes/pki/kubernetes-ca-key.pem \
  -config=/etc/kubernetes/pki/ca-config.json \
  -profile=kubernetes \
  /etc/kubernetes/pki/kube-proxy-csr.json \
  | cfssljson -bare /etc/kubernetes/pki/kube-proxy
```

### 4.12 生成 front-proxy-client 证书

**front-proxy-client-csr.json**（实际部署使用的原始模板）:
```bash
cat > /etc/kubernetes/pki/front-proxy-client-csr.json << EOF
{
  "CN": "front-proxy-client",
  "key": {
     "algo": "rsa",
     "size": 2048
  }
}
EOF
```

```bash
cfssl gencert \
  -ca=/etc/kubernetes/pki/front-proxy-ca.pem \
  -ca-key=/etc/kubernetes/pki/front-proxy-ca-key.pem \
  -config=/etc/kubernetes/pki/ca-config.json \
  -profile=kubernetes \
  /etc/kubernetes/pki/front-proxy-client-csr.json \
  | cfssljson -bare /etc/kubernetes/pki/front-proxy-client
```

### 4.13 生成 Service Account 密钥对

```bash
openssl genrsa -out /etc/kubernetes/pki/sa.key 2048
openssl rsa -in /etc/kubernetes/pki/sa.key -pubout -out /etc/kubernetes/pki/sa.pub
```

### 4.14 软链接 etcd 证书

```bash
mkdir -p /etc/kubernetes/pki/etcd
ln -s /etc/etcd/ssl/etcd-ca.pem /etc/kubernetes/pki/etcd/etcd-ca.pem
ln -s /etc/etcd/ssl/etcd.pem /etc/kubernetes/pki/etcd/etcd.pem
ln -s /etc/etcd/ssl/etcd-key.pem /etc/kubernetes/pki/etcd/etcd-key.pem
```

### 4.15 分发证书到各节点

```bash
# 分发到 master-002（先建目录，直接用绝对路径拷贝，最后重建 etcd 证书软链接）
ssh ${MASTER02_IP} "mkdir -p /etc/kubernetes/pki/etcd /etc/etcd/ssl"
scp /etc/kubernetes/pki/*.pem /etc/kubernetes/pki/sa.key /etc/kubernetes/pki/*.json ${MASTER02_IP}:/etc/kubernetes/pki/
scp /etc/etcd/ssl/* ${MASTER02_IP}:/etc/etcd/ssl/
ssh ${MASTER02_IP} "ln -sf /etc/etcd/ssl/etcd-ca.pem /etc/kubernetes/pki/etcd/etcd-ca.pem; ln -sf /etc/etcd/ssl/etcd.pem /etc/kubernetes/pki/etcd/etcd.pem; ln -sf /etc/etcd/ssl/etcd-key.pem /etc/kubernetes/pki/etcd/etcd-key.pem"

# 分发到 master-003
ssh ${MASTER03_IP} "mkdir -p /etc/kubernetes/pki/etcd /etc/etcd/ssl"
scp /etc/kubernetes/pki/*.pem /etc/kubernetes/pki/sa.key /etc/kubernetes/pki/*.json ${MASTER03_IP}:/etc/kubernetes/pki/
scp /etc/etcd/ssl/* ${MASTER03_IP}:/etc/etcd/ssl/
ssh ${MASTER03_IP} "ln -sf /etc/etcd/ssl/etcd-ca.pem /etc/kubernetes/pki/etcd/etcd-ca.pem; ln -sf /etc/etcd/ssl/etcd.pem /etc/kubernetes/pki/etcd/etcd.pem; ln -sf /etc/etcd/ssl/etcd-key.pem /etc/kubernetes/pki/etcd/etcd-key.pem"

# 分发到 node-001（kubelet 用 bootstrap token 认证；kube-proxy 需要自己的客户端证书）
ssh ${NODE01_IP} "mkdir -p /etc/kubernetes/pki"
scp /etc/kubernetes/pki/kubernetes-ca.pem /etc/kubernetes/pki/kube-proxy.pem /etc/kubernetes/pki/kube-proxy-key.pem ${NODE01_IP}:/etc/kubernetes/pki/
```

### 4.16 证书清单

| 证书/密钥 | 颁发者 | 使用者 | 用途 |
|-----------|--------|--------|------|
| kubernetes-ca.pem / kubernetes-ca-key.pem | 自签 | kubernetes | Kubernetes 根 CA |
| etcd-ca.pem / etcd-ca-key.pem | 自签 | etcd | etcd 专用 CA |
| front-proxy-ca.pem / front-proxy-ca-key.pem | 自签 | front-proxy-ca | API 聚合层 CA |
| apiserver.pem | kubernetes-ca | kube-apiserver | API Server TLS (含所有节点 IP) |
| etcd.pem | etcd-ca | etcd | etcd 节点间 TLS 通信 |
| controller-manager.pem | kubernetes-ca | system:kube-controller-manager | Controller Manager 客户端认证 |
| scheduler.pem | kubernetes-ca | system:kube-scheduler | Scheduler 客户端认证 |
| admin.pem | kubernetes-ca | admin (O=system:masters) | kubectl 管理员 |
| kube-proxy.pem | kubernetes-ca | system:kube-proxy | kube-proxy 客户端认证 |
| front-proxy-client.pem | front-proxy-ca | front-proxy-client | API 聚合代理 |
| sa.key / sa.pub | openssl | — | Service Account Token 签名 |

---

## 5. 部署 etcd 集群（3 个 master 节点）

### 5.1 下载并安装 etcd

```bash
wget https://v4.gh-proxy.org/https://github.com/etcd-io/etcd/releases/download/v3.7.1/etcd-v3.7.1-linux-amd64.tar.gz
tar xzf etcd-v3.7.1-linux-amd64.tar.gz
cp etcd-v3.7.1-linux-amd64/{etcd,etcdctl,etcdutl} /usr/local/bin/
```

### 5.2 创建 etcd 配置文件

> 主机名和本机 IP 由 `NODE_NAME`、`NODE_IP` 两个变量自动获取（每台节点各自不同），`initial-cluster` 使用顶部部署变量 `${ETCD_INITIAL_CLUSTER}`（由 `${MASTER01_IP}`、`${MASTER02_IP}`、`${MASTER03_IP}` 组成）。

```bash
# 获取本机 IP 和主机名
NODE_IP=$(hostname -I | awk '{print $1}')
NODE_NAME=$(hostname)

cat > /etc/etcd/etcd.config.yml << EOF
name: '${NODE_NAME}'
data-dir: /var/lib/etcd
wal-dir: /var/lib/etcd/wal
snapshot-count: 5000
heartbeat-interval: 100
election-timeout: 1000
quota-backend-bytes: 0
listen-peer-urls: 'https://${NODE_IP}:${ETCD_PEER_PORT}'
listen-client-urls: 'https://${NODE_IP}:${ETCD_CLIENT_PORT},http://127.0.0.1:${ETCD_CLIENT_PORT}'
max-snapshots: 3
max-wals: 5
initial-advertise-peer-urls: 'https://${NODE_IP}:${ETCD_PEER_PORT}'
advertise-client-urls: 'https://${NODE_IP}:${ETCD_CLIENT_PORT}'
initial-cluster: '${ETCD_INITIAL_CLUSTER}'
initial-cluster-token: 'etcd-k8s-cluster'
initial-cluster-state: 'new'
strict-reconfig-check: false
enable-v2: true
enable-pprof: true
client-transport-security:
  cert-file: '/etc/kubernetes/pki/etcd/etcd.pem'
  key-file: '/etc/kubernetes/pki/etcd/etcd-key.pem'
  client-cert-auth: true
  trusted-ca-file: '/etc/kubernetes/pki/etcd/etcd-ca.pem'
  auto-tls: true
peer-transport-security:
  cert-file: '/etc/kubernetes/pki/etcd/etcd.pem'
  key-file: '/etc/kubernetes/pki/etcd/etcd-key.pem'
  peer-client-cert-auth: true
  trusted-ca-file: '/etc/kubernetes/pki/etcd/etcd-ca.pem'
  auto-tls: true
EOF
```

> 💡 三台 master 节点执行完全相同的命令，`NODE_IP=$(hostname -I | awk '{print $1}')` 和 `NODE_NAME=$(hostname)` 会自动获取各自的值，heredoc 中的 `${NODE_IP}`、`${NODE_NAME}` 写入时展开成本机实际值。

### 5.3 创建 etcd systemd 服务

```bash
cat > /usr/lib/systemd/system/etcd.service << 'EOF'
[Unit]
Description=Etcd Service
Documentation=https://coreos.com/etcd/docs/latest/
After=network.target

[Service]
Type=notify
ExecStart=/usr/local/bin/etcd --config-file=/etc/etcd/etcd.config.yml
Restart=on-failure
RestartSec=10
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
Alias=etcd3.service
EOF
```

### 5.4 创建数据目录

```bash
mkdir -p /var/lib/etcd/wal
chmod 700 /var/lib/etcd
```

> 📌 containerd 已在 2.5 节启动。etcd 和其他服务将在第 7 章末尾统一 `daemon-reload` 并按依赖顺序启动。

> **⚠️ 注意**: etcd 集群初始化的 `initial-cluster-state: new` 要求所有节点同时启动或依次启动等待 peer 连接。如果某个节点启动失败，确保数据目录为空再重试。

### 5.5 验证 etcd 集群

```bash
# 查看集群成员
etcdctl member list \
  --cacert=/etc/etcd/ssl/etcd-ca.pem \
  --cert=/etc/etcd/ssl/etcd.pem \
  --key=/etc/etcd/ssl/etcd-key.pem

# 查看集群状态
etcdctl endpoint status \
  --endpoints=${ETCD_ENDPOINTS} \
  --cacert=/etc/etcd/ssl/etcd-ca.pem \
  --cert=/etc/etcd/ssl/etcd.pem \
  --key=/etc/etcd/ssl/etcd-key.pem
```

**使用表格格式输出（更直观）**:
```bash
export ETCDCTL_API=3
etcdctl --endpoints="${ETCD_ENDPOINTS}" \
  --cacert=/etc/kubernetes/pki/etcd/etcd-ca.pem \
  --cert=/etc/kubernetes/pki/etcd/etcd.pem \
  --key=/etc/kubernetes/pki/etcd/etcd-key.pem \
  endpoint status --write-out=table
```

![etcd 集群状态示例（endpoint status --write-out=table）](images/etcd-status.png)

**预期输出示例**:
```
https://10.0.0.193:2379, 1a04e667bab2375f, 3.7.1, 9.2 MB, 4.6 MB, 50%, 2.1 GB, false
https://10.0.0.194:2379, dacf5b47e37ed718, 3.7.1, 8.9 MB, 4.6 MB, 49%, 2.1 GB, false
https://10.0.0.195:2379, a954eed09cea3702, 3.7.1, 9.2 MB, 4.6 MB, 50%, 2.1 GB, true  ← leader
```

---

## 6. 部署 Master 组件（3 个 master 节点）

### 6.1 创建 kubeconfig 文件

```bash
cd /etc/kubernetes

# 辅助函数：快速创建 kubeconfig
create_kubeconfig() {
  local user=$1 cert=$2 key=$3 output=$4
  kubectl config set-cluster kubernetes \
    --certificate-authority=pki/kubernetes-ca.pem \
    --embed-certs=true \
    --server=${APISERVER_URL} \
    --kubeconfig=${output}
  kubectl config set-credentials ${user} \
    --client-certificate=${cert} \
    --client-key=${key} \
    --embed-certs=true \
    --kubeconfig=${output}
  kubectl config set-context default \
    --cluster=kubernetes \
    --user=${user} \
    --kubeconfig=${output}
  kubectl config use-context default --kubeconfig=${output}
}

# create_kubeconfig <用户名> <客户端证书> <客户端私钥> <输出 kubeconfig>
# 组件 kubeconfig
create_kubeconfig \
  system:kube-controller-manager \
  pki/controller-manager.pem \
  pki/controller-manager-key.pem \
  controller-manager.kubeconfig
create_kubeconfig \
  system:kube-scheduler \
  pki/scheduler.pem \
  pki/scheduler-key.pem \
  scheduler.kubeconfig
create_kubeconfig \
  admin \
  pki/admin.pem \
  pki/admin-key.pem \
  admin.kubeconfig

# 管理员复制到 HOME
mkdir -p ~/.kube
cp admin.kubeconfig ~/.kube/config
```

### 6.2 kube-apiserver systemd 服务

> **变量说明**: `--advertise-address` 使用本机变量 `NODE_IP`（每台节点自动获取各自 IP），`--etcd-servers` 和 `--service-cluster-ip-range` 可在顶部部署变量中统一修改。

```bash
# 获取本机 IP（与 5.2 一致，每台节点自动取各自的值）
NODE_IP=$(hostname -I | awk '{print $1}')

cat > /usr/lib/systemd/system/kube-apiserver.service << EOF
[Unit]
Description=Kubernetes API Server
Documentation=https://github.com/kubernetes/kubernetes
After=network.target

[Service]
ExecStart=/usr/local/bin/kube-apiserver \\
  --v=2  \\
  --allow-privileged=true  \\
  --bind-address=0.0.0.0  \\
  --secure-port=${APISERVER_PORT}  \\
  --advertise-address=${NODE_IP} \\
  --service-cluster-ip-range=${SERVICE_CIDR}  \\
  --service-node-port-range=${SERVICE_NODE_PORT_RANGE}  \\
  --etcd-servers=${ETCD_ENDPOINTS} \\
  --etcd-cafile=/etc/etcd/ssl/etcd-ca.pem  \\
  --etcd-certfile=/etc/etcd/ssl/etcd.pem  \\
  --etcd-keyfile=/etc/etcd/ssl/etcd-key.pem  \\
  --client-ca-file=/etc/kubernetes/pki/kubernetes-ca.pem  \\
  --tls-cert-file=/etc/kubernetes/pki/apiserver.pem  \\
  --tls-private-key-file=/etc/kubernetes/pki/apiserver-key.pem  \\
  --kubelet-client-certificate=/etc/kubernetes/pki/apiserver.pem  \\
  --kubelet-client-key=/etc/kubernetes/pki/apiserver-key.pem  \\
  --service-account-key-file=/etc/kubernetes/pki/sa.pub  \\
  --service-account-signing-key-file=/etc/kubernetes/pki/sa.key  \\
  --service-account-issuer=https://kubernetes.default.svc.${CLUSTER_DOMAIN} \\
  --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname  \\
  --enable-admission-plugins=NamespaceLifecycle,LimitRanger,ServiceAccount,DefaultStorageClass,DefaultTolerationSeconds,NodeRestriction,ResourceQuota  \\
  --authorization-mode=Node,RBAC  \\
  --enable-bootstrap-token-auth=true  \\
  --requestheader-client-ca-file=/etc/kubernetes/pki/front-proxy-ca.pem  \\
  --proxy-client-cert-file=/etc/kubernetes/pki/front-proxy-client.pem  \\
  --proxy-client-key-file=/etc/kubernetes/pki/front-proxy-client-key.pem  \\
  --requestheader-allowed-names=front-proxy-client  \\
  --requestheader-group-headers=X-Remote-Group  \\
  --requestheader-extra-headers-prefix=X-Remote-Extra-  \\
  --requestheader-username-headers=X-Remote-User

Restart=on-failure
RestartSec=10s
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
EOF
```

> **提示**: 使用 `<< EOF`（不带引号）确保 `${}` 变量被展开。`NODE_IP=$(hostname -I | awk '{print $1}')` 自动获取本机 IP，写入时 `${NODE_IP}` 展开为实际 IP。

### 6.3 kube-controller-manager systemd 服务

```bash
cat > /usr/lib/systemd/system/kube-controller-manager.service << EOF
[Unit]
Description=Kubernetes Controller Manager
Documentation=https://github.com/kubernetes/kubernetes
After=network.target

[Service]
ExecStart=/usr/local/bin/kube-controller-manager \\
  --v=2 \\
  --bind-address=127.0.0.1 \\
  --root-ca-file=/etc/kubernetes/pki/kubernetes-ca.pem \\
  --cluster-signing-cert-file=/etc/kubernetes/pki/kubernetes-ca.pem \\
  --cluster-signing-key-file=/etc/kubernetes/pki/kubernetes-ca-key.pem \\
  --service-account-private-key-file=/etc/kubernetes/pki/sa.key \\
  --kubeconfig=/etc/kubernetes/controller-manager.kubeconfig \\
  --leader-elect=true \\
  --use-service-account-credentials=true \\
  --node-monitor-grace-period=40s \\
  --node-monitor-period=5s \\
  --controllers=*,bootstrapsigner,tokencleaner \\
  --allocate-node-cidrs=true \\
  --cluster-cidr=${POD_CIDR} \\
  --requestheader-client-ca-file=/etc/kubernetes/pki/front-proxy-ca.pem \\
  --node-cidr-mask-size=24

Restart=always
RestartSec=10s

[Install]
WantedBy=multi-user.target
EOF
```

### 6.4 kube-scheduler systemd 服务

```bash
cat > /usr/lib/systemd/system/kube-scheduler.service << 'EOF'
[Unit]
Description=Kubernetes Scheduler
Documentation=https://github.com/kubernetes/kubernetes
After=network.target

[Service]
ExecStart=/usr/local/bin/kube-scheduler \
  --v=2 \
  --bind-address=127.0.0.1 \
  --leader-elect=true \
  --kubeconfig=/etc/kubernetes/scheduler.kubeconfig

Restart=always
RestartSec=10s

[Install]
WantedBy=multi-user.target
EOF
```

---

## 7. 部署 kubelet 和 kube-proxy（所有节点）

### 7.1 创建 kubelet 配置文件

**所有节点** (`/etc/kubernetes/kubelet-conf.yml`):

```bash
cat > /etc/kubernetes/kubelet-conf.yml << EOF
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
cgroupDriver: systemd
containerRuntimeEndpoint: unix:///run/containerd/containerd.sock
clusterDNS:
  - ${CLUSTER_DNS_IP}
clusterDomain: ${CLUSTER_DOMAIN}
maxPods: 110
rotateCertificates: true
serializeImagePulls: true
evictionHard:
  imagefs.available: 15%
  memory.available: 100Mi
  nodefs.available: 10%
  nodefs.inodesFree: 5%
containerLogMaxSize: 10Mi
containerLogMaxFiles: 5
EOF
```

### 7.2 创建 bootstrap kubeconfig（所有节点）

```bash
cd /etc/kubernetes
kubectl config set-cluster kubernetes \
  --certificate-authority=pki/kubernetes-ca.pem \
  --embed-certs=true \
  --server=${APISERVER_URL} \
  --kubeconfig=bootstrap-kubelet.kubeconfig

kubectl config set-credentials kubelet-bootstrap \
  --token=c8ad9c.2e4d610cf3e7426e \
  --kubeconfig=bootstrap-kubelet.kubeconfig

kubectl config set-context default \
  --cluster=kubernetes \
  --user=kubelet-bootstrap \
  --kubeconfig=bootstrap-kubelet.kubeconfig

kubectl config use-context default \
  --kubeconfig=bootstrap-kubelet.kubeconfig
```

### 7.3 创建 kubelet systemd 服务

```bash
cat > /usr/lib/systemd/system/kubelet.service << 'EOF'
[Unit]
Description=Kubernetes Kubelet
Documentation=https://github.com/kubernetes/kubernetes

[Service]
ExecStart=/usr/local/bin/kubelet \
  --bootstrap-kubeconfig=/etc/kubernetes/bootstrap-kubelet.kubeconfig  \
  --kubeconfig=/etc/kubernetes/kubelet.kubeconfig \
  --config=/etc/kubernetes/kubelet-conf.yml \
  --node-labels=node.kubernetes.io/node=
[Install]
WantedBy=multi-user.target
EOF
```

### 7.4 创建 kube-proxy 配置文件（所有节点）

```bash
cat > /etc/kubernetes/kube-proxy.yaml << EOF
apiVersion: kubeproxy.config.k8s.io/v1alpha1
kind: KubeProxyConfiguration
bindAddress: 0.0.0.0
clientConnection:
  kubeconfig: /etc/kubernetes/kube-proxy.kubeconfig
clusterCIDR: ${POD_CIDR}
mode: "ipvs"
ipvs:
  scheduler: "rr"
  syncPeriod: 30s
  minSyncPeriod: 5s
iptables:
  masqueradeBit: 14
  syncPeriod: 30s
EOF
```

### 7.5 创建 kube-proxy kubeconfig

```bash
cd /etc/kubernetes
kubectl config set-cluster kubernetes \
  --certificate-authority=pki/kubernetes-ca.pem \
  --embed-certs=true \
  --server=${APISERVER_URL} \
  --kubeconfig=kube-proxy.kubeconfig

kubectl config set-credentials kube-proxy \
  --client-certificate=pki/kube-proxy.pem \
  --client-key=pki/kube-proxy-key.pem \
  --embed-certs=true \
  --kubeconfig=kube-proxy.kubeconfig

kubectl config set-context default \
  --cluster=kubernetes \
  --user=kube-proxy \
  --kubeconfig=kube-proxy.kubeconfig

kubectl config use-context default \
  --kubeconfig=kube-proxy.kubeconfig
```

### 7.6 创建 kube-proxy systemd 服务

```bash
cat > /usr/lib/systemd/system/kube-proxy.service << EOF
[Unit]
Description=Kubernetes Kube Proxy
Documentation=https://github.com/kubernetes/kubernetes
After=network.target

[Service]
ExecStart=/usr/local/bin/kube-proxy \\
  --config=/etc/kubernetes/kube-proxy.yaml \\
  --v=2
Restart=always
RestartSec=10s

[Install]
WantedBy=multi-user.target
EOF
```

### 7.7 统一启动所有服务

> 所有 service 文件已在前序章节创建完毕，此处统一 `daemon-reload` 并按依赖顺序启动：

```bash
systemctl daemon-reload

# 第一层：容器运行时（2.5 节已启动）
# containerd ✓

# 第二层：数据存储
systemctl enable etcd --now
echo "等待 etcd 集群就绪..."
sleep 10
etcdctl endpoint health \
  --endpoints=${ETCD_ENDPOINTS} \
  --cacert=/etc/etcd/ssl/etcd-ca.pem \
  --cert=/etc/etcd/ssl/etcd.pem \
  --key=/etc/etcd/ssl/etcd-key.pem

# 第三层：Master 控制平面
systemctl enable kube-apiserver kube-controller-manager kube-scheduler --now
echo "等待 API Server 就绪..."
until kubectl get --raw /healthz 2>/dev/null; do sleep 3; done

# 创建 Bootstrap Token（kubelet TLS 引导依赖此 Secret，必须在 kubelet 启动前创建）
cat > /etc/kubernetes/bootstrap.secret.yaml << 'EOF'
apiVersion: v1
kind: Secret
metadata:
  name: bootstrap-token-c8ad9c
  namespace: kube-system
type: bootstrap.kubernetes.io/token
stringData:
  description: "The default bootstrap token generated by 'kubelet '."
  token-id: c8ad9c
  token-secret: 2e4d610cf3e7426e
  usage-bootstrap-authentication: "true"
  usage-bootstrap-signing: "true"
  auth-extra-groups:  system:bootstrappers:default-node-token,system:bootstrappers:worker,system:bootstrappers:ingress

---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: kubelet-bootstrap
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:node-bootstrapper
subjects:
- apiGroup: rbac.authorization.k8s.io
  kind: Group
  name: system:bootstrappers:default-node-token
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: node-autoapprove-bootstrap
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:certificates.k8s.io:certificatesigningrequests:nodeclient
subjects:
- apiGroup: rbac.authorization.k8s.io
  kind: Group
  name: system:bootstrappers:default-node-token
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: node-autoapprove-certificate-rotation
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:certificates.k8s.io:certificatesigningrequests:selfnodeclient
subjects:
- apiGroup: rbac.authorization.k8s.io
  kind: Group
  name: system:nodes
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  annotations:
    rbac.authorization.kubernetes.io/autoupdate: "true"
  labels:
    kubernetes.io/bootstrapping: rbac-defaults
  name: system:kube-apiserver-to-kubelet
rules:
  - apiGroups:
      - ""
    resources:
      - nodes/proxy
      - nodes/stats
      - nodes/log
      - nodes/spec
      - nodes/metrics
    verbs:
      - "*"
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: system:kube-apiserver
  namespace: ""
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:kube-apiserver-to-kubelet
subjects:
  - apiGroup: rbac.authorization.k8s.io
    kind: User
    name: kube-apiserver
EOF

kubectl apply -f /etc/kubernetes/bootstrap.secret.yaml

# 第四层：Node 组件
systemctl enable kubelet kube-proxy --now

# 验证
systemctl status etcd kube-apiserver kube-controller-manager kube-scheduler kubelet kube-proxy --no-pager
```

### 7.8 批准 CSR 请求（在 master 上）

```bash
# 查看待审批的 CSR
kubectl get csr

# 批准所有 Pending 的 CSR
kubectl get csr | grep Pending | awk '{print $1}' | xargs kubectl certificate approve
```

---

## 8. 部署 Calico 网络（tigera-operator 方式）

### 8.1 下载 Calico manifest

> 在 deploy 目录（如 `/root/deploy`）下载官方 manifest。`tigera-operator.yaml` 必须用**含 CRD 的完整版**（下文 wget 的就是），否则 `custom-resources.yaml` 会报 "no matches for kind"。

```bash
wget https://v4.gh-proxy.org/https://raw.githubusercontent.com/projectcalico/calico/v3.32.0/manifests/tigera-operator.yaml
wget https://v4.gh-proxy.org/https://raw.githubusercontent.com/projectcalico/calico/v3.32.0/manifests/custom-resources.yaml
```

### 8.2 修改 Pod 网段

```bash
# 查看默认 cidr（Calico 默认 192.168.0.0/16）
grep -n 'cidr' custom-resources.yaml

# 替换为顶部部署变量的 POD 网段
sed -i "s#192.168.0.0/16#${POD_CIDR}#g" custom-resources.yaml
grep -n 'cidr' custom-resources.yaml   # 确认已改为 172.16.0.0/12
```

**修改效果示例**:

![Pod 网段修改效果示例](images/cidr-verify.png)

### 8.3 预拉取 Calico 镜像（所有节点）

> quay.io 国内访问慢，若 `ctr pull` 卡住，可改用 `quay.m.daocloud.io` 前缀拉取后打回原 tag，或用 docker save/import 方式导入。

```bash
ctr -n k8s.io images pull quay.io/tigera/operator:v1.42.0
ctr -n k8s.io images pull quay.io/calico/node:v3.32.0
ctr -n k8s.io images pull quay.io/calico/apiserver:v3.32.0
ctr -n k8s.io images pull quay.io/calico/kube-controllers:v3.32.0
ctr -n k8s.io images pull quay.io/calico/node-driver-registrar:v3.32.0
ctr -n k8s.io images pull quay.io/calico/goldmane:v3.32.0
ctr -n k8s.io images pull quay.io/calico/whisker-backend:v3.32.0
ctr -n k8s.io images pull quay.io/calico/cni:v3.32.0
ctr -n k8s.io images pull quay.io/calico/csi:v3.32.0
ctr -n k8s.io images pull quay.io/calico/pod2daemon-flexvol:v3.32.0
ctr -n k8s.io images pull quay.io/calico/typha:v3.32.0
```

**拉取输出示例**:

![Calico 镜像预拉取输出示例](images/calico-images.png)

### 8.4 部署 tigera-operator

```bash
kubectl create -f tigera-operator.yaml
kubectl get pods -n tigera-operator -w   # 等待 Running
```

### 8.5 创建 Calico Installation 资源

```bash
kubectl create -f custom-resources.yaml
kubectl get pods -n calico-system -w   # 等待全部 Running（约 5-10 分钟）
```

### 8.6 验证 Calico

```bash
kubectl get pods -n calico-system
kubectl get nodes -o wide  # 确认所有节点 Ready
kubectl describe pod <calico-apiserver-xxx> -n calico-system   # pod 名以实际为准
```

**验证输出示例**:

![Calico 验证输出示例](images/calico-verify.png)

---

## 9. 部署 CoreDNS

### 9.1 下载 CoreDNS 部署文件

> 在 deploy 目录（如 `/root/deploy`）执行：

```bash
wget https://v4.gh-proxy.org/https://raw.githubusercontent.com/coredns/deployment/refs/tags/coredns-1.14.0/kubernetes/coredns.yaml.sed
wget https://v4.gh-proxy.org/https://raw.githubusercontent.com/coredns/deployment/refs/tags/coredns-1.14.0/kubernetes/deploy.sh
```

### 9.2 生成 coredns.yaml

```bash
# 动态获取 DNS ClusterIP：kubernetes svc 的 ClusterIP 末尾补 0（.1 → .10）
# 也可直接使用部署变量 ${CLUSTER_DNS_IP}
CLUSTER_DNS_IP=`kubectl get svc | grep kubernetes | awk '{print $3}'`0

chmod +x deploy.sh
mv deploy.sh coredns_deploy.sh
./coredns_deploy.sh -s -i ${CLUSTER_DNS_IP} > coredns.yaml
```

### 9.3 修改副本数

```bash
# 将 replicas 改为 2（默认 1）
sed -i 's/replicas: 1/replicas: 2/' coredns.yaml    # 或 vim 修改
grep replicas coredns.yaml
```

**修改效果示例**:

![CoreDNS 副本数修改效果示例](images/coredns-replicas.png)

### 9.4 准备镜像（所有节点）

> 方式一：节点可直接访问 docker.io 时直接拉取：

```bash
ctr -n k8s.io images pull docker.io/coredns/coredns:1.8.0
```

> 方式二：先在能访问 docker.io 的机器上拉取导出，再导入各节点：

```bash
# 有网机器
docker pull coredns/coredns:1.8.0
docker save -o coredns-coredns-1.8.0.tar coredns/coredns:1.8.0

# 传到各节点后导入
ctr -n k8s.io images import coredns-coredns-1.8.0.tar
```

### 9.5 部署

```bash
kubectl apply -f coredns.yaml
```

### 9.6 验证 DNS

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl get svc -n kube-system kube-dns
```

**验证输出示例**:

![DNS 验证输出示例](images/dns-verify.png)

---

## 10. 集群验证

```bash
# 1. 节点状态
kubectl get nodes -o wide

# 2. 组件状态（componentstatuses 已废弃，改用健康检查接口）
kubectl get --raw /healthz
kubectl get --raw /readyz

# 3. 所有 Pod 状态
kubectl get pods -A -o wide

# 4. 集群信息
kubectl cluster-info

# 5. etcd 健康
etcdctl endpoint health \
  --endpoints=${ETCD_ENDPOINTS} \
  --cacert=/etc/etcd/ssl/etcd-ca.pem \
  --cert=/etc/etcd/ssl/etcd.pem \
  --key=/etc/etcd/ssl/etcd-key.pem
```

**验证输出示例（一）**:

![集群验证输出示例（一）](images/cluster-verify-2.png)

**验证输出示例（二）**:

![集群验证输出示例（二）](images/cluster-verify.png)

---

## 11. 集群清理

> 🔴 本节操作为不可逆的集群销毁，执行前务必确认数据已备份。

### 11.1 移除工作负载与节点

```bash
# 驱逐所有 Pod
kubectl drain <node-name> --delete-emptydir-data --force --ignore-daemonsets

# 删除节点
kubectl delete node <node-name>

# 查看剩余节点
kubectl get nodes
```

### 11.2 停止所有 K8s 服务（所有节点）

```bash
systemctl stop kubelet kube-proxy
systemctl disable kubelet kube-proxy
```

Master 节点额外停止：

```bash
systemctl stop kube-apiserver kube-controller-manager kube-scheduler etcd
systemctl disable kube-apiserver kube-controller-manager kube-scheduler etcd
```

停止容器运行时：

```bash
systemctl stop containerd
systemctl disable containerd
```

### 11.3 清理数据目录（所有节点）

```bash
# 停止所有容器
crictl stop $(crictl ps -aq) 2>/dev/null
crictl rm $(crictl ps -aq) 2>/dev/null

# 清理 K8s 数据
rm -rf /var/lib/kubelet/
rm -rf /var/lib/calico/

# Master 额外清理 etcd
rm -rf /var/lib/etcd/

# 清理容器运行时数据
rm -rf /var/lib/containerd/
```

### 11.4 清理网络配置

```bash
# 清理 iptables 规则
iptables -F && iptables -t nat -F && iptables -t mangle -F
iptables -X && iptables -t nat -X && iptables -t mangle -X

# 清理 IPVS（如果使用 ipvs 模式）
ipvsadm --clear 2>/dev/null

# 删除 CNI 网络配置
rm -rf /etc/cni/net.d/*
rm -rf /var/lib/cni/

# 删除虚拟网卡
ip link delete cni0 2>/dev/null
ip link delete flannel.1 2>/dev/null
ip link delete kube-ipvs0 2>/dev/null
ip link delete tunl0 2>/dev/null
ip link delete vxlan.calico 2>/dev/null
```

### 11.5 删除配置与二进制

```bash
# 删除配置文件
rm -rf /etc/kubernetes/
rm -rf /etc/etcd/
rm -rf /etc/containerd/
rm -rf /etc/cni/
rm -rf /etc/crictl.yaml

# 删除 systemd 服务文件
rm -f /usr/lib/systemd/system/kube*.service
rm -f /usr/lib/systemd/system/etcd.service
rm -f /etc/systemd/system/containerd.service
systemctl daemon-reload

# 删除二进制文件
rm -f /usr/local/bin/kube*
rm -f /usr/local/bin/etcd*
rm -f /usr/local/bin/containerd*
rm -f /usr/local/bin/runc
rm -f /usr/local/bin/crictl
rm -f /usr/bin/crictl

# 删除 CNI 插件
rm -rf /opt/cni/bin/
```

### 11.6 还原系统配置

```bash
# 移除内核模块加载配置
rm -f /etc/modules-load.d/kubernetes.conf

# 移除 sysctl 配置
rm -f /etc/sysctl.d/kubernetes.conf
rm -f /etc/sysctl.d/99-kubernetes-cri.conf
sysctl --system

# 清理 hosts 条目（手动编辑 /etc/hosts，删除 K8s 相关行）
sed -i '/kubernetes-master\|kubernetes-node/d' /etc/hosts

# 重启确保所有配置生效
reboot
```

---

## 附录 A: 端口一览

| 端口 | 协议 | 组件 | 用途 |
|------|------|------|------|
| 2379 | TCP | etcd | Client 通信 |
| 2380 | TCP | etcd | Peer 通信 |
| 6443 | TCP | kube-apiserver | API Server |
| 10248 | TCP | kubelet | Healthz |
| 10249 | TCP | kube-proxy | Metrics |
| 10250 | TCP | kubelet | API (HTTPS) |
| 10256 | TCP | kube-proxy | Healthz |
| 30000-32767 | TCP/UDP | kube-proxy | NodePort |

## 附录 B: docker 与 crictl 命令对照

> containerd 使用 `crictl` 作为容器管理 CLI，语法与 `docker` 不同。常用操作对照如下：

| 操作 | docker 命令 | crictl 命令 |
|------|-----------|------------|
| 查看镜像 | `docker images` | `crictl images` |
| 拉取镜像 | `docker pull <image>` | `ctr -n k8s.io images pull <image>` |
| 删除镜像 | `docker rmi <id>` | `crictl rmi <id>` |
| 查看容器 | `docker ps` | `crictl ps` |
| 查看所有容器 | `docker ps -a` | `crictl ps -a` |
| 启动容器 | `docker start <id>` | `crictl start <id>` |
| 停止容器 | `docker stop <id>` | `crictl stop <id>` |
| 删除容器 | `docker rm <id>` | `crictl rm <id>` |
| 查看日志 | `docker logs <id>` | `crictl logs <id>` |
| 进入容器 | `docker exec -it <id> sh` | `crictl exec -it <id> sh` |
| 查看 Pod | `docker inspect <id>` | `crictl inspect <id>` |
| 容器资源 | `docker stats` | `crictl stats` |
| 查看运行时信息 | `docker info` | `crictl info` |
| 导入镜像 | `docker load -i <file>` | `ctr -n k8s.io images import <file>` |
| 导出镜像 | `docker save <image> -o <file>` | `ctr -n k8s.io images export <file> <image>` |
| 查看 Pod | 无 | `crictl pods` |
| 运行临时容器 | `docker run --rm <image>` | `crictl runp` + `crictl create` + `crictl start` |

> **注意**: `crictl` 操作的是 **Kubernetes Pod 级别**，而 `docker` 操作的是容器级别。`ctr` 是 containerd 原生 CLI，操作 `k8s.io` namespace 可以管理 K8s 相关资源。

## 附录 C: kubectl 常用命令速查

| 场景 | 命令 |
|------|------|
| 查看节点 | `kubectl get nodes -o wide` |
| 查看所有 Pod | `kubectl get pods -A -o wide` |
| 查看指定命名空间 Pod | `kubectl get pods -n kube-system` |
| 查看所有 Service | `kubectl get svc -A` |
| 查看 Pod 详情 | `kubectl describe pod <name> -n <ns>` |
| 查看 Pod 日志 | `kubectl logs <pod> -n <ns>` |
| 查看最近事件 | `kubectl get events -A --sort-by=.lastTimestamp` |
| 进入 Pod | `kubectl exec -it <pod> -n <ns> -- sh` |
| 应用 YAML | `kubectl apply -f <file>` |
| 删除资源 | `kubectl delete -f <file>` |
| 查看 CSR 请求 | `kubectl get csr` |
| 批准 CSR | `kubectl certificate approve <csr-name>` |
| 查看 ConfigMap | `kubectl get cm -A` |
| 查看 CRD | `kubectl get crd` |
| 集群信息 | `kubectl cluster-info` |
| 组件状态 | `kubectl get --raw /healthz && kubectl get --raw /readyz` |
| 标签过滤 | `kubectl get pods -n calico-system -l k8s-app=calico-node` |
| 查看资源 YAML | `kubectl get <resource> <name> -o yaml` |
| 滚动重启 | `kubectl rollout restart deployment/<name> -n <ns>` |
| 污点容忍查看 | `kubectl describe node <name> | grep Taints` |
| 强制删除 Pod | `kubectl delete pod <name> -n <ns> --force --grace-period=0` |

## 附录 D: 集群巡检命令手册

### D.1 节点检查

```bash
# 节点状态
kubectl get nodes -o wide

# 节点详情（含污点、条件）
kubectl describe node <node-name> | grep -E -A5 "Conditions|Taints|Capacity|Allocatable"

# 节点资源使用
kubectl top nodes
```

### D.2 控制平面检查

```bash
# 组件状态
kubectl get --raw /healthz
kubectl get --raw /readyz

# etcd 集群状态
etcdctl endpoint status \
  --endpoints=${ETCD_ENDPOINTS} \
  --cacert=/etc/etcd/ssl/etcd-ca.pem \
  --cert=/etc/etcd/ssl/etcd.pem \
  --key=/etc/etcd/ssl/etcd-key.pem

# etcd 健康
etcdctl endpoint health \
  --endpoints=${ETCD_ENDPOINTS} \
  --cacert=/etc/etcd/ssl/etcd-ca.pem \
  --cert=/etc/etcd/ssl/etcd.pem \
  --key=/etc/etcd/ssl/etcd-key.pem

# API Server 健康
kubectl get --raw /healthz
kubectl get --raw /readyz
```

### D.3 Pod 检查

```bash
# 全部 Pod 概览
kubectl get pods -A -o wide

# 非 Running Pod
kubectl get pods -A --field-selector=status.phase!=Running

# 有重启记录的 Pod
kubectl get pods -A | awk '$5>0'

# Calico 组件状态
kubectl get pods -n calico-system -o wide

# CoreDNS
kubectl get pods -n kube-system -l k8s-app=kube-dns

# 最近事件（排序）
kubectl get events -A --sort-by=.lastTimestamp | tail -30
```

### D.4 网络检查

```bash
# Service 和 Endpoint
kubectl get svc,ep -A

# Calico IP Pool
kubectl get ippool.crd.projectcalico.org -o yaml | grep -E -A5 "cidr|encapsulation"

# Calico Node 状态
kubectl get caliconodestatuses.crd.projectcalico.org

# 测试 DNS 解析
kubectl run -it --rm dns-test --image=busybox:1.28 --restart=Never -- nslookup kubernetes.default
```

### D.5 资源与容量

```bash
# 集群资源总量
kubectl describe nodes | grep -A5 "Allocated resources"

# PV/PVC
kubectl get pv,pvc -A
```

### D.6 证书有效期

```bash
# 查看 apiserver 证书到期时间
openssl x509 -in /etc/kubernetes/pki/apiserver.pem -noout -dates

# 查看 etcd 证书到期时间
openssl x509 -in /etc/etcd/ssl/etcd.pem -noout -dates

# 批量检查所有证书
for cert in /etc/kubernetes/pki/*.pem /etc/etcd/ssl/*.pem; do
  echo "=== $cert ==="
  openssl x509 -in $cert -noout -subject -dates 2>/dev/null
done
```

### D.7 systemd 服务状态

```bash
systemctl status containerd --no-pager -l
systemctl status etcd --no-pager -l
systemctl status kube-apiserver --no-pager -l
systemctl status kube-controller-manager --no-pager -l
systemctl status kube-scheduler --no-pager -l
systemctl status kubelet --no-pager -l
systemctl status kube-proxy --no-pager -l
```

## 附录 E: 常见问题

1. **CoreDNS 镜像拉取失败**: 国内无法访问 docker.io，需要手动导入镜像或配置镜像加速
2. **Calico Pod Sandbox 创建失败**: 日志显示 `stat /var/lib/calico/nodename: no such file or directory`，calico-node 初始化完成后会自动恢复
3. **etcd 启动失败**: 检查 `initial-cluster-state` 和数据目录是否匹配
4. **Worker 节点 NotReady**: 可能未为 worker 节点安装 CNI 插件和批准 CSR
