---
sidebar_position: 4
---

# FAQ

## General

> Q: 如何申請使用 Cloud Native Taiwan Infra Labs？

目前 Infra Labs 開放所有希望使用的人申請，欲申請資源請填寫[此表單](https://forms.gle/Hx8oxCBWAFZWUD1Z7)，管理員將會進行審核。

> Q: 若我的配額達上限了，我可以申請更多嗎？

可以，請將使用計畫發送至 [CNTUG Infra 管理員](mailto:infra@cloudnative.tw)，由我們評估。

> Q: 請問 CNTUG Infra Labs 有服務公告頻道嗎？

您可以在 Telegram 上追蹤 [CNTUG Infra Labs Announcements](https://t.me/cntug_infra_labs) 頻道。

> Q: 請問 Infra Labs 提供了哪些服務？

目前提供服務有：

- 虛擬機器 (Virtual Machine)
- 區塊儲存 (Block Storage)
- 物件儲存 (Object Storage)
- 網路
- 負載平衡 (Load Balancer)
- DNS
- GPU（數量有限，需申請）

> Q: 帳號到期後會怎樣？要如何延展？

到期前系統會寄送預警信，直接回覆該信即可申請延展。到期並經過寬限期後帳號會被停用；之後經管理員確認，帳號與所有資源會被永久刪除。詳見[申請帳號](apply-account.md#帳號生命週期與到期通知)。

> Q: 我的資料有備份嗎？

沒有。Infra Labs 是社群實驗環境，不提供備份與可用性保證，請勿存放正式營運或敏感資料，重要資料請自行備份。維護時段會在 Telegram 頻道公告。

> Q: 每月收到的成本報表是帳單嗎？

不是。成本報表是「顯示計費（showback）」，以美元估算您使用資源的價值，讓大家了解這套免費基礎設施的成本，不會向您收取任何費用。計價方式請見[資源計價方式](architecture/operations/resource-pricing.md)。

> Q: 有使用規範嗎？

有。禁止挖礦、違法行為與攻擊性流量等，違反者帳號將被立即停權。全文請見[申請帳號](apply-account.md#使用規範)。

## 負載平衡

> Q: 我無法建立 Load Balancer？

Load Balancer 權限需要在申請表單的「其餘設備」欄位勾選，或[聯絡管理員](mailto:infra@cloudnative.tw)另外開通。

Infra Labs 的 Load Balancer 使用 OVN provider，只支援第 4 層（TCP / UDP / SCTP）負載平衡，負載平衡演算法只有 `SOURCE_IP_PORT`，不支援 HTTP 第 7 層規則與 TLS termination。

## VM

> Q: 如何連接虛擬主機 (VM)？

請先在電腦安裝 SSH Client 程式，並搭配 SSH Public Key 進行連接。
請注意，在預設情況下，我們不開放透過 Password 連入。

## GPU

> Q: 可以申請 GPU 嗎？

可以，Infra Labs 有數量有限的 GPU。型號、計價和申請方式見[建立 VM](tutorial-basics/create-vm.md#gpu)頁的 GPU 一節。

## 網路

> Q: 我沒辦法連上我 VM 的一些連接埠 (Port)，請問是什麼問題？

若您無法遠端連入 VM 連接埠，請先確認安全性群組規則中是否有開啟 VM 的此連接埠，預設狀態下所有流入 VM 的流量都會被防火牆 drop 掉。

如果確定有開啟卻還是無法連入，請檢查連接埠號碼是否在以下號碼內：

`25 26 2525 465 587 17 19 137 389 445 1080 1900 3283 5683`

這些連接埠為了防止被攻擊或是被利用來攻擊，已經在路由器進行過濾。
若因特殊原因需要開啟，請 [聯絡管理員](mailto:infra@cloudnative.tw) 並提供詳細的理由。

> Q: 我的 Public IPv4 不夠用了，該怎麼辦？

在預設情況下，我們提供 2 組 Public IPv4 地址。
若您的 IP 地址已用完，我們建議您創建自己的私有網路，並搭配 SNAT 的方式來使用。

若您因實驗需求或服務等其他因素需要更多 Public IPv4 地址。
請 [聯絡管理員](mailto:infra@cloudnative.tw) 並提出使用計畫進行申請。

> Q: 請問 VM 有提供 IPv6 地址嗎？

目前 public 網段預設提供 IPv6 地址，歡迎使用。