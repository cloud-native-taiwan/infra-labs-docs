---
sidebar_position: 1
---

# 控制平面與高可用性

OpenStack 控制平面運行於三個控制節點 -- `openstack01`、`openstack02` 和 `openstack04` -- 為所有 API 服務和叢集後端提供 active-active 高可用性。

## HA 概覽

```mermaid
graph TD
    Client([外部使用者])
    Svc([內部服務])
    EVIP["外部 VIP<br/>192.168.113.253"]
    IVIP["內部 VIP<br/>192.168.113.252"]
    LB["HAProxy + Keepalived<br/>（三個控制節點皆有，VIP 由其中一台持有）"]
    OS01["openstack01<br/>(controller)"]
    OS02["openstack02<br/>(controller)"]
    OS04["openstack04<br/>(controller)"]

    Client -->|HTTPS| EVIP
    Svc -->|HTTP| IVIP
    EVIP --> LB
    IVIP --> LB
    LB --> OS01
    LB --> OS02
    LB --> OS04

    subgraph MariaDB Galera Cluster
        G01["Galera Node<br/>openstack01"]
        G02["Galera Node<br/>openstack02"]
        G04["Galera Node<br/>openstack04"]
        G01 <--> G02
        G02 <--> G04
        G04 <--> G01
    end

    subgraph RabbitMQ Cluster
        R01["RabbitMQ<br/>openstack01"]
        R02["RabbitMQ<br/>openstack02"]
        R04["RabbitMQ<br/>openstack04"]
        R01 <--> R02
        R02 <--> R04
        R04 <--> R01
    end

    subgraph OVN Databases
        NB["OVN NB DB<br/>(01/02/04)"]
        SB["OVN SB DB<br/>(01/02/04)"]
        ND["ovn_northd<br/>(控制節點，active/standby)"]
        SR["SB Relay<br/>(控制節點)"]
        NB --> ND
        SB --> SR
    end

    OS01 --> G01
    OS02 --> G02
    OS04 --> G04
    OS01 --> R01
    OS02 --> R02
    OS04 --> R04
```

## 虛擬 IP 與負載平衡

| 元件 | 詳細資訊 |
|------|----------|
| **內部 VIP** | 192.168.113.252，位於 VLAN 1113（API 網路），供服務間及內部端點使用 |
| **外部 VIP** | 192.168.113.253，對應公開端點 openstack.cloudnative.tw（TLS 於 HAProxy 終結）；此為私有位址，公開流量經邊界的位址轉換後抵達 |
| **協定** | VRRP，用於控制節點之間的 VIP 故障轉移 |

- **HAProxy** 與 **Keepalived** 皆運行於三個控制節點（`openstack01`、`openstack02`、`openstack04`）。HAProxy 將 API 請求負載平衡至三個控制節點上的後端服務；僅持有 VIP 的節點會實際接收流量。
- **Keepalived** 以 VRRP 管理內部與外部兩個 VIP。若持有 VIP 的控制節點故障，另一個控制節點會在數秒內接管。
- Horizon 與所有公開 API 皆位於 `openstack.cloudnative.tw`。Skyline 主控台（`console.cloudnative.tw`）則經由部署主機上的邊界 HAProxy 對外提供。

## 叢集服務

### MariaDB Galera

- **節點**：openstack01、openstack02、openstack04
- **複寫方式**：同步多主（Galera wsrep）
- **連線路由**：ProxySQL 在 Galera 叢集前方提供連線池與查詢路由
- **Quorum**：需要 3 個節點中的 2 個才能維持寫入可用性

### RabbitMQ

- **節點**：openstack01、openstack02、openstack04
- **用途**：所有 OpenStack 服務通訊的 AMQP 訊息代理（Nova、Neutron、Cinder 等）
- **版本**：RabbitMQ 4.3（Kolla-Ansible 2026.2 隨附），叢集中繼資料以 Khepri（Raft）儲存
- **佇列類型**：持久佇列一律為 quorum queue（Raft 複寫）；RPC 回覆等暫時性佇列維持 classic 非持久佇列
- **Quorum**：需要 3 個節點中的 2 個才能維持佇列可用性

### OVN 資料庫

- **OVN Northbound DB**：分散於三個控制節點
- **OVN Southbound DB**：分散於三個控制節點
- **ovn_northd**：部署於控制節點群組，以 active/standby 方式運作（將 NB 資料庫條目轉換為 SB 資料庫條目）
- **SB Relay**：部署於控制節點群組，減少運算節點對 SB 資料庫的直接連線，提升擴展性

### Memcached

- 運行於所有三個控制節點
- 為 Keystone token 驗證及其他服務提供 session 快取

### Valkey + Sentinel

- **Valkey**：Redis 相容的分支，作為快取層使用
- **Sentinel**：為 Valkey 實例提供自動故障轉移
- 運行於控制節點，處理 session 與快取資料（自 2026.1 起，Horizon 的 session 亦存放於 Valkey）

### OpenSearch

- **節點**：openstack01、openstack02、openstack04（隨控制平面分散於三個控制節點）
- **用途**：
  - CloudKitty（`rating` 服務）計價資料的儲存後端。Kolla-Ansible 2026.1 移除了 influxdb 部署，OpenSearch 取而代之成為 CloudKitty 的 storage v2 後端
  - 各服務日誌（Fluentd 匯入的 `flog-*` 索引），僅短期保留（數天），用於近期故障排查
- **內部端點**：`http://192.168.113.252:9200`
- **OpenSearch Dashboards**：已部署，僅限內部存取（未對外公開）
- 計價的細節（費率、計算方式、顯示計費政策）詳見[資源計價方式](../operations/resource-pricing.md)

## Quorum 需求

所有叢集服務（MariaDB Galera、RabbitMQ、OVN NB/SB 資料庫）皆使用 quorum 模型，要求多數節點可用：

| 叢集 | 節點數 | Quorum | 可容忍故障數 |
|------|--------|--------|-------------|
| MariaDB Galera | 3 | 2 | 1 |
| RabbitMQ | 3 | 2 | 1 |
| OVN NB/SB DB | 3 | 2 | 1 |

**若失去 2 個控制節點，將導致整個控制平面中斷。** 運算節點上既有的 VM 工作負載會繼續運行，但在 quorum 恢復之前，將無法執行任何 API 操作（建立、刪除、遷移）。
