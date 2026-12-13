---
sidebar_position: 4
sidebar_label: "運算架構"
---

# 運算架構

Infra Labs 的運算與儲存由五台實體伺服器組成（其中四台運行 OpenStack Nova），全部部署於單一機櫃中，透過 25GbE LACP 上行鏈路連接至 Arista 核心交換器。

## 機群摘要

| 指標 | 數值 |
|------|------|
| 伺服器總數 | 5（全部為 x86_64） |
| CPU 核心總數 | 120 實體核心 |
| Hypervisor 記憶體總量 | 1,536 GB（openstack01、02、04、05） |
| 啟用的 Hypervisor | 4（openstack01、02、04、05） |
| GPU 節點 | 2（openstack04、05） |
| 控制節點 | 3（openstack01、02、04） |
| 純儲存節點 | 1（openstack06） |

此機群刻意採用異質組態。兩個世代的 AMD EPYC 處理器提供主要的運算能力，而一台較舊的 Xeon Silver 伺服器貢獻儲存容量。並非所有節點都承擔每種角色——詳細的配置矩陣請參閱節點角色頁面。

## 設計原則

- **運算與儲存融合**——大多數伺服器同時運行 Nova compute 和 Ceph OSD daemon，最大化硬體使用率。
- **三節點控制平面**——OpenStack 控制節點分佈於 openstack01、openstack02 和 openstack04，為 MariaDB Galera、RabbitMQ 及 OVN 資料庫提供 quorum。
- **25GbE 資料平面**——每個節點透過 2x25GbE LACP bond 連接，確保 VM 流量和 Ceph 複製皆有充足頻寬。

## Nova 資源分配

| 設定 | 值 | 說明 |
|------|-----|------|
| `cpu_allocation_ratio` | 4.0 | vCPU 超額配置 4 倍 |
| `ram_allocation_ratio` | 1.0 | 自 2026-12 起不再超額配置記憶體。NUMA flavor 會將 VM 記憶體嚴格綁定在單一 NUMA 節點上，超額配置容易造成該節點 OOM |
| `reserved_host_memory_mb` | 65536 | 每台 Hypervisor 保留 64 GiB 給主機本身及 Ceph OSD |
| NUMA 配置策略 | packing | 先填滿一個 NUMA 節點再使用下一個，讓另一個節點保留給大型 VM |
| CPU 模式 | `host-passthrough` | VM 可看到主機 CPU 的完整指令集 |
| RBD 磁碟快取 | 停用（`network=none`） | 實測啟用 librbd cache 沒有帶來效益，因此維持停用 |

排程器另外啟用了 `PciPassthroughFilter`、`NUMATopologyFilter` 及 `AggregateInstanceExtraSpecsFilter`，用於 GPU 及特殊 flavor 的配置。

## 子頁面

- [硬體清單](hardware-inventory.md)——各節點的 CPU、RAM、磁碟、NIC 及 GPU 規格
- [節點角色與服務配置](node-roles.md)——各主機上運行的 OpenStack 和 Ceph 服務
- [多架構支援](multi-arch.md)——目前沒有 ARM 節點
