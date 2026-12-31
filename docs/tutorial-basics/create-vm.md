# 建立 VM (Launch Instances)

首先，進入運算 -> [雲實例](https://openstack.cloudnative.tw/project/instances/)，點擊右方 **發動雲實例** 相繼輸入以下內容

- 詳細資訊
    - 雲實例名稱（虛擬機名稱）
    - 計數（虛擬機數量）
- 來源
    - 選擇下方的可用鏡像直接開機（若您需要其他鏡像，請聯繫管理員）
- 類型
    - 虛擬機的規格
- 網路
    - 選擇自己建立的私有網路
    - 或選擇 `publicv4` 直接使用 Public IPv4 地址
- 安全性群組
    - 選擇自己設定好的安全群組。
    在預設情況下，default 安全群組禁止所有外部流量連入
- Key Pair
    - 選擇需要 Access VM 的 SSH Key。

建立 VM 後，會自動建立 `<VM 名稱>.<專案名稱>.infra.cloudnative.tw` 的 DNS record 指至此 VM。

預設登入帳號：

- Ubuntu: ubuntu
- Debian: debian

## VM 類型分別

目前 Infra Labs 提供不同種類的 VM 類型給不同需求的使用者。

根據 VM 所使用的主機 CPU 分為兩種類型

- d1: AMD Epyc Rome 7282 CPU
- d2: AMD Epyc Milan 7413 CPU

## GPU

Infra Labs 有數量有限的 GPU，需要的人可以申請。目前有 NVIDIA RTX A5000、Tesla T10、AMD Radeon PRO V710 和 Intel Arc Pro B50，可用型號與計價方式列在[資源計價](../architecture/operations/resource-pricing.md)。

申請帳號時可在表單的「其餘設備」欄位填寫 GPU；已有帳號的人請寄信到 [infra@cloudnative.tw](mailto:infra@cloudnative.tw)，說明用途和大概的使用時間。

使用 GPU 的 VM 無法線上遷移（live migration），主機維護時會隨主機原地重新開機。

請避免對使用 NVIDIA GPU 的 VM 執行 suspend：主機重新開機後，已 suspend 的 VM 可能無法恢復（resume），此時請改用硬重啟（hard reboot）啟動。
