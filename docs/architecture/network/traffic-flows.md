---
sidebar_position: 4
---

# 流量路徑

## 概述

本文件描述 Infra Labs 基礎架構中的主要流量路徑，涵蓋南北向（租戶至網際網路）、東西向（虛擬機至虛擬機）、儲存、API 存取、即時遷移及管理路徑。

---

## 1. 南北向：租戶虛擬機至網際網路

租戶虛擬機的對外流量依連線方式走不同路徑：

- **具 floating IP**：啟用分散式 floating IP，流量直接由 VM 所在運算節點的 br-ex（bond0.2116）進出，不經過閘道節點。
- **無 floating IP（僅 SNAT）**：運算節點透過 Geneve 隧道將流量送至 HA gateway chassis，由其套用 SNAT 後送出。
- **直接連接 provider network**：VM 的介面直接位於 VLAN 2116 上，不經過 OVN router。

**OVN gateway chassis：** openstack01, openstack02, openstack04

**OVN compute chassis：** openstack01, openstack02, openstack04, openstack05（openstack06 不是 OVN chassis）

```mermaid
sequenceDiagram
    participant VM as Tenant VM
    participant OVN_C as OVN Controller<br/>(Compute Node)
    participant GW as OVN Gateway Chassis<br/>(openstack01/02/04)
    participant Arista as Arista DCS-7060CX-32S
    participant UP as AS 38008<br/>(Upstream)
    participant Net as Internet

    VM->>OVN_C: Packet from VM
    alt 具 floating IP
        OVN_C->>Arista: 本機 br-ex (VLAN 2116, tw-pub)
    else 無 floating IP（SNAT）
        OVN_C->>GW: Geneve tunnel (port 6081)
        GW->>Arista: bond0.2116 (VLAN 2116, tw-pub)
    end
    Arista->>UP: Po1001 (2x100G)
    UP->>Net: Transit to Internet
```

### 說明

- SNAT 閘道選擇由 OVN HA chassis group 管理；當閘道節點故障時，流量會自動切換。
- VLAN 2116 (tw-pub) 承載台灣公用 IP (103.122.116.0/22)。
- 回程流量依循反向路徑：上游遞送至 Arista SVI，再轉發至持有該位址的運算節點（floating IP）或閘道節點（SNAT）。

---

## 2. 東西向：虛擬機至虛擬機（同一主機）

當兩台虛擬機位於同一虛擬化主機時，流量在 OVS 內部本地交換，不會離開主機。

```mermaid
sequenceDiagram
    participant A as VM A
    participant OVS as br-int (OVS)
    participant B as VM B

    A->>OVS: Packet
    OVS->>B: Local switching
```

### 說明

- 無實體網路傳輸。所有轉發皆在本機運算節點的 OVS bridge 內完成。
- OVN 安全群組規則仍在 OVS datapath 中執行。

---

## 3. 東西向：虛擬機至虛擬機（不同主機）

跨主機虛擬機流量透過 bond0 介面使用 Geneve 封裝。實體 MTU 9000 可容納 Geneve 額外負擔，而無需分片內層封包。

```mermaid
sequenceDiagram
    participant A as VM A<br/>(Host 1)
    participant OVS1 as br-int<br/>(Host 1)
    participant PHY as Physical Network<br/>bond0, MTU 9000
    participant OVS2 as br-int<br/>(Host 2)
    participant B as VM B<br/>(Host 2)

    A->>OVS1: Packet
    OVS1->>PHY: Geneve encapsulated<br/>(UDP 6081)
    PHY->>OVS2: Geneve tunnel
    OVS2->>B: Decapsulated packet
```

### 說明

- Geneve 增加約 50-58 位元組的額外負擔（外層 Ethernet + IP + UDP + Geneve header）。
- 租戶網路的 MTU 由 Neutron 自動設定（目前為 1442），VM 應透過 DHCP 取得此 MTU。

---

## 4. 儲存：運算節點至 Ceph

運算節點透過 Ceph 公用網路存取 Ceph 區塊儲存 (RBD)。OSD 間的複製使用獨立的叢集網路，避免與客戶端 I/O 競爭。

```mermaid
sequenceDiagram
    participant Nova as Nova / Cinder<br/>(Compute Node)
    participant RBD as librbd
    participant PUB as Ceph Public Network<br/>VLAN 1114, 192.168.114.0/24
    participant OSD as Ceph OSD Nodes
    participant CLU as Ceph Cluster Network<br/>VLAN 1115, 192.168.115.0/24

    Nova->>RBD: Block I/O request
    RBD->>PUB: RADOS over bond0 native<br/>(VLAN 1114)
    PUB->>OSD: Read/Write to primary OSD
    OSD->>CLU: Replication to secondary OSDs<br/>bond0.1115 (VLAN 1115)
    CLU->>OSD: Acknowledge replication
    OSD->>PUB: Acknowledge to client
    PUB->>RBD: I/O complete
```

### 說明

- VLAN 1114（公用）作為 bond0 上的 native/untagged VLAN 承載。
- VLAN 1115（叢集）作為 tagged 子介面 (bond0.1115) 承載。
- 兩個網路皆為純 L2；Ceph 流量不需要路由。

---

## 5. API：使用者至 OpenStack

外部使用者經由外部 VIP 存取 OpenStack API。HAProxy 與 Keepalived 運行於三個控制節點，負責 TLS 終結並將流量負載平衡至後端服務。

```mermaid
sequenceDiagram
    participant User as User / Client
    participant DNS as DNS<br/>openstack.cloudnative.tw
    participant VIP as 外部 VIP<br/>（私有位址，經邊界 NAT 對外；Keepalived 持有）
    participant HAProxy as HAProxy<br/>(TLS Termination)
    participant API as OpenStack API Services<br/>(openstack01/02/04)

    User->>DNS: Resolve openstack.cloudnative.tw
    DNS-->>User: IP address
    User->>VIP: HTTPS request
    VIP->>HAProxy: 持有 VIP 的控制節點
    HAProxy->>API: Forward to backend<br/>(VLAN 1113)
    API-->>HAProxy: Response
    HAProxy-->>User: HTTPS response
```

### 說明

- Keepalived 在控制節點間管理兩個 VIP：外部 VIP（公開端點）與內部 VIP 192.168.113.252（服務間及內部端點）。
- HAProxy 終結 TLS，並將請求分發至 Keystone、Nova、Neutron、Cinder 及其他 API 端點。
- API 流量在內部走 VLAN 1113。
- Skyline 主控台（`console.cloudnative.tw`）則經由部署主機上的邊界 HAProxy 對外提供。

---

## 6. 即時遷移

即時遷移流量使用專用 VLAN，防止記憶體傳輸期間與儲存及 API 網路產生競爭。

```mermaid
sequenceDiagram
    participant Src as Nova Compute<br/>(Source Host)
    participant MIG as Migration Network<br/>VLAN 101, bond0.101<br/>10.0.1.0/24
    participant Dst as Nova Compute<br/>(Destination Host)

    Src->>MIG: VM memory pages + state
    MIG->>Dst: Transfer over VLAN 101
    Dst-->>Src: Acknowledge convergence
    Src->>Dst: Final switchover
```

### 說明

- VLAN 101 專用於即時遷移，在 bond0 上以 tagged 方式承載 (bond0.101, 子網 10.0.1.0/24)。
- 使用獨立 VLAN 可避免與 Ceph 儲存 (VLAN 1114/1115) 及 API 流量 (VLAN 1113) 的頻寬競爭。
- bond0 提供 2x25G 聚合頻寬，足以應付大多數工作負載的記憶體傳輸需求。

---

## 7. 管理：管理員 VPN 存取

管理員透過終結於 NFX250 VM 的 VPN 存取基礎架構節點，該 VM 橋接至 OOB (IPMI/console) 及管理 (SSH) 網路。

```mermaid
sequenceDiagram
    participant Admin as Administrator
    participant VPN as Admin VPN
    participant NFX as NFX250 VM
    participant OOB as OOB Network
    participant MGMT as Management Network

    Admin->>VPN: VPN connection
    VPN->>NFX: Tunnel to NFX250 VM

    alt IPMI / Switch Console Access
        NFX->>OOB: Route to OOB network
        OOB-->>Admin: IPMI / serial console
    else SSH to Compute Nodes
        NFX->>MGMT: Route to management network
        MGMT-->>Admin: SSH session
    end
```

### 說明

- NFX250 VM 作為 VPN 客戶端與 OOB 網路（供 IPMI 及交換機管理）及管理網路（供 SSH 至運算節點）之間的閘道。
- 管理用的 SSH 不直接對公用網際網路開放；SSH 與 IPMI 存取以 VPN 為主要路徑。
