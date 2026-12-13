---
sidebar_position: 1
---

# 高可用性分析

本文件評估 Infra Labs 基礎設施中每個關鍵元件的高可用性狀態，識別單點故障，並提供優先順序建議。

## 元件 HA 矩陣

| 元件 | 實例數 | Quorum | 影響（失去 1 節點） | 影響（失去 2 節點） |
|------|--------|--------|---------------------|---------------------|
| OpenStack API（HAProxy+Keepalived） | 3 active-active | 不適用 | degraded，仍可運作 | degraded，仍可運作 |
| MariaDB Galera + ProxySQL | 3 節點叢集 | 2/3 | 正常運作 | 叢集停止 |
| RabbitMQ | 3 節點叢集 | 2/3 | 正常運作 | 叢集停止 |
| Ceph MON | 3 個 monitor | 2/3 | 正常運作 | 唯讀/停止 |
| Ceph MGR | 2（1 active，1 standby） | 1/2 | 故障轉移至 standby | 無法管理 |
| Ceph OSD（NVMe，size=3） | 跨 3-4 主機 | 不適用 | degraded，復原中 | 資料有風險 |
| Ceph OSD（SATA SSD，size=2，僅存放可重建的快取資料） | 跨 3 主機 | 不適用 | 剩餘 1 份副本（min_size=1） | 快取需重新建立 |
| Ceph OSD（HDD，size=3） | 跨 3 主機 | 不適用 | degraded，無備用主機 | 資料有風險 |
| OVN NB/SB DB | 3 控制節點 | 2/3 | 正常運作 | 網路控制中斷 |
| Arista 核心交換器 | 1 台設備 | 不適用 | 全面網路中斷 | 不適用 |
| NFX250 邊界 | 1 台設備 | 不適用 | NAT/VPN/管理閘道中斷 | 不適用 |
| 部署主機（deploy01，NFX250 上的 VM） | 1 台 VM | 不適用 | Skyline 主控台、映像檔 registry 及排程工作中斷 | 不適用 |
| EX3300 管理交換器 | 1 台設備 | 不適用 | 無法遠端存取 IPMI | 不適用 |

## 單點故障（SPoF）

1. **Arista DCS-7060CX-32S** -- 最關鍵的單點故障。此單一核心交換器承載所有資料平面流量。其故障將導致所有租戶的服務完全中斷。
2. **NFX250（fw1）** -- 單一邊界路由器。其故障將移除 NAT 出站、管理員 VPN 存取及管理網路預設閘道。管理員將失去遠端存取，管理主機將失去網際網路連線。由於部署主機也運行於 NFX250 上，部署主機的服務也會一併中斷。
3. **部署主機（deploy01）** -- 運行 Kolla-Ansible、Harbor 映像檔 registry、提供 Skyline 主控台（`console.cloudnative.tw`）的邊界 HAProxy，以及憑證更新、MariaDB 備份、帳號自動化與用量報表等排程工作。其故障不影響既有 VM 與 OpenStack API，但 Skyline 主控台、映像檔拉取與所有排程維運工作會停止。
4. **EX3300-48T** -- 單一管理交換器。其故障將移除遠端 IPMI 存取，需要現場處理。

### 已接受的風險：SATA SSD 層

`volumes-sata-ssd` pool 維持 size=2、min_size=1。此 pool 僅存放維運人員擁有、可重新建立的快取資料；失去此 pool 只需重新暖機，不會遺失資料。提升至 size=3 會使該裝置類別的使用率過高、失去主機故障時的重新平衡空間，因此維持現狀（[ADR-0026](https://github.com/cloud-native-taiwan/infra-labs-ops/blob/main/docs/adr/0026-sata-ssd-cache-pool-replication.md)）。所有租戶使用的 pool 皆為 size=3、min_size=2。

## 依主機的 failure domain 分析

### openstack01 故障

- 失去 1 個控制節點、1 個運算節點。
- Ceph MON quorum 仍完整（剩餘 2/3）。
- 若 active Ceph MGR 位於此主機，由 standby 接管。
- SNAT 流量轉移至其他 OVN gateway chassis。
- Ceph NVMe pool degraded（剩餘 2 台具有 NVMe 的主機）。

### openstack02 故障

- 與 openstack01 相同。

### openstack04 故障

- 控制節點/運算節點影響與 openstack01 相同。
- 若另一個控制節點已故障，失去最後一個控制節點可能導致 quorum 遺失。
- 使用 GPU passthrough 的 VM 無法即時遷移，會隨主機一同中斷。

### openstack05 故障

- 失去 1 個運算節點及 Ceph OSD。
- 無控制平面影響。
- SATA SSD pool 減少至 2 台主機。
- 使用 GPU passthrough 的 VM 無法即時遷移，會隨主機一同中斷。

### openstack06 故障

- 僅失去 Ceph HDD OSD（此主機無運算角色）。
- 對運算的影響極小。
- HDD pool 減少至 2 台主機。

## 維運上的保護措施

- **健康檢查閘門（health gate）**：重開機、升級、網路變更等具破壞性的操作前，會先確認 Galera、RabbitMQ、OVN、Ceph 等叢集具備承受單一節點中斷的冗餘，條件不符即中止（[ADR-0017](https://github.com/cloud-native-taiwan/infra-labs-ops/blob/main/docs/adr/0017-health-gate.md)）。
- **滾動重開機**：以 Ansible playbook 逐台重開主機，每台之間都通過健康檢查（[ADR-0033](https://github.com/cloud-native-taiwan/infra-labs-ops/blob/main/docs/adr/0033-rolling-reboot-playbook.md)）。
- **控制平面告警**：叢集服務異常會即時告警，詳見[監控與可觀測性](monitoring-gaps.md)。

## 建議（依優先順序）

1. **新增冗餘核心交換器或 MLAG 配對** -- 消除最關鍵的單點故障。
2. **降低對部署主機的依賴** -- 例如將 Skyline 主控台路由或映像檔 registry 移出單一 VM。
3. **新增第 4 個 Ceph MON/MGR**，提升超越 2/3 quorum 最低要求的容錯能力。
4. **定期演練復原程序**，以降低 MTTR。
