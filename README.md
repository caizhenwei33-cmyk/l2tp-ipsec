# L2TP/IPSec VPN Setup Tutorial
# L2TP/IPSec VPN 搭建教程

> **Complete guide to setting up an L2TP/IPSec VPN server with StrongSwan + xl2tpd —原理、部署、客户端配置与排错**
>
> 使用 StrongSwan + xl2tpd 搭建 L2TP/IPSec VPN 服务器的完整教程，包含 Docker 和原生两种部署方式

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 📖 目录 | Table of Contents

- [📖 目录 | Table of Contents](#-目录--table-of-contents)
- [📌 概述 | Overview](#-概述--overview)
- [🔬 原理讲解 | How It Works](#-原理讲解--how-it-works)
  - [L2TP (Layer 2 Tunneling Protocol)](#l2tp-layer-2-tunneling-protocol)
  - [IPSec (Internet Protocol Security)](#ipsec-internet-protocol-security)
  - [L2TP over IPSec 数据流](#l2tp-over-ipsec-数据流)
- [⚙️ 前提条件 | Prerequisites](#️-前提条件--prerequisites)
- [🐧 原生部署 | Native Deployment](#-原生部署-native-deployment)
  - [步骤一：安装依赖软件](#步骤一安装依赖软件)
  - [步骤二：配置 IPSec (StrongSwan)](#步骤二配置-ipsec-strongswan)
  - [步骤三：配置 L2TP (xl2tpd)](#步骤三配置-l2tp-xl2tpd)
  - [步骤四：配置 PPP 选项](#步骤四配置-ppp-选项)
  - [步骤五：配置防火墙与 IP 转发](#步骤五配置防火墙与-ip-转发)
  - [步骤六：启动服务](#步骤六启动服务)
  - [步骤七：添加 VPN 用户](#步骤七添加-vpn-用户)
- [🐳 Docker 部署 | Docker Deployment](#-docker-部署--docker-deployment)
  - [使用 docker-compose 部署](#使用-docker-compose-部署)
  - [环境变量说明](#环境变量说明)
- [📱 客户端配置 | Client Configuration](#-客户端配置-client-configuration)
  - [Windows](#windows)
  - [macOS](#macos)
  - [Linux](#linux)
  - [iOS / Android](#ios--android)
  - [路由器（OpenWrt / RouterOS）](#路由器openwrt--routeros)
- [📋 常用命令 | Common Commands](#-常用命令--common-commands)
- [🔒 安全加固 | Security Hardening](#-安全加固-security-hardening)
- [❓ 常见问题 | FAQ](#-常见问题--faq)
- [📚 参考资料 | References](#-参考资料--references)

---

## 📌 概述 | Overview

### 中文

**L2TP/IPSec** 是一种结合了 L2TP（二层隧道协议）和 IPSec（互联网安全协议）的 VPN 解决方案。L2TP 负责建立隧道和承载数据，IPSec 负责加密和认证，两者结合提供了一种安全可靠的远程访问方式。

**为什么选择 L2TP/IPSec？**

- ✅ **广泛兼容** — 几乎所有的操作系统和移动设备原生支持，无需安装额外客户端
- ✅ **成熟稳定** — 存在时间长，经过大量安全审计
- ✅ **易于部署** — 配置相对简单，服务器端软件成熟
- ⚠️ **安全性** — 虽然被广泛使用，但部分专家推荐更现代的协议（如 WireGuard）

### English

**L2TP/IPSec** is a VPN solution combining L2TP (Layer 2 Tunneling Protocol) and IPSec (Internet Protocol Security). L2TP handles tunnel establishment and data encapsulation, while IPSec provides encryption and authentication — together offering a secure remote access solution.

**Why L2TP/IPSec?**

- ✅ **Wide compatibility** — Natively supported on almost all operating systems and mobile devices, no additional client needed
- ✅ **Mature & stable** — Long-standing, well-audited protocol
- ✅ **Easy to deploy** — Server software is mature and configuration is straightforward
- ⚠️ **Security** — While widely used, some experts recommend more modern protocols (e.g., WireGuard)

---

## 🔬 原理讲解 | How It Works

### L2TP (Layer 2 Tunneling Protocol)

#### 中文

L2TP 基于 PPP（点对点协议），在 IP 网络上封装 PPP 帧。它本身**不提供任何加密或认证**，只是建立隧道。

**L2TP 的工作流程：**

1. 客户端和服务器建立 L2TP 控制连接（使用 UDP 1701 端口）
2. 通过控制连接协商会话参数
3. 建立 L2TP 数据隧道
4. PPP 帧通过隧道传输

L2TP 数据包结构：
```
[IP Header] [UDP Header (src:random, dst:1701)] [L2TP Header] [PPP Frame] [Payload]
```

#### English

L2TP is based on PPP (Point-to-Point Protocol) and encapsulates PPP frames over IP networks. It **does NOT provide encryption or authentication** by itself — it only establishes tunnels.

**L2TP Workflow:**

1. Client and server establish an L2TP control connection (UDP port 1701)
2. Session parameters are negotiated over the control connection
3. L2TP data tunnel is established
4. PPP frames are transmitted through the tunnel

L2TP packet structure:
```
[IP Header] [UDP Header (src:random, dst:1701)] [L2TP Header] [PPP Frame] [Payload]
```

### IPSec (Internet Protocol Security)

#### 中文

IPSec 为 L2TP 提供加密和认证。通常使用 **IKEv1**（Internet Key Exchange version 1）进行密钥协商，使用 **ESP**（Encapsulating Security Payload）进行数据加密。

**IPSec 关键组件：**

| 组件 | 说明 |
|------|------|
| IKE | 密钥交换协议，协商加密算法和密钥 |
| ESP | 封装安全载荷，提供加密和完整性校验 |
| AH | 认证头（L2TP/IPSec 通常不使用） |
| SA | 安全关联（Security Association），协商后的安全参数集合 |

**认证方式：**

| 方式 | 说明 | 推荐 |
|------|------|------|
| PSK (Pre-Shared Key) | 预共享密钥，最简单 | 小规模部署 |
| Certificate | 证书认证，更安全 | 企业部署 |
| EAP | 扩展认证协议，支持多种认证方式 | 企业环境 |

**加密算法选项：**

| 算法 | 安全性 | 性能 |
|------|--------|------|
| AES-128-CBC | ✅ 安全 | ✅ 较快 |
| AES-256-CBC | ✅ ✅ 非常安全 | ⚠️ 稍慢 |
| AES-128-GCM | ✅ ✅ 安全+认证 | ✅ ✅ 最快 |
| 3DES | ❌ 不安全 | ❌ 慢 |
| Blowfish | ⚠️ 可用 | ✅ 快 |

> **推荐**：AES-256-CBC + SHA256 + DH Group 14 (modp2048)

#### English

IPSec provides encryption and authentication for L2TP. It typically uses **IKEv1** (Internet Key Exchange version 1) for key negotiation and **ESP** (Encapsulating Security Payload) for data encryption.

**IPSec Key Components:**

| Component | Description |
|-----------|-------------|
| IKE | Key exchange protocol, negotiates encryption algorithms and keys |
| ESP | Encapsulating Security Payload, provides encryption and integrity |
| AH | Authentication Header (not typically used with L2TP/IPSec) |
| SA | Security Association, the set of negotiated security parameters |

**Authentication Methods:**

| Method | Description | Recommended |
|--------|-------------|-------------|
| PSK (Pre-Shared Key) | Simple shared secret | Small deployments |
| Certificate | Certificate-based, more secure | Enterprise |
| EAP | Extensible Authentication Protocol | Enterprise |

> **Recommended**: AES-256-CBC + SHA256 + DH Group 14 (modp2048)

### L2TP over IPSec 数据流

#### 中文

完整的 L2TP/IPSec 数据流如下：

```
[原始数据包]
      ↓
[PPP 封装] — 添加 PPP 头部
      ↓
[L2TP 封装] — 添加 L2TP 头部（UDP 1701）
      ↓
[IPSec ESP 加密] — 加密整个 L2TP 包，添加 ESP 头部
      ↓
[IP 封装] — 添加外层 IP 头部（新源/目的 IP）
      ↓
[物理网络传输]
      ↓
[接收端] — 逐层解封装
```

#### English

Complete L2TP/IPSec data flow:

```
[Original Data Packet]
      ↓
[PPP Encapsulation] — Add PPP header
      ↓
[L2TP Encapsulation] — Add L2TP header (UDP 1701)
      ↓
[IPSec ESP Encryption] — Encrypt entire L2TP packet, add ESP header
      ↓
[IP Encapsulation] — Add outer IP header (new src/dst IP)
      ↓
[Physical Network Transmission]
      ↓
[Receiver] — Decapsulate layer by layer
```

---

## ⚙️ 前提条件 | Prerequisites

### 中文

| 条件 | 说明 |
|------|------|
| 操作系统 | Ubuntu 20.04+ / Debian 11+ / CentOS Stream 8+ |
| 内核支持 | Linux 内核已启用 IPSec（通常默认开启） |
| 网络 | 公网 IP（或 DDNS），UDP 端口 500、4500、1701 开放 |
| 防火墙 | 放开必要的端口（见下文） |
| 权限 | root 或 sudo 访问 |

**需要开放的端口：**

| 端口 | 协议 | 用途 |
|------|------|------|
| 500 | UDP | IKE (IPSec 密钥交换) |
| 4500 | UDP | IPSec NAT-T (穿越 NAT) |
| 1701 | UDP | L2TP 控制通道 |

### English

| Requirement | Description |
|-------------|-------------|
| OS | Ubuntu 20.04+ / Debian 11+ / CentOS Stream 8+ |
| Kernel | Linux kernel with IPSec support (usually enabled by default) |
| Network | Public IP (or DDNS), UDP ports 500, 4500, 1701 open |
| Firewall | Required ports open (see below) |
| Privilege | root or sudo access |

**Required open ports:**

| Port | Protocol | Purpose |
|------|----------|---------|
| 500 | UDP | IKE (IPSec key exchange) |
| 4500 | UDP | IPSec NAT-T (NAT traversal) |
| 1701 | UDP | L2TP control channel |

---

## 🐧 原生部署 | Native Deployment

以下配置在 **Ubuntu 22.04** 上测试通过。

### 步骤一：安装依赖软件

```bash
# Ubuntu / Debian
apt update
apt install -y strongswan strongswan-pki libcharon-extra-plugins \
                xl2tpd ppp lsof iptables

# CentOS / RHEL / Fedora
yum install -y strongswan xl2tpd ppp iptables-services
# 或
dnf install -y strongswan xl2tpd ppp iptables-services
```

### 步骤二：配置 IPSec (StrongSwan)

**配置文件：`/etc/ipsec.conf`**

```ini
config setup
    charondebug="ike 1, knl 1, cfg 1"
    uniqueids=no

conn %default
    ikelifetime=24h
    lifetime=8h
    rekeymargin=3m
    keyingtries=1
    keyexchange=ikev1
    authby=secret
    dpdaction=clear
    dpddelay=30s
    dpdtimeout=120s

conn L2TP-PSK
    left=%defaultroute
    leftid=SERVER_PUBLIC_IP
    leftsubnet=0.0.0.0/0
    leftprotoport=17/1701
    right=%any
    rightid=%any
    rightprotoport=17/%any
    type=transport
    auto=add
    ike=aes256-sha256-modp2048!
    esp=aes256-sha256!
```

> 将 `SERVER_PUBLIC_IP` 替换为服务器的公网 IP 或域名。

**预共享密钥文件：`/etc/ipsec.secrets`**

```ini
# /etc/ipsec.secrets
%any %any : PSK "your-very-strong-psk-key-here"
```

> ⚠️ 请将 `your-very-strong-psk-key-here` 替换为安全的随机字符串。建议使用 `openssl rand -base64 32` 生成。

### 步骤三：配置 L2TP (xl2tpd)

**配置文件：`/etc/xl2tpd/xl2tpd.conf`**

```ini
[global]
port = 1701
access control = no
auth file = /etc/ppp/chap-secrets

[lns default]
ip range = 192.168.42.10-192.168.42.100
local ip = 192.168.42.1
require chap = yes
refuse pap = yes
require authentication = yes
name = L2TP-VPN
pppoptfile = /etc/ppp/options.xl2tpd
length bit = yes
```

### 步骤四：配置 PPP 选项

**配置文件：`/etc/ppp/options.xl2tpd`**

```ini
ipcp-accept-local
ipcp-accept-remote
ms-dns 8.8.8.8
ms-dns 1.1.1.1
noccp
auth
crtscts
mtu 1400
mru 1400
nodefaultroute
debug
lock
proxyarp
connect-delay 5000
```

**VPN 用户账户：`/etc/ppp/chap-secrets`**

```ini
# /etc/ppp/chap-secrets
# username    server          password            IP addresses
"vpnuser"     L2TP-VPN        "StrongPassword123" *
"alice"       L2TP-VPN        "AliceSecret789"    *
"bob"         L2TP-VPN        "BobSecret456"      *
```

> 每行格式：用户名、服务名（必须与 xl2tpd.conf 中的 `name` 一致）、密码、允许的 IP（`*` 表示任意 IP）。

### 步骤五：配置防火墙与 IP 转发

```bash
# 启用 IP 转发
echo "net.ipv4.ip_forward = 1" >> /etc/sysctl.conf
sysctl -p

# 或者立即生效
sysctl -w net.ipv4.ip_forward=1

# 配置 iptables NAT (MASQUERADE) — 让 VPN 客户端能访问互联网
iptables -t nat -A POSTROUTING -s 192.168.42.0/24 -o eth0 -j MASQUERADE

# 放开防火墙端口
iptables -A INPUT -p udp --dport 500 -j ACCEPT
iptables -A INPUT -p udp --dport 4500 -j ACCEPT
iptables -A INPUT -p udp --dport 1701 -j ACCEPT
iptables -A FORWARD -s 192.168.42.0/24 -j ACCEPT
iptables -A FORWARD -d 192.168.42.0/24 -j ACCEPT

# 保存规则（Ubuntu）
apt install -y iptables-persistent
netfilter-persistent save

# 或使用 ip6tables 对 IPv6 也做类似配置
```

> **注意**：将 `eth0` 替换为服务器实际的外网网卡名称。可以通过 `ip route show default` 查找。

### 步骤六：启动服务

```bash
# 重启服务
systemctl restart strongswan-starter
systemctl restart xl2tpd

# 设置开机自启
systemctl enable strongswan-starter xl2tpd

# 检查服务状态
systemctl status strongswan-starter
systemctl status xl2tpd

# 查看日志
journalctl -u strongswan-starter -f
journalctl -u xl2tpd -f
tail -f /var/log/syslog | grep xl2tpd
```

### 步骤七：添加 VPN 用户

```bash
# 编辑 /etc/ppp/chap-secrets
echo '"newuser" L2TP-VPN "newpass123" *' >> /etc/ppp/chap-secrets

# 不需要重启服务，添加用户后立即生效
```

---

## 🐳 Docker 部署 | Docker Deployment

### 使用 docker-compose 部署

**docker-compose.yml：**

```yaml
version: '3.8'

services:
  l2tp-ipsec:
    image: hwdsl2/ipsec-vpn-server:latest
    container_name: l2tp-ipsec-vpn
    restart: unless-stopped
    privileged: true
    cap_add:
      - NET_ADMIN
    ports:
      - "500:500/udp"
      - "4500:4500/udp"
      - "1701:1701/udp"
    environment:
      - VPN_IPSEC_PSK=your-strong-psk-key
      - VPN_USER=vpnuser
      - VPN_PASSWORD=StrongPassword123
      - VPN_ADDL_USERS=alice bob
      - VPN_ADDL_PASSWORDS=AlicePass789 BobPass456
      - DNS_SRV1=8.8.8.8
      - DNS_SRV2=1.1.1.1
      - VPN_NETWORK=192.168.42.0/24
      - VPN_LOCAL_NETWORK=192.168.42.1
    volumes:
      - /lib/modules:/lib/modules:ro
      - vpn-data:/etc/ipsec.d
      - vpn-data2:/etc/ppp

volumes:
  vpn-data:
  vpn-data2:
```

**启动：**

```bash
docker compose up -d

# 查看日志
docker compose logs -f

# 停止
docker compose down
```

### 使用 Docker 命令直接运行

```bash
docker run -d \
  --name l2tp-ipsec-vpn \
  --privileged \
  --cap-add=NET_ADMIN \
  --restart=unless-stopped \
  -p 500:500/udp \
  -p 4500:4500/udp \
  -p 1701:1701/udp \
  -e VPN_IPSEC_PSK=your-strong-psk-key \
  -e VPN_USER=vpnuser \
  -e VPN_PASSWORD=StrongPassword123 \
  -v /lib/modules:/lib/modules:ro \
  hwdsl2/ipsec-vpn-server:latest
```

### 环境变量说明

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `VPN_IPSEC_PSK` | IPSec 预共享密钥 | — (必填) |
| `VPN_USER` | VPN 用户名 | — (必填) |
| `VPN_PASSWORD` | VPN 用户密码 | — (必填) |
| `VPN_ADDL_USERS` | 额外用户名（空格分隔） | — |
| `VPN_ADDL_PASSWORDS` | 额外用户密码（空格分隔，与用户对应） | — |
| `DNS_SRV1` | 首选 DNS | 8.8.8.8 |
| `DNS_SRV2` | 备用 DNS | 8.8.4.4 |
| `VPN_NETWORK` | VPN 客户端网段 | 192.168.42.0/24 |
| `VPN_LOCAL_NETWORK` | VPN 服务器本地 IP | 192.168.42.1 |

> Docker 镜像 `hwdsl2/ipsec-vpn-server` 是广泛使用的 L2TP/IPSec 服务器 Docker 镜像，维护活跃，推荐用于快速部署。

---

## 📱 客户端配置 | Client Configuration

### Windows

#### 中文

1. 打开 **设置 → 网络和 Internet → VPN → 添加 VPN**
2. **VPN 提供程序**：Windows (内置)
3. **连接名称**：L2TP VPN
4. **服务器名称或地址**：服务器公网 IP 或域名
5. **VPN 类型**：使用预共享密钥的 L2TP/IPSec
6. **预共享密钥**：输入 PSK 密钥
7. **登录信息类型**：用户名和密码
8. **用户名和密码**：输入在 chap-secrets 中设置的用户名和密码
9. 点击 **保存**，然后 **连接**

> **注意**：如果连接失败，可能需要修改注册表以允许 L2TP 使用预共享密钥：
> 1. 打开注册表编辑器 (`regedit`)
> 2. 导航到 `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\PolicyAgent`
> 3. 新建 DWORD (32-bit) `AssumeUDPEncapsulationContextOnSendRule`，值为 `2`
> 4. 重启电脑

#### English

1. Open **Settings → Network & Internet → VPN → Add VPN**
2. **VPN provider**: Windows (built-in)
3. **Connection name**: L2TP VPN
4. **Server name or address**: Server public IP or domain
5. **VPN type**: L2TP/IPSec with pre-shared key
6. **Pre-shared key**: Enter the PSK
7. **Type of sign-in info**: User name and password
8. **User name and password**: Enter credentials from chap-secrets
9. Click **Save**, then **Connect**

> **Note**: If connection fails, you may need a registry fix:
> 1. Open Registry Editor (`regedit`)
> 2. Go to `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\PolicyAgent`
> 3. Create DWORD (32-bit) `AssumeUDPEncapsulationContextOnSendRule`, value `2`
> 4. Reboot

### macOS

#### 中文

1. 打开 **系统设置 → 网络 → + → VPN**
2. **接口**：VPN
3. **VPN 类型**：L2TP over IPSec
4. **服务名称**：L2TP VPN
5. **配置**：
   - **服务器地址**：服务器公网 IP 或域名
   - **账户名称**：VPN 用户名
   - **用户认证**：输入密码
   - **机器认证**：选择"共享的密钥"，输入 PSK
6. 点击 **高级**，确保选中"通过 VPN 连接发送所有流量"
7. 点击 **创建** → **连接**

#### English

1. Open **System Settings → Network → + → VPN**
2. **Interface**: VPN
3. **VPN Type**: L2TP over IPSec
4. **Service Name**: L2TP VPN
5. **Configuration**:
   - **Server Address**: Server public IP or domain
   - **Account Name**: VPN username
   - **User Authentication**: Enter password
   - **Machine Authentication**: Select "Shared Secret", enter PSK
6. Click **Advanced**, check "Send all traffic over VPN connection"
7. Click **Create** → **Connect**

### Linux

#### 中文

使用 `strongswan` + `xl2tpd` 客户端或 NetworkManager。

**方法一：使用 NetworkManager（图形界面）**

```bash
# 安装插件
sudo apt install network-manager-l2tp network-manager-l2tp-gnome
# 重启 NetworkManager
sudo systemctl restart NetworkManager
# 然后在 GUI 中配置 VPN
```

**方法二：命令行连接（使用 strongswan + xl2tpd）**

```bash
# 安装客户端
apt install strongswan xl2tpd ppp

# 配置 /etc/ipsec.conf
conn L2TP-VPN-CLIENT
    keyexchange=ikev1
    authby=secret
    type=transport
    left=%defaultroute
    leftprotoport=17/1701
    right=SERVER_IP
    rightprotoport=17/1701
    auto=add

# 配置 /etc/ipsec.secrets
: PSK "your-strong-psk-key"

# 配置 /etc/xl2tpd/xl2tpd.conf 的客户端部分
[lac vpn-client]
lns = SERVER_IP
pppoptfile = /etc/ppp/options.l2tpd.client
length bit = yes

# /etc/ppp/options.l2tpd.client
ipcp-accept-local
ipcp-accept-remote
refuse-eap
require-chap
noccp
noauth
mtu 1400
mru 1400
nodefaultroute
debug
connect-delay 5000
name vpnuser
password StrongPassword123

# 连接
ipsec start
xl2tpd -D
echo "c vpn-client" > /var/run/xl2tpd/l2tp-control
```

#### English

**Using NetworkManager (GUI):**

```bash
sudo apt install network-manager-l2tp network-manager-l2tp-gnome
sudo systemctl restart NetworkManager
# Configure VPN in GUI
```

**Command line (using strongswan + xl2tpd):**

```bash
apt install strongswan xl2tpd ppp
# Configure /etc/ipsec.conf, /etc/ipsec.secrets, /etc/xl2tpd/xl2tpd.conf, /etc/ppp/options.l2tpd.client as shown above
ipsec start
xl2tpd -D
echo "c vpn-client" > /var/run/xl2tpd/l2tp-control
```

### iOS / Android

#### 中文

**iOS：**
1. 打开 **设置 → 通用 → VPN 与设备管理 → VPN → 添加 VPN 配置**
2. **类型**：L2TP
3. **描述**：L2TP VPN
4. **服务器**：服务器 IP 或域名
5. **账户**：VPN 用户名
6. **密码**：VPN 用户密码
7. **密钥**：IPSec 预共享密钥
8. 开启 **发送所有流量**
9. 点击 **完成** 并连接

**Android：**
1. 打开 **设置 → 网络和互联网 → VPN → +**
2. **名称**：L2TP VPN
3. **类型**：L2TP/IPSec PSK
4. **服务器地址**：服务器 IP 或域名
5. **IPSec 预共享密钥**：输入 PSK
6. **用户名和密码**：输入 VPN 凭证
7. 点击 **保存** 并连接

#### English

**iOS:**
1. Open **Settings → General → VPN & Device Management → VPN → Add VPN Configuration**
2. **Type**: L2TP
3. **Description**: L2TP VPN
4. **Server**: Server IP or domain
5. **Account**: VPN username
6. **Password**: VPN user password
7. **Secret**: IPSec pre-shared key
8. Enable **Send All Traffic**
9. Tap **Done** and connect

**Android:**
1. Open **Settings → Network & Internet → VPN → +**
2. **Name**: L2TP VPN
3. **Type**: L2TP/IPSec PSK
4. **Server address**: Server IP or domain
5. **IPSec pre-shared key**: Enter PSK
6. **Username & Password**: Enter VPN credentials
7. Tap **Save** and connect

### 路由器（OpenWrt / RouterOS）

#### 中文

**OpenWrt：**
```bash
# 安装软件包
opkg update
opkg install xl2tpd strongswan-full luci-proto-ipsec

# 在 LuCI 界面中配置 VPN 客户端
# 网络 → 接口 → 添加新接口
# 协议选择 L2TP
```

**MikroTik RouterOS：**
```bash
/interface l2tp-client
add connect-to=SERVER_IP disabled=no name=l2tp-out1 \
    password=StrongPassword123 user=vpnuser \
    ipsec-secret=your-strong-psk-key \
    add-default-route=yes
```

#### English

**OpenWrt:**
```bash
opkg update
opkg install xl2tpd strongswan-full luci-proto-ipsec
# Configure via LuCI: Network → Interfaces → Add new interface → L2TP
```

**MikroTik RouterOS:**
```bash
/interface l2tp-client
add connect-to=SERVER_IP disabled=no name=l2tp-out1 \
    password=StrongPassword123 user=vpnuser \
    ipsec-secret=your-strong-psk-key \
    add-default-route=yes
```

---

## 📋 常用命令 | Common Commands

### 中文

| 命令 | 说明 |
|------|------|
| `ipsec status` | 查看 IPSec 连接状态 |
| `ipsec statusall` | 查看 IPSec 详细状态 |
| `xl2tpd -D` | 前台运行 xl2tpd（调试用） |
| `echo "c vpn-client" > /var/run/xl2tpd/l2tp-control` | 触发 L2TP 连接 |
| `echo "d vpn-client" > /var/run/xl2tpd/l2tp-control` | 断开 L2TP 连接 |
| `ipsec start` | 启动 StrongSwan |
| `ipsec stop` | 停止 StrongSwan |
| `ipsec restart` | 重启 StrongSwan |
| `systemctl restart strongswan-starter` | 通过 systemd 重启 |
| `systemctl restart xl2tpd` | 重启 xl2tpd |
| `journalctl -u strongswan-starter -f` | 实时查看 StrongSwan 日志 |
| `journalctl -u xl2tpd -f` | 实时查看 xl2tpd 日志 |
| `tail -f /var/log/syslog \| grep charon` | 查看 charon (StrongSwan IKE) 日志 |
| `ip xfrm state` | 查看 IPSec 安全关联 (SA) |
| `ip xfrm policy` | 查看 IPSec 策略 |
| `tcpdump -i any -n esp` | 抓包查看 ESP 流量 |
| `tcpdump -i any port 1701` | 抓包查看 L2TP 控制流量 |

### English: Common Commands

| Command | Description |
|---------|-------------|
| `ipsec status` | View IPSec connection status |
| `ipsec statusall` | View detailed IPSec status |
| `xl2tpd -D` | Run xl2tpd in foreground (debug) |
| `echo "c vpn-client" > /var/run/xl2tpd/l2tp-control` | Trigger L2TP connection |
| `echo "d vpn-client" > /var/run/xl2tpd/l2tp-control` | Disconnect L2TP session |
| `ipsec start` | Start StrongSwan |
| `ipsec stop` | Stop StrongSwan |
| `systemctl restart strongswan-starter` | Restart StrongSwan via systemd |
| `systemctl restart xl2tpd` | Restart xl2tpd |
| `journalctl -u strongswan-starter -f` | Watch StrongSwan logs |
| `journalctl -u xl2tpd -f` | Watch xl2tpd logs |
| `ip xfrm state` | View IPSec Security Associations |
| `ip xfrm policy` | View IPSec policies |
| `tcpdump -i any -n esp` | Capture ESP traffic |
| `tcpdump -i any port 1701` | Capture L2TP control traffic |

---

## 🔒 安全加固 | Security Hardening

### 中文

1. **使用强 PSK 密钥**
   ```bash
   openssl rand -base64 32
   ```

2. **升级到 IKEv2**（如果客户端支持）
   虽然 L2TP 传统上使用 IKEv1，但 StrongSwan 支持 IKEv2。考虑使用 IKEv2 以获得更好的安全性。

3. **限制连接 IP**
   在 `ipsec.conf` 中添加 `rightid=CLIENT_IP` 只允许特定 IP 连接。
   或在 iptables 中限制：`iptables -A INPUT -p udp --dport 500 -s ALLOWED_IP -j ACCEPT`

4. **使用更强的加密套件**
   ```ini
   ike=aes256gcm16-prfsha384-ecp384!
   esp=aes256gcm16-ecp384!
   ```

5. **启用 DPD (Dead Peer Detection)**
   已在配置中启用：`dpdaction=clear`

6. **日志监控**
   定期检查日志，发现异常连接：
   ```bash
   journalctl -u strongswan-starter --since "24 hours ago" | grep -E "authentication failed|peer not responding"
   ```

7. **定期更新系统**
   ```bash
   apt update && apt upgrade -y
   ```

### English: Security Hardening

1. **Use strong PSK**
   ```bash
   openssl rand -base64 32
   ```

2. **Upgrade to IKEv2** (if clients support it)
   While L2TP traditionally uses IKEv1, StrongSwan supports IKEv2 for better security.

3. **Restrict client IPs**
   Add `rightid=CLIENT_IP` in `ipsec.conf` or use iptables to restrict source IPs.

4. **Use stronger cipher suites**
   ```ini
   ike=aes256gcm16-prfsha384-ecp384!
   esp=aes256gcm16-ecp384!
   ```

5. **Enable DPD (already configured)**

6. **Monitor logs**
   ```bash
   journalctl -u strongswan-starter --since "24 hours ago" | grep -E "authentication failed|peer not responding"
   ```

7. **Regular system updates**
   ```bash
   apt update && apt upgrade -y
   ```

---

## ❓ 常见问题 | FAQ

### Q1: 连接失败，日志显示 "no matching proposal found"

**中文：**
客户端和服务器之间的加密算法不匹配。确保客户端使用的加密套件与服务器一致。在 `ipsec.conf` 中明确指定算法：

```ini
ike=aes256-sha256-modp2048!
esp=aes256-sha256!
```

**English:**
Encryption algorithm mismatch between client and server. Ensure the client uses matching cipher suites. Explicitly specify algorithms in `ipsec.conf`.

### Q2: 可以连接但无法访问互联网

**中文：**
1. 检查 IP 转发是否启用：`sysctl net.ipv4.ip_forward`
2. 检查 NAT 规则：`iptables -t nat -L POSTROUTING`
3. 检查防火墙是否允许转发：`iptables -L FORWARD`
4. 检查默认路由：`ip route show default`
5. 检查客户端 DNS 配置是否正确

**English:**
1. Check IP forwarding: `sysctl net.ipv4.ip_forward`
2. Check NAT rules: `iptables -t nat -L POSTROUTING`
3. Check FORWARD chain: `iptables -L FORWARD`
4. Check default gateway: `ip route show default`
5. Verify DNS configuration on client

### Q3: 连接时断时续

**中文：**
1. 增加 DPD 超时时间：`dpddelay=60s, dpdtimeout=180s`
2. 检查 MTU 设置：尝试 `mtu 1350` 或 `mtu 1280`
3. 确保服务器网络稳定
4. 如果是 NAT 环境，确认 NAT-T 正常工作（UDP 4500）

**English:**
1. Increase DPD timeouts: `dpddelay=60s, dpdtimeout=180s`
2. Adjust MTU: try `mtu 1350` or `mtu 1280`
3. Ensure server network stability
4. In NAT environments, verify NAT-T is working (UDP 4500)

### Q4: macOS 连接成功但不能上网

**中文：**
进入网络高级设置，确保选中"通过 VPN 连接发送所有流量"。

有时需要：
- 删除 VPN 配置重新创建
- 修改 MTU：`sudo ifconfig ppp0 mtu 1280`

**English:**
In Network Advanced settings, ensure "Send all traffic over VPN connection" is enabled.

Sometimes needed:
- Delete and recreate VPN configuration
- Adjust MTU: `sudo ifconfig ppp0 mtu 1280`

### Q5: Windows 提示 "L2TP 连接尝试失败"

**中文：**
这是 Windows 的已知问题。需要修改注册表：

```powershell
# 以管理员身份运行 PowerShell
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\PolicyAgent" `
    -Name "AssumeUDPEncapsulationContextOnSendRule" `
    -Value 2 -PropertyType DWORD -Force

# 重启
Restart-Computer
```

**English:**
Known Windows issue. Requires registry modification:

```powershell
# Run PowerShell as Administrator
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\PolicyAgent" `
    -Name "AssumeUDPEncapsulationContextOnSendRule" `
    -Value 2 -PropertyType DWORD -Force

# Reboot
Restart-Computer
```

### Q6: 如何查看当前连接的客户端？

**中文：**
```bash
# 查看 IPSec 连接
ipsec statusall

# 查看 L2TP 会话
xl2tpd-control show tunnel
# 或
ps aux | grep pppd
# 或
ip route | grep ppp
```

**English:**
```bash
# View IPSec connections
ipsec statusall

# View L2TP sessions
xl2tpd-control show tunnel
# or
ps aux | grep pppd
# or
ip route | grep ppp
```

### Q7: 如何增加最大连接数？

**中文：**
默认情况下 xl2tpd 没有硬限制。如果需要限制，可以在 `xl2tpd.conf` 中设置：

```ini
[lns default]
...
max sessions = 10
```

**English:**
By default xl2tpd has no hard limit. To set a limit in `xl2tpd.conf`:

```ini
[lns default]
...
max sessions = 10
```

### Q8: L2TP/IPSec 和 WireGuard 对比如何？

**中文：**

| 特性 | L2TP/IPSec | WireGuard |
|------|-----------|-----------|
| 内核支持 | 需要额外模块 | 已内置 (Linux 5.6+) |
| 配置复杂度 | 较复杂 | 简单 |
| 客户端兼容性 | 几乎全部原生支持 | 需要安装客户端 |
| 性能 | 较低（双重封装） | 高（轻量级） |
| NAT 穿透 | 好（NAT-T） | 好（UDP） |
| 代码量 | 大（数万行） | 小（~4000行） |
| 安全性 | 成熟但攻击面大 | 现代、攻击面小 |

**English:**

| Feature | L2TP/IPSec | WireGuard |
|---------|-----------|-----------|
| Kernel support | Extra modules needed | Built-in (Linux 5.6+) |
| Configuration | Complex | Simple |
| Client compatibility | Native everywhere | Needs client app |
| Performance | Lower (double encapsulation) | High (lightweight) |
| NAT traversal | Good (NAT-T) | Good (UDP) |
| Codebase | Large (tens of thousands of lines) | Small (~4000 lines) |
| Security | Mature but larger attack surface | Modern, small attack surface |

---

## 📚 参考资料 | References

- [StrongSwan Documentation](https://www.strongswan.org/documentation.html)
- [xl2tpd GitHub Repository](https://github.com/xelerance/xl2tpd)
- [hwdsl2/ipsec-vpn-server Docker Image](https://github.com/hwdsl2/docker-ipsec-vpn-server)
- [Linux IPSec Howto](https://www.ipsec-howto.org/)
- [RFC 3193 — Securing L2TP using IPSec](https://datatracker.ietf.org/doc/html/rfc3193)
- [RFC 3931 — Layer Two Tunneling Protocol — Version 3](https://datatracker.ietf.org/doc/html/rfc3931)

---

## ☕ 支持 / Support

如果这个教程对你有帮助，欢迎请我喝杯咖啡：

**USDT (TRC20)**

```
TVbQerV1SF4MXB1JCcAzQxarewHwEPYTKm
```
