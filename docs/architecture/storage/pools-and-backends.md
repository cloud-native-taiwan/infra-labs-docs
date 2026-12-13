---
sidebar_position: 3
---

# Pool 與 OpenStack 整合

本頁記錄叢集中的每個 Ceph pool，並將各 pool 對映至其 OpenStack 使用者。Pool 設定資料來源為 `ceph osd pool ls detail` 及 ops repo 的 Ceph 組態，更新於 2026-12。

---

## Pool 清單

| Pool ID | Pool 名稱 | CRUSH 規則 | Size | Min Size | 壓縮 | 應用 | OpenStack 服務 |
|---------|-----------|-----------|------|----------|------|------|----------------|
| 1 | .mgr | replicated_nvme | 3 | 2 | 無 | mgr | Ceph 內部（MGR 模組資料） |
| 2 | volumes | replicated_nvme | 3 | 2 | 無 | rbd | Cinder——NVMe volume 層級 |
| 3 | vms | replicated_nvme | 3 | 2 | 無 | rbd | Nova——ephemeral disks |
| 6 | backups | replicated_hdd | 3 | 2 | lz4 | rbd | Cinder Backup |
| 7 | .rgw.root | replicated_nvme | 3 | 2 | 無 | rgw | RGW 內部（realm/zone 設定） |
| 8 | default.rgw.log | replicated_nvme | 3 | 2 | 無 | rgw | RGW 操作日誌 |
| 9 | default.rgw.control | replicated_nvme | 3 | 2 | 無 | rgw | RGW control/watch-notify |
| 10 | default.rgw.meta | replicated_nvme | 3 | 2 | 無 | rgw | RGW 使用者及 bucket metadata |
| 11 | default.rgw.buckets.index | replicated_nvme | 3 | 2 | 無 | rgw | RGW bucket listing index |
| 19 | default.rgw.buckets.non-ec | replicated_nvme | 3 | 2 | 無 | rgw | RGW non-EC multipart/versioned 資料 |
| 20 | volumes-sata-ssd | replicated_sata_ssd | 2 | 1 | 無 | rbd | Cinder——維運端快取 volume（僅可重建資料） |
| 26 | images | replicated_hdd | 3 | 2 | lz4 | rbd | Glance——作業系統映像 |
| 28 | default.rgw.buckets.data | replicated_hdd | 3 | 2 | lz4 | rgw | RGW bucket 資料（S3/Swift 物件） |

**合計**：13 個 pool。原本的 `testbench` 測試 pool 已於 2026-07 刪除，且刪除後已重新停用 pool 刪除（`mon_allow_pool_delete=false`）。HDD pool 採用 `lz4`／`aggressive` 壓縮（僅影響啟用後的新寫入）；NVMe pool 不壓縮，避免在延遲敏感的層級增加 CPU 負擔。

---

## 依層級分組的 Pool

### NVMe 層級（replicated_nvme、size=3）

| Pool | 用途 |
|------|------|
| volumes | 主要 Cinder volume pool——最高效能 |
| vms | 運行中 instance 的 Nova ephemeral disks |
| .mgr | Ceph MGR 內部資料 |
| .rgw.root | RGW realm 與 zone 設定 |
| default.rgw.log | RGW 操作日誌 |
| default.rgw.control | RGW watch-notify |
| default.rgw.meta | RGW 使用者及 bucket metadata |
| default.rgw.buckets.index | RGW bucket listing index |
| default.rgw.buckets.non-ec | RGW non-EC multipart/versioned 資料 |

RGW metadata 和 index pool 放置於 NVMe 上，以確保低延遲的 bucket listing 和 metadata 操作，即使大量物件資料位於 HDD 上亦然。

### SATA SSD 層級（replicated_sata_ssd、size=2）

| Pool | 用途 |
|------|------|
| volumes-sata-ssd | 維運端擁有的快取 volume，只存放可重建的資料 |

此 pool 設定為 **size=2、min_size=1**，意即僅維持兩份副本，且在僅剩單一存活副本時仍可繼續 I/O。這是刻意接受的風險：pool 內的資料全部可以重建，遺失時只需重新暖機。此 pool 不是提供給租戶存放資料的儲存層級，所有面向租戶的 pool 均維持 size=3、min_size=2。

### HDD 層級（replicated_hdd、size=3）

| Pool | 用途 |
|------|------|
| backups | Cinder Backup 目標 |
| images | Glance 映像儲存 |
| default.rgw.buckets.data | RGW S3/Swift 物件資料 |

HDD pool 儲存通常為一次寫入、偶爾讀取的資料（映像、備份），或受惠於以較低成本獲得大容量的資料（物件儲存）。這些 HDD OSD 的 WAL/DB 與資料共置於同一顆 HDD，沒有獨立的 SSD 加速，因此大量寫入（例如上傳大型映像或快照）會明顯慢於 NVMe 層級。

---

## OpenStack 整合細節

### Nova（運算）

- **驅動程式**：librbd
- **Pool**：`vms`
- **行為**：Instance 的 ephemeral disks 以 RBD image 形式建立於 `vms` pool 中。當 instance 刪除時，ephemeral disk 隨之移除。自 2026-05 起，raw 格式的 Glance 映像可直接以 copy-on-write clone 建立磁碟（見下方 Glance 一節）。
- **磁碟快取**：librbd cache 停用（`disk_cachemodes = network=none`）。實測啟用後沒有帶來效益，因此維持停用。
- **層級**：NVMe（運行中工作負載的低延遲 I/O）

### Cinder（區塊儲存）

Cinder 配置了多個 RBD 後端，每個對映至一個 Ceph pool 並以 volume type 呈現：

| Volume Type | Pool | CRUSH 規則 | Size | 層級 |
|------------|------|-----------|------|------|
| NVMe（預設） | volumes | replicated_nvme | 3 | NVMe |
| SATA SSD（維運用） | volumes-sata-ssd | replicated_sata_ssd | 2 | SATA SSD |

租戶的 volume 一律使用預設的 `NVMe` type。`rbd-sata-ssd` 後端只用於維運端可重建的快取 volume，請勿存放無法重建的資料。

cinder-volume 目前運行於 openstack01、openstack02，尚未設定 active-active 叢集，因此每個 volume 歸屬於其中一台主機的 cinder-volume；該主機的服務停止時，該 volume 暫時無法刪除、擴充、建立快照或變更 type。

### Cinder Backup

- **驅動程式**：RBD
- **Pool**：`backups`
- **層級**：HDD（備份保留的大容量儲存）

### Glance（映像服務）

- **後端**：RBD store
- **Pool**：`images`
- **層級**：HDD
- **壓縮**：lz4（aggressive，2026-07 起的新寫入）
- **Thin provisioning**：已啟用（`rbd_thin_provisioning`），上傳時略過全零區塊，稀疏的快照或 shelve 映像寫入量大幅減少。
- **行為**：映像以 RBD image 形式儲存。自 2026-05 起 Glance 公開映像位置（`show_image_direct_url`、`show_multiple_locations`），Nova 與 Cinder 可在同一 Ceph 叢集中直接從 **raw 格式** 映像進行 copy-on-write clone，不必下載再轉換。qcow2 等非 raw 映像仍需完整轉換。

### RGW（物件儲存——S3/Swift）

- **Daemon**：3 個 RGW instance 分別運行於 openstack01、openstack02、openstack04（single zone）
- **S3 端點**：`s3.cloudnative.tw:6780`
- **Keystone 整合**：RGW 透過 Keystone 進行身分驗證，使 OpenStack 使用者可用既有憑證存取 S3 相容的物件儲存。
- **Data pool**：`default.rgw.buckets.data`，位於 HDD 層級
- **Index pool**：`default.rgw.buckets.index`，位於 NVMe 層級（用於快速 bucket listing）
- **Metadata pool**：`default.rgw.meta`，位於 NVMe 層級

---

## Placement Group 策略

PG 數量由 Ceph 的 PG autoscaler 管理，因此本頁不列出各 pool 的 PG 數（數值會隨資料量變動）。

- `volumes` 與 `images` 設定 `bulk true`，讓 autoscaler 依穩定狀態的容量預先配置足夠的 PG。
- `mon_target_pg_per_osd` 固定為 100、`mon_max_pg_per_osd` 固定為 250，沿用 Tentacle 的預設值，避免升級至 Umbrella 後預設值加倍，造成 WAL/DB 共置的 HDD 大量 PG 分裂。日後會在評估後再刻意調高。
- Balancer 使用 `upmap-read` 模式，同時平衡資料與讀取分佈。

---

## 容量規劃注意事項

- `volumes` pool（NVMe）為效能最敏感的部分，分佈於 3 台主機上的 8 個 NVMe OSD。應密切監控使用率——NVMe 原始容量僅 20.96 TiB（未計複製額外負擔）。
- `volumes-sata-ssd` pool 以降低的冗餘度運作（size=2）。若一台具有 SATA SSD OSD 的主機遺失，部分物件可能暫時僅存在單一副本。此 pool 只能存放可重建的資料。
- `images` pool 將 Glance 映像儲存於 HDD 上。以 copy-on-write clone 建立的磁碟在被改寫之前，未修改的區塊仍會從 HDD 上的父映像讀取，因此 HDD 延遲仍會影響 instance 的開機與冷資料讀取。
- HDD 上的 RGW bucket 資料適合預期的工作負載（歸檔、artifact 儲存）。若需要低延遲的 S3 存取，可另行設定以 NVMe 為後端的 data pool。
