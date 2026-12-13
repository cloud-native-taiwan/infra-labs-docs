---
sidebar_position: 2
---

# 開始使用 Openstack

- OpenStack Horizon 控制台：[https://openstack.cloudnative.tw](https://openstack.cloudnative.tw)
- Skyline 控制台（另一種操作介面）：[https://console.cloudnative.tw](https://console.cloudnative.tw)
- 系統狀態：[https://stats.cloudnative.tw](https://stats.cloudnative.tw)、[https://status.cloudnative.tw](https://status.cloudnative.tw)
- 服務公告：[Telegram 頻道](https://t.me/cntug_infra_labs)

本文件的教學以 Horizon 為例。

Jerry 在部落格上撰寫了一些使用的相關心得，也可以參考其撰寫的內容 [Jerry Yang's Blog](https://blog.yangjerry.tw/tags/14th-%E9%90%B5%E4%BA%BA%E8%B3%BD/)

## 首次登入並更換密碼

歡迎信中的初始密碼只能使用一次。首次登入時系統會要求您先設定新密碼，完成後才能繼續使用；在變更密碼之前，也無法透過 CLI 或 API 登入。

新密碼需符合以下規則：

- 至少 8 個字元
- 至少包含一個小寫英文字母、一個大寫英文字母和一個數字

連續多次輸入錯誤密碼，帳號會被暫時鎖定，請稍後再試或[聯絡管理員](mailto:infra@cloudnative.tw)。

![](images/login_page.png)

## 之後變更密碼

點擊右上方的 Settings

![](images/settings.png)

接著選擇左邊的 Change Password，即可修改密碼。

![](images/change_password.png)

接下來請照著教學建立 VM。
