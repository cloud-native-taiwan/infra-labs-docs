---
sidebar_position: 2
---

# 災難復原

本文件描述 Infra Labs 基礎設施的備份清單、復原情境及 RTO/RPO 考量。

## 備份清單

| 資產 | 保護方式 | 備註 |
|------|----------|------|
| 設定檔 | Git 儲存庫（[infra-labs-ops](https://github.com/cloud-native-taiwan/infra-labs-ops)） | 權威的事實來源 |
| 機密資料 | 設定檔儲存庫中的 Ansible Vault 加密 | Vault 密碼由管理員保管，不納入 Git |
| Ceph 資料 | 透過複寫保護（租戶 pool 為 size=3） | 不能替代備份 |
| MariaDB | 由部署主機排程執行 `kolla-ansible mariadb-backup`：每週一次完整備份、其餘每日增量備份（[ADR-0020](https://github.com/cloud-native-taiwan/infra-labs-ops/blob/main/docs/adr/0020-mariadb-backup.md)）；備份逾期未成功時會告警 | 備份存放於 openstack04，保留最新 4 份完整備份及其增量備份；目前沒有異地副本 |
| OpenStack 映像檔（Glance） | 位於 Ceph「images」pool（HDD，size=3） | |
| Cinder 磁碟區 | 位於 Ceph「volumes」pool（NVMe，size=3） | |
| 快取資料 | 位於 Ceph「volumes-sata-ssd」pool（size=2） | 僅存放可重建的維運快取（[ADR-0026](https://github.com/cloud-native-taiwan/infra-labs-ops/blob/main/docs/adr/0026-sata-ssd-cache-pool-replication.md)） |
| Cinder 備份 | 位於 Ceph「backups」pool（HDD，size=3） | |

> 租戶 VM 與磁碟區的資料不另行備份。使用者應自行備份重要資料。

## 復原情境

### 1. 單一運算節點故障

- Nova 將 VM 疏散至剩餘的 hypervisor。
- Ceph 在存活的主機間重新平衡 OSD。
- 復原：更換硬體、重新安裝作業系統、將節點重新加入叢集。

### 2. 單一控制節點故障

- Galera、RabbitMQ、Ceph MON 和 OVN 維持 quorum。
- 服務在 degraded 模式下持續運作。
- 復原：更換硬體並透過 kolla-ansible 重建控制節點。

### 3. 兩個控制節點故障

- Galera、RabbitMQ、Ceph MON 和 OVN 失去 quorum。
- 服務無法接受寫入；讀取可能短暫維持。
- 復原：需要以 `kolla-ansible mariadb-recovery` 復原 Galera、確認 RabbitMQ 重新組成多數，並復原 Ceph MON。預期會有顯著的停機時間。

### 4. Arista 核心交換器故障

- 全面網路中斷。所有資料平面流量停止。
- 復原：更換硬體並還原設定。交換器設定應進行版本控制。更換交換器等需要全叢集停機的作業，依照全叢集關機與冷啟動程序進行（見下方「復原程序」）。

### 5. 整個站點毀損

- 實體站點完全損毀。
- 復原：使用 Git 儲存庫從零開始重新部署。運算和網路服務可以重建；由於 Ceph 資料與 MariaDB 備份目前皆無異地副本，租戶資料與 OpenStack 資料庫將會遺失。

## 復原程序

以下程序維護於 [infra-labs-ops](https://github.com/cloud-native-taiwan/infra-labs-ops) 儲存庫：

- [全叢集關機與冷啟動](https://github.com/cloud-native-taiwan/infra-labs-ops/blob/main/docs/runbooks/cluster-power.md) -- 由維運人員在場執行的 `cluster-shutdown.yml` / `cluster-startup.yml`，涵蓋計畫性停機（例如更換交換器）與非預期斷電後的復原。
- [滾動重開機](https://github.com/cloud-native-taiwan/infra-labs-ops/blob/main/docs/runbooks/rolling-reboot.md) -- 逐台重開主機（[ADR-0033](https://github.com/cloud-native-taiwan/infra-labs-ops/blob/main/docs/adr/0033-rolling-reboot-playbook.md)）。
- 健康檢查閘門 -- 破壞性操作前的叢集冗餘檢查（[ADR-0017](https://github.com/cloud-native-taiwan/infra-labs-ops/blob/main/docs/adr/0017-health-gate.md)）。

## RTO/RPO 分析

<!-- TODO: Define target RTO/RPO based on community SLA expectations -->

以下因素影響復原時間：

- **硬體採購**：前置時間最長。現場備用硬體可顯著降低 RTO。
- **自動化部署**：Kolla-ansible 能夠相對快速地重新安裝服務。
- **Ceph 重新平衡**：取決於資料量和叢集健康狀態。大型 pool 可能需要數小時才能完成重新平衡。
- **手動介入**：兩個控制節點故障和整個站點毀損需要大量的手動作業。

在正式 RTO/RPO 目標定義之前，實際的復原預期如下：

| 情境 | 預估 RTO | 資料遺失風險 |
|------|----------|-------------|
| 單一運算節點 | 數小時（有備用硬體） | 無（Ceph 複寫） |
| 單一控制節點 | 數小時 | 無 |
| 兩個控制節點 | 數小時至一天 | 可能（若有進行中的寫入） |
| 核心交換器 | 數小時（有備用硬體） | 無（資料完好存於主機上） |
| 整個站點毀損 | 數天至數週 | 高（除非存在異地備份） |
