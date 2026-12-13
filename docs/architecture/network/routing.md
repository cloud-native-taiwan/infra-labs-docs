---
sidebar_position: 3
---

# 路由與 BGP

## 概述

Arista DCS-7060CX-32S 作為邊界路由器，在專用的 VRF 中執行 BGP，透過 2x100G bond (Po1001) 與上游轉接供應商 (AS 38008, Apernet / TAIFO) peering，並宣告台灣位址區塊前綴。

內部路由由 Arista SVI 處理運算/API VLAN，管理 NAT 則由 NFX250 JunOS 負責。

---

## BGP Peering 圖

```mermaid
graph TB
    subgraph "AS 38008 -- Apernet / TAIFO"
        upstream["Upstream Router"]
    end

    subgraph "Arista DCS-7060CX-32S -- Po1001 (2x100G)"
        tw_bgp["AS 147035<br/>專用 VRF"]
    end

    upstream -- "eBGP IPv4 + IPv6" --> tw_bgp

    tw_bgp -- "103.122.116.0/23<br/>103.122.116.0/22<br/>2403:8ec0::/48" --> upstream
```

---

## BGP 設定摘要

| 參數 | 值 |
|------|-----|
| 本地 AS | 147035 |
| 上游 AS | 38008 (Apernet / TAIFO) |
| 位址族 | IPv4 + IPv6（雙棧 eBGP） |
| Peering 鏈路 | 點對點 VLAN，承載於 Po1001 |

### 宣告前綴

| AFI | 前綴 |
|-----|------|
| IPv4 | 103.122.116.0/23 |
| IPv4 | 103.122.116.0/22 |
| IPv6 | 2403:8ec0::/48 |

### 路由政策

- **出站**：以 prefix list 限制只宣告本站的台灣位址區塊（IPv4 與 IPv6 各自一組）。
- **入站**：所有自 eBGP 學習的路由都會被標記，並以 FIB 政策阻止其安裝至硬體轉發表；eBGP 路由僅用於 BGP 最佳路徑選擇，對外流量則依循預設路由送往上游。
- **頻寬限制**：上游 peering 鏈路設有雙向速率限制，以控制對外頻寬使用。

---

## 靜態路由

| 範圍 | 目的地 | 下一跳 |
|------|--------|--------|
| Management（預設 VRF） | 0.0.0.0/0 | NFX250（OOB 管理閘道） |
| BGP VRF（台灣） | 0.0.0.0/0 | 上游路由器 |

---

## IPv6 Router Advertisement

| VLAN | RA 間隔 | RA 存活時間 | DNS 伺服器 |
|------|---------|-------------|------------|
| 2116 (tw-pub) | 360 s | 3600 s | 2606:4700:4700::1111 (Cloudflare) |

---

## 上游實體路徑

連接至 AS 38008 的上游鏈路為 2x100G LACP bond：

| 參數 | 值 |
|------|-----|
| Port-Channel | Po1001 |
| 成員介面 | Et31/1, Et32/1 |
| 速率 | 2 x 100 Gbps |
| 對端 | AS 38008 (Apernet / TAIFO) |

---

## 內部路由

### Arista SVI 閘道

Arista 為以下 VLAN 提供 L3 閘道介面 (SVI)，使運算節點與上游之間的流量得以路由：

| VLAN | 名稱 | 用途 |
|------|------|------|
| 1113 | API | OpenStack API 網路 |
| 2116 | tw-pub | 台灣公用網路（provider network 與浮動 IP） |

### 管理網路路由

| 範圍 | 閘道 | 網路 |
|------|------|------|
| 管理 VLAN 3000 | NFX250 JunOS (192.168.0.254) | 192.168.0.0/24 |
| 運算節點預設路由 | 192.168.0.254 via eno1 | 管理網路 |

### Ceph 儲存網路

Ceph 流量僅為 L2，不需要路由：

- **公用網路：** VLAN 1114 (192.168.114.0/24) -- 客戶端至 OSD
- **叢集網路：** VLAN 1115 (192.168.115.0/24) -- OSD 複製

---

## NAT（管理流量出站）

NFX250 JunOS 為需要存取網際網路的管理平面流量（套件更新、NTP 等）提供 NAT：

| 參數 | 值 |
|------|-----|
| NAT 閘道 | NFX250 JunOS (fw1) |
| 公用介面 | VLAN 2116 上的 NFX250 公用位址 |
| 內部子網 | 管理網路 (192.168.0.0/24) 及相關 OOB 網路 |
| 功能 | 出站管理流量的來源 NAT |
