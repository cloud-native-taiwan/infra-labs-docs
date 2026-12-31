---
sidebar_position: 1
---

# 硬體清單

本頁列出 Infra Labs 機群中每台伺服器的硬體規格。資料來源包括 Kolla-Ansible inventory、SSH 硬體探測結果及 Ceph OSD tree。資料更新於 2026-12。

---

## 伺服器規格

### openstack01

| 元件 | 規格 |
|------|------|
| CPU | AMD EPYC 7282 x2（16C/32T each） |
| 核心 / 執行緒 | 32C / 64T 合計 |
| 記憶體 | 512 GB DDR4 ECC |
| 開機磁碟 | Samsung MZ7WD480 480 GB SSD（原 Intel 730 因故障更換） |
| 資料網卡 | Mellanox ConnectX-4 Lx 2x25GbE（bond0、LACP） |
| 管理網卡 | 2x1GbE 內建 |
| Ceph 磁碟 | Samsung PM983 3.84 TB NVMe (MZ4LB3T8HMLA)、KIOXIA CD6 3.84 TB NVMe (KCD61LUL3T84)、Intel SSDSC2BB01 1.6 TB SATA SSD |

Ceph OSD 權重：osd.3（nvme、3.49 TiB）、osd.6（nvme、3.49 TiB）、osd.2（sata_ssd、1.46 TiB）。Samsung PM983 由 openstack05 移入。

---

### openstack02

| 元件 | 規格 |
|------|------|
| CPU | AMD EPYC 7282 x2（16C/32T each） |
| 核心 / 執行緒 | 32C / 64T 合計 |
| 記憶體 | 512 GB DDR4 ECC |
| 開機磁碟 | SanDisk CloudSpeed 480 GB SSD |
| 資料網卡 | Mellanox ConnectX-4 Lx 2x25GbE（bond0、LACP） |
| 管理網卡 | 2x1GbE 內建 |
| Ceph 磁碟 | KIOXIA CD6 (KCD61LUL3T84) NVMe x2（各 2 namespace，每 namespace 1.92 TB）、Intel SSDSC2BB01 1.6 TB SATA SSD |

Ceph OSD 權重：osd.0（nvme、1.75 TiB）、osd.1（nvme、1.75 TiB）、osd.5（nvme、1.75 TiB）、osd.10（nvme、1.75 TiB）、osd.17（sata_ssd、1.46 TiB）。

---

### openstack04

| 元件 | 規格 |
|------|------|
| CPU | AMD EPYC 7413（24C/48T） |
| 核心 / 執行緒 | 24C / 48T |
| 記憶體 | 256 GB DDR4 ECC |
| 開機磁碟 | Seagate 1200 800 GB SAS SSD x1 |
| 資料網卡 | Mellanox ConnectX-4 Lx 2x25GbE（bond0、LACP） |
| 管理網卡 | 4x1GbE 內建 |
| Ceph 磁碟 | Samsung PM983 3.84 TB NVMe (MZ4LB3T8HALS) x2、Seagate EXOS X18 16 TB HDD (ST16000NM000J)、Toshiba MG08-D 16 TB HDD (MG08ACA16TE) |
| GPU | NVIDIA Tesla T10 x1（整張 PCI passthrough）、AMD Radeon PRO V710（SR-IOV） |

Ceph OSD 權重：osd.9（nvme、3.49 TiB）、osd.13（nvme、3.49 TiB）、osd.8（hdd、14.55 TiB）、osd.37（hdd、14.55 TiB）。

---

### openstack05

| 元件 | 規格 |
|------|------|
| CPU | AMD EPYC 7413（24C/48T） |
| 核心 / 執行緒 | 24C / 48T |
| 記憶體 | 256 GB DDR4 ECC |
| 開機磁碟 | Seagate 15K 900 GB SAS x2 |
| 資料網卡 | Mellanox ConnectX-4 Lx 2x25GbE（bond0、LACP） |
| 管理網卡 | 4x1GbE 內建 |
| Ceph 磁碟 | Intel SSDSC2BB01 1.6 TB SATA SSD、WD Ultrastar DC HC550 16 TB HDD (WUH721816AL)、Seagate 16 TB HDD (ST16000NM001G) |
| GPU | NVIDIA RTX A5000（整張 PCI passthrough）、Intel Arc Pro B50（SR-IOV，切出 2 個 VF） |

Ceph OSD 權重：osd.7（hdd、14.55 TiB）、osd.11（hdd、14.55 TiB）、osd.4（sata_ssd、1.46 TiB）。Samsung PM983 NVMe 已移至 openstack01。

---

### openstack06

| 元件 | 規格 |
|------|------|
| CPU | Intel Xeon Silver 4110（8C/16T） |
| 核心 / 執行緒 | 8C / 16T |
| 記憶體 | DDR4 ECC（純儲存節點，不提供 VM 記憶體） |
| 開機磁碟 | Intel SSDSCKHB12 120 GB SSD x2（md0 RAID） |
| 資料網卡 | Mellanox ConnectX-4 Lx 2x25GbE（bond0、LACP） |
| 管理網卡 | 2x1GbE 內建 |
| Ceph 磁碟 | Seagate X18 16 TB HDD x2 |

Ceph OSD 權重：osd.12（hdd、14.55 TiB）、osd.34（hdd、14.55 TiB）。此節點僅運行 Ceph OSD——不是運算主機或控制節點。

---

## 彙總摘要

### CPU 容量

| 架構 | 節點數 | 核心總數 | 執行緒總數 |
|------|--------|----------|------------|
| x86_64 | 5 | 120 | 240 |

### 記憶體容量

| 主機名稱 | 記憶體 |
|----------|--------|
| openstack01 | 512 GB |
| openstack02 | 512 GB |
| openstack04 | 256 GB |
| openstack05 | 256 GB |
| openstack06 | 不列入（純儲存節點，不提供 VM 記憶體） |

四台 Hypervisor（openstack01、02、04、05）合計 1,536 GB。

### 儲存容量（僅 Ceph OSD）

| 裝置類別 | 主機 | OSD 數量 | 原始容量（TiB） |
|----------|------|----------|----------------|
| NVMe | openstack01、02、04 | 8 | 20.96 |
| SATA SSD | openstack01、02、05 | 3 | 4.38 |
| HDD | openstack04、05、06 | 6 | 87.30 |
| **合計** | **5 台主機** | **17** | **112.64** |

### GPU 與 PCI passthrough

GPU 以 Nova PCI passthrough 提供給 VM，使用者透過 flavor 的 `pci_passthrough:alias` 取得裝置。

| 主機 | 裝置 | Nova PCI alias | 提供方式 |
|------|------|----------------|----------|
| openstack04 | NVIDIA Tesla T10 | `TeslaT10` | 整張卡 passthrough |
| openstack04 | AMD Radeon PRO V710 | `AMD-V710-VF` | SR-IOV VF（目前 1 個） |
| openstack05 | NVIDIA RTX A5000 | `NVIDIA-A5000-24Q` | 整張卡 passthrough（24 GB） |
| openstack05 | Intel Arc Pro B50 | `Intel-Arc-Pro-B50-VF` | SR-IOV VF（共 2 個） |

- 原有的 A5000 半張 vGPU（`NVIDIA-A5000-12Q`）已於 2026-05 移除。
- passthrough GPU 會在開機時預先綁定 `vfio-pci`。僅綁定 `vfio-pci` 並不會讓 NVIDIA GPU 進入低功耗狀態，因此閒置的 Tesla T10 與 RTX A5000 會由一台不受 Nova 管理的小型 VM 載入 NVIDIA 驅動程式來降低功耗；使用者的 VM 啟動前，libvirt hook 會自動釋出該 GPU，VM 結束後再收回。詳見 ops 儲存庫的 [`gpu-idle` role](https://github.com/cloud-native-taiwan/infra-labs-ops/blob/main/ansible/roles/gpu-idle/README.md)。
- Radeon PRO V710 透過 AMD MxGPU（GIM 主機驅動程式）切分 VF，所有 VF 均分 GPU 記憶體，因此每個 VF 的資源量取決於 VF 數量。詳見 [v710-mxgpu.md](https://github.com/cloud-native-taiwan/infra-labs-ops/blob/main/docs/runbooks/v710-mxgpu.md)。
- 使用 GPU passthrough 的 VM 無法 live migration；主機維護時會原地重開機。
- openstack05 為了 Arc Pro B50 的 SR-IOV 支援，使用來自 Debian testing 的較新核心。

### 網卡摘要

每台伺服器透過 2x25GbE（LACP bond）連接至 Arista DCS-7060CX-32S 核心交換器，每台主機提供 50 Gbps 的聚合資料平面頻寬。各主機的 bond slave 介面名稱不同，由 Ansible `network` role 依各主機的 host_vars 設定。管理網卡（1GbE 內建）連接至 Juniper EX3300-48T 及 Juniper NFX250，用於 IPMI 及帶外存取。
