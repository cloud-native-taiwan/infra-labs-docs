---
sidebar_position: 3
---

# Neutron 網路（OVN）

Neutron 使用 **OVN**（Open Virtual Network）作為其 ML2 mechanism driver，提供分散式虛擬路由、安全群組、DHCP 及 metadata 服務，無需傳統的 Neutron agent。

## OVN 架構

- **ML2 mechanism driver**：OVN
- **隧道類型**：Geneve（UDP port 6081）
- **OVN Northbound DB**：分散於 openstack01、openstack02、openstack04
- **OVN Southbound DB**：分散於 openstack01、openstack02、openstack04
- **ovn_northd**：部署於控制節點群組，以 active/standby 方式運作（將邏輯流從 NB DB 轉換至 SB DB）
- **SB Relay**：部署於控制節點群組，分擔運算節點對 SB 的直接連線

## OVN Chassis 角色

| 角色 | 主機 | 說明 |
|------|------|------|
| Gateway chassis | openstack01、openstack02、openstack04 | 組成 HA chassis group，處理沒有 floating IP 的 SNAT 流量 |
| Compute chassis | openstack01、openstack02、openstack04、openstack05 | 執行 VM；具 floating IP 的流量直接由本機的 br-ex 進出（分散式 floating IP） |

- 每個 chassis 皆運行 OVN controller 與 metadata 服務（提供實例 metadata，例如 cloud-init）。
- openstack06 不是 OVN chassis（僅提供 Ceph 儲存）。

## Provider 網路

```mermaid
graph LR
    subgraph Physical
        Bond0["bond0<br/>(LACP)"]
        V2116["VLAN 2116<br/>tw-pub"]
        Bond0 --> V2116
    end

    subgraph OVS Bridges
        BrEx["br-ex<br/>(VLAN 2116)"]
    end

    V2116 --> BrEx

    subgraph Tenant VMs
        Direct["Direct-Attach<br/>(Provider Network)"]
        FIP["Floating IP<br/>(租戶網路 + router)"]
    end

    BrEx --> Direct
    BrEx --> FIP
```

### VLAN 2116 -- tw-pub

- **子網路**：103.122.116.0/23
- **類型**：flat/VLAN provider network
- **用途**：租戶取得公開位址的網路。VM 可直接連接至此網路，或將租戶網路經由 router 接上此網路後使用 floating IP
- **OVS bridge**：br-ex
- **承載於**：每個 OVN chassis 上 bond0 的子介面（bond0.2116）

### Floating IP

- 啟用 **分散式 floating IP**（`neutron_ovn_distributed_fip`），具 floating IP 的 VM 流量直接由所在運算節點的 br-ex 進出，不需繞經 gateway 節點。
- 每個專案有少量的 floating IP 配額。

## 租戶網路

- **Overlay 類型**：Geneve 隧道
- **傳輸網路**：VLAN 100（vm-int），子網路 10.0.0.0/24
- **MTU**：租戶網路為 1442（Neutron 已扣除 Geneve 封裝開銷）
- **封裝 port**：UDP 6081

Geneve 隧道建立於所有主機（控制節點與運算節點）之間，經由 vm-int 網路。每個租戶網路會獲得唯一的 VNI（Virtual Network Identifier）以實現隔離。

## OVN 資料流

```mermaid
graph TD
    VM["Tenant VM"]
    OVS["OVS on Compute"]
    Geneve["Geneve Tunnel<br/>VLAN 100 / 10.0.0.0/24"]
    GW["OVN Gateway<br/>(Controller Node)"]
    Provider["Provider Network<br/>(br-ex)"]
    Internet["Internet"]

    VM --> OVS
    OVS -->|East-West| Geneve
    OVS -->|"North-South（SNAT，無 floating IP）"| Geneve
    OVS -->|"North-South（floating IP）"| Provider
    Geneve --> GW
    GW --> Provider
    Provider --> Internet
```

- **東西向流量**（同一租戶內 VM 對 VM）：透過 Geneve 隧道在運算節點之間直接路由，使用 OVN 的分散式虛擬路由。
- **南北向流量，具 floating IP**：由 VM 所在運算節點的 br-ex 直接進出（分散式 floating IP）。
- **南北向流量，無 floating IP**：經由 Geneve 隧道送至控制節點上的 HA gateway chassis，套用 SNAT 後送至 provider network。
- **直接連接 provider network** 的 VM 則不經過 OVN router，直接在 VLAN 2116 上收發流量。

## Octavia（負載平衡器）

Octavia 提供 Load-Balancer-as-a-Service（LBaaS），在服務目錄中註冊於 port 9876。本部署 **僅啟用 OVN provider driver**，不使用 amphora（不會建立專用 haproxy VM）（[ADR-0007](https://github.com/cloud-native-taiwan/infra-labs-ops/blob/main/docs/adr/0007-octavia-ovn-only.md)）。OVN provider 為 L4 負載平衡（TCP/UDP/SCTP），不支援 HTTP L7 policy 與 TLS termination。使用者需在申請時勾選 Load Balancer，才會取得建立負載平衡器所需的角色。
