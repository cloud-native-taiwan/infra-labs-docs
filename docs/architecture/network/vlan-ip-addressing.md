---
sidebar_position: 2
---

# VLAN 與 IP 定址

本頁記錄 Arista DCS-7060CX-32S (cr1) 核心交換機、Juniper NFX250 (fw1) 閘道上設定的所有 VLAN，以及依據即時 SSH 資料推導的各主機 IP 分配。

## VLAN 表

所有 VLAN 皆定義於 Arista 上，並透過 trunk 傳送至列出的 port-channel 或介面。

| VLAN | 名稱 | 子網 | 閘道 / SVI | 用途 | Trunk 所在 |
|------|------|------|------------|------|------------|
| 100 | vm-int | 10.0.0.0/24 | - | 虛擬機內部（租戶 overlay） | Po1-Po5 |
| 101 | libvirt | 10.0.1.0/24 | - | 即時遷移 | Po1-Po5 |
| 1000 | 147035 | 點對點 | Arista | 至 AS38008 的 BGP peering（台灣） | Cpu, Po1001 |
| 1007 | oob-mgmt | 帶外管理網段 | NFX250 | 帶外管理、IPMI | Et27/2, Et27/3 |
| 1113 | api | 192.168.113.0/24 | 192.168.113.5 (Arista) | OpenStack API 端點 | Cpu, Et27/2, Po1-Po5 |
| 1114 | ceph-pub | 192.168.114.0/24 | - | Ceph 公用（客戶端）網路 | Po1-Po5 |
| 1115 | ceph-priv | 192.168.115.0/24 | - | Ceph 叢集（複製）網路 | Po1-Po5 |
| 2116 | tw-pub | 103.122.116.0/23 | 103.122.117.254 (Arista) | 公用網路 -- 台灣 | Cpu, Et27/2, Po1-Po5 |

### 其他 VLAN（NFX250 / fw1）

以下 VLAN 設定於 Juniper NFX250 (fw1) 上，用於內部管理：

| VLAN | 名稱 | 子網 | 閘道 / SVI | 用途 | Trunk 所在 |
|------|------|------|------------|------|------------|
| 3000 | vlan-nat | 192.168.0.0/24 | 192.168.0.254 (NFX250 JunOS) | 帶內管理 / NAT 出口 | NFX250 ge-0/0/0-4, sxe-0/0/0 |

### VLAN 設計說明

- **VLAN 1 (default)** 目前未使用（僅含 sxe-0/0/1 及 xe-0/0/13 等未連線埠）。帶內管理網路 (192.168.0.0/24) 由 VLAN 3000 承載。
- **VLAN 100 及 101** 分別承載東西向虛擬機流量與 libvirt 即時遷移流量。兩者皆無閘道，因為路由在 OpenStack overlay 內部處理。
- **VLAN 1000** 為連接上游 AS38008 (Apernet) 的點對點 BGP peering 鏈路，承載一個 eBGP session。
- **VLAN 1007** 為 IPMI/BMC 介面的帶外管理網路，僅可透過 EX3300 管理交換機及 NFX250 到達。
- **VLAN 1113** 承載所有 OpenStack API 流量。Arista SVI 192.168.113.5 提供閘道。內部 VIP (192.168.113.252) 與外部 VIP (192.168.113.253) 由 Keepalived 管理，在控制平面節點間浮動。
- **VLAN 1114 及 1115** 為專用 Ceph 網路。VLAN 1114（公用/客戶端）為 bond0 上的 native（untagged）VLAN，VLAN 1115（叢集/複製）則為 tagged。分離客戶端與複製流量可防止復原風暴影響虛擬機 I/O。
- **VLAN 2116** 承載台灣位址區塊的公用可路由流量。
- **VLAN 3000** 為 NFX250 內部 VLAN，用於 NAT 及 NFX250 與直連主機之間的管理連線。

## 各主機 IP 分配

IP 位址依據一致的方案分配：最後一個八位元組編碼主機編號。資料平面上 openstack 節點的模式為 `.1X`，其中 `X` 為主機編號的最後一位數字（例如 openstack01 取 .11，openstack02 取 .12）。

| 主機 | VLAN 3000 (mgmt) | VLAN 1113 (API) | VLAN 1114 (Ceph pub) | VLAN 1115 (Ceph priv) | Bond / NIC |
|------|---------------|-----------------|----------------------|-----------------------|------------|
| openstack01 | 192.168.0.21 (eno1) | 192.168.113.11 (bond0.1113) | 192.168.114.11 (bond0 native) | 192.168.115.11 (bond0.1115) | bond0 LACP 2x25GbE |
| openstack02 | 192.168.0.22 (eno1) | 192.168.113.12 | 192.168.114.12 | 192.168.115.12 | bond0 LACP 2x25GbE |
| openstack04 | 192.168.0.24 (eno1) | 192.168.113.14 | 192.168.114.14 | 192.168.115.14 | bond0 LACP 2x25GbE |
| openstack05 | 192.168.0.25 (eno1) | 192.168.113.15 | 192.168.114.15 | 192.168.115.15 | bond0 LACP 2x25GbE |
| openstack06 | 192.168.0.26 (eno1) | 192.168.113.16 | 192.168.114.16 | 192.168.115.16 | bond0 LACP 2x25GbE |
| NFX250 VM（部署主機） | 192.168.0.1 | - | - | - | - |
| Arista (cr1) | - | 192.168.113.5 (Vlan1113) | - | - | - |

各主機另有 IPMI/BMC 位址位於帶外管理網路（VLAN 1007），此處不列出。

### 介面命名

- **eno1** -- 每台伺服器的板載 1GbE 網卡，連接至帶內管理 VLAN。
- **bond0** -- 兩張 Mellanox ConnectX-4 Lx 25GbE 網卡的 LACP bond，透過 port-channel 連接至 Arista。各主機使用不同的介面命名；bond 組態由 [infra-labs-ops](https://github.com/cloud-native-taiwan/infra-labs-ops) 中的 Ansible `network` role 部署，所有受管主機（含 openstack06）使用相同的 bond0 子介面配置。
- **bond0.XXXX** -- bond0 上指定 VLAN 的 802.1Q tagged 子介面。
- bond0 上的 **native VLAN 為 1114** (Ceph public)。所有其他 VLAN 皆為 tagged 子介面。

## 虛擬 IP 位址 (VIP)

| VIP | 網路 | 用途 |
|-----|------|------|
| 192.168.113.252 | VLAN 1113 (API) | OpenStack 內部 API VIP，由 Keepalived 管理 |
| 192.168.113.253 | VLAN 1113 (API) | OpenStack 外部 API VIP，對應 openstack.cloudnative.tw，由 Keepalived 管理 |
| openstack.cloudnative.tw | 公用（台灣） | Horizon 與公開 OpenStack API 端點，TLS 在 HAProxy 終結 |
| console.cloudnative.tw | 公用（台灣） | Skyline 主控台，經由部署主機上的邊界 HAProxy |
| s3.cloudnative.tw:6780 | 公用（台灣） | S3/Swift 相容物件儲存端點 |

兩個 VIP 皆透過 VRRP 在控制平面節點間浮動；三個控制節點皆運行 HAProxy，由持有 VIP 的節點接收流量。

## NFX250 (fw1) 與部署主機

NFX250 硬體平台（主機名稱：fw1）提供閘道及防火牆功能，並在台灣公用區塊上持有用於 NAT 出口的公用位址。其託管的管理 VM（部署主機）同時作為管理員 VPN 端點。為降低攻擊面，公用介面位址與 VPN 網段不在公開文件中列出。

## IPv6 位址區塊

| 前綴 | 來源 | 宣告途徑 |
|------|------|----------|
| 2403:8ec0::/48 | 台灣 (TW) | eBGP 至 AS38008 |

IPv6 前綴透過 eBGP session 宣告至 AS38008 (Apernet)，於 Arista 上的專用 BGP VRF 中設定。
