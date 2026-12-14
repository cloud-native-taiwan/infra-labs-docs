---
sidebar_position: 3
---

# 建立 Volume

首先，進入雲硬碟 -> [雲硬碟](https://openstack.cloudnative.tw/project/volumes/)，點擊新增雲硬碟，填入：

- 名稱
- 雲硬碟來源
    - 如果要使用此雲硬碟開機，可以在此選擇映像檔，便會以此映像檔內容建立雲硬碟
- 類型
    - 請使用預設的 NVMe；若看到 SATA SSD 類型，請勿選用，該儲存池僅供維運用途且只有兩份副本
- 容量

點選新增雲硬碟後即會開始建立。

建立完成後在最右方 Actions 點選選單欄，可以將雲硬碟掛載至 VM 上。
