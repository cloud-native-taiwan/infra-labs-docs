---
sidebar_position: 4
---

# 身分與存取管理

Keystone 為 Infra Labs 部署中的所有 OpenStack 服務提供身分識別、驗證與授權。

## Keystone 設定

- **Token 格式**：Fernet token（對稱金鑰加密，無需持久化儲存）
- **Region**：RegionOne
- **公開端點**：`https://openstack.cloudnative.tw:5000`
- **內部端點**：`http://192.168.113.252:5000`

### Fernet 金鑰分發

Kolla-Ansible 部署了兩個容器用於 Fernet 金鑰管理：

- **keystone_fernet**：處理 Fernet token 的建立與驗證。金鑰會定期輪換以限制 token 的有效時間窗口。
- **keystone_ssh**：提供基於 SSH 的金鑰同步，跨三個控制節點（openstack01、openstack02、openstack04），使任一控制節點皆可驗證由其他控制節點簽發的 token。

## 服務帳號

每個 OpenStack 服務使用 `service` 專案中的專屬服務帳號向 Keystone 進行驗證。這些帳號由 Kolla-Ansible 自動建立：

- Nova（compute）
- Neutron（network）
- Glance（image）
- Cinder（block-storage）
- Swift / RGW（object-store）
- Heat（orchestration）
- Designate（dns）
- Octavia（load-balancer）
- Placement
- Skyline（dashboard）
- CloudKitty（rating）

## 使用者上線與帳號生命週期

帳號的建立、到期與刪除由維運儲存庫中的帳號自動化工具處理（[ADR-0021](https://github.com/cloud-native-taiwan/infra-labs-ops/blob/main/docs/adr/0021-account-lifecycle-automation.md)）：

1. 使用者透過社群表單提交申請，管理員審核並核准。
2. 自動化工具在 Keystone 中建立使用者與專案、套用配額，並依申請內容指派角色（例如申請 Load Balancer 時額外指派 `load-balancer_member`）。
3. 初始密碼僅以 Email 寄給使用者本人（[ADR-0029](https://github.com/cloud-native-taiwan/infra-labs-ops/blob/main/docs/adr/0029-initial-credential-delivery.md)）；首次登入時必須變更密碼。
4. 帳號到期前會寄送提醒信；到期並經過寬限期後，使用者會在 Keystone 中被停用。使用者回覆提醒信、經管理員核准後即可續期並重新啟用。
5. 刪除帳號與其所有資源需由管理員手動確認，並在寄出刪除預覽後經過數天的等待期才會執行。

## 密碼與登入政策

- Keystone 強制密碼複雜度（需包含大小寫字母與數字，並有最小長度要求）。
- 初始密碼僅能使用一次，首次登入時必須變更。
- 連續多次登入失敗會暫時鎖定帳號。
- 目前未對租戶強制啟用 TOTP 等多因素驗證（[ADR-0028](https://github.com/cloud-native-taiwan/infra-labs-ops/blob/main/docs/adr/0028-keystone-totp-archived.md)）。
- 維運端會監測 Keystone 驗證失敗的異常激增。

## 預設配額

申請時可在表單上填寫 vCPU、記憶體與儲存空間需求；未填寫的欄位套用預設配額。配額增加可透過社群管道提出申請，管理員將根據可用容量進行審核。

> **注意：** 使用者可直接將 VM 連接至 provider network 取得公開位址，也可以使用 floating IP（每個專案有少量的 floating IP 配額）。

## 機密管理

敏感設定值（資料庫密碼、RabbitMQ 憑證、Keystone 管理員密碼、服務帳號密碼）以 **Ansible Vault** 加密後存放於公開的 [infra-labs-ops](https://github.com/cloud-native-taiwan/infra-labs-ops) 儲存庫中。執行任何部署或重新設定指令時皆需提供 vault 密碼。

- Vault 密碼由授權管理員持有，不納入 Git 版本控制。
- 儲存庫採用多層防護避免機密外洩：本地 pre-commit 檢查、CI 上的 gitleaks 掃描與 vault 檔案加密檢查，以及 GitHub 的 secret scanning 與 push protection（[ADR-0005](https://github.com/cloud-native-taiwan/infra-labs-ops/blob/main/docs/adr/0005-public-repo-leak-prevention.md)）。

## 驗證流程

```
User/Service --> Keystone (Fernet token issued)
                    |
                    v
              Token validated locally by each service
              (no DB lookup required for Fernet)
```

Fernet token 透過共享的 Fernet 金鑰解密進行驗證。這避免了對集中式 token 資料庫的需求，並降低了 token 驗證時對 Keystone 的負載。
