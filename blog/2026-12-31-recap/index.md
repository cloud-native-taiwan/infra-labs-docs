---
slug: 2026-recap
title: CNTUG Infra Labs 2026 Recap
authors: [igene]
tags: [recap]
---

# Infra Labs 2026 年度回顧

又到了年底寫年度回顧的時候。2026 年對 Infra Labs 來說，最大的變化其實是趁著 AI 工具越來越順手，把一堆以前嫌麻煩一直沒做的維運工具補齊了；另外跟源來適你（opensource4you）合作之後，整個平台的使用率也比前幾年高出不少。

這篇就簡單記錄一下這一年軟硬體和維運上做了哪些調整、財務狀況，還有幾個我覺得今年做得還不夠好的地方。

<!-- truncate -->

## 系統升級與 IaC 整理

核心軟體今年一樣跟著上游版本跑。OpenStack 從去年的 2025.2 一路升到 2026.1，年底再升上 **2026.2**；Ceph 也從 Tentacle 20.2.0 升級到 **Umbrella（21.2.x）**，順便用 FIO 測了幾輪調完 OSD 參數，並把 Glance 的 RBD thin provisioning 和 copy-on-write clone 打開，開 VM 跟上傳 image 的效率比之前好蠻多的。

另一個花了不少時間的事情是把所有主機設定跟 Kolla-Ansible 設定都整合進公開的 [infra-labs-ops](https://github.com/cloud-native-taiwan/infra-labs-ops) repo。以前設定散落各處，改東西前都要很小心，現在加上了 `validate.sh`（lint、pytest、promtool）、Ansible Vault 加密和 gitleaks 檢查，也陸續補了超過 30 份 ADR 和各種 runbook。文件站 [docs.cloudnative.tw](https://docs.cloudnative.tw) 今年也換上 CNTUG Design System，順便把架構跟計價文件都補齊了。

## 用 AI 補齊一堆維運工具

老實說，以前我們這種小團隊維運私有雲，很多日常雜事不是手動點一點，就是因為太煩乾脆放著不管。今年借助 AI 幫忙寫 code 和做重構，把好幾個痛點都自動化掉了：

- **帳號生命週期自動化（`account_automation`）**：從開帳號、建專案、到期前寄信提醒、審核延期，到過期停用與安全刪除都自動化了，連帶把 Ceph RadosGW 殘留的孤兒 bucket 也一併清乾淨。
- **CloudKitty + 每月 showback 報表（`usage_reports`）**：搭了一套 CloudKitty 加上 Prometheus 和 OpenSearch，對標平價雲端的約 65% 訂出[資源計價方式](/docs/architecture/operations/resource-pricing)，每個月固定寄信讓各專案知道自己用了多少估算成本。這只是 showback，不會真的收錢，主要還是希望大家對免費資源有點感覺，閒置的 VM 記得清一下。
- **各種排程與變更防呆**：包括用 certbot + Cloudflare DNS-01 自動續期萬用字元 TLS 憑證（同步更新 HAProxy、Harbor、Kolla）、MariaDB 定期備份、Ceph day-2 設定的 audit / apply / verify 流程，還有操作前先跑 health-gate 檢查的 rolling reboot 跟整叢集關機／冷啟動 playbook。

這些工具大多都有寫測試跟跑 CI，現在維護起來比去年輕鬆蠻多的。

## Smoke Test 監控與挖礦事件

### stats.cloudnative.tw

維運 OpenStack 久了其實會發現，只盯著節點的 CPU 和記憶體不太準，機器活著不代表使用者開得了 VM。於是今年寫了一套 [openstack-rally-monitor](https://github.com/ching-kuo/openstack-rally-monitor) 跑在 [stats.cloudnative.tw](https://stats.cloudnative.tw) 上。

做法很直接，拆成兩段：每 15 分鐘打一次輕量的唯讀 API health check，先抓服務是不是掛掉或變慢；每 4 小時用 OpenStack Rally 跑一輪完整的 CRUD smoke test（涵蓋 Keystone、Nova、Neutron、Glance、Cinder、Swift），實際建資源再清掉。Dashboard 上可以看到 7 天時間軸、API 延遲跟可用率，另外也做了 Rally 測試殘留 orphan 資源（包含 Ceph RGW 那邊的）的自動偵測跟清理。想知道現在 Infra Labs 還能不能用，直接開這頁看看就知道了。

### 挖礦事件與異常偵測

今年實務上還踩到一個蠻誇張的資安事件。有使用者的 VM 自己把 SSH password auth 打開，結果沒多久就被暴力破解入侵，拿去跑挖礦。對方藏的手法相當高超，當下花了不少工夫才抓出來。

也因為這件事，我們除了再次提醒大家維持預設的 SSH Key 登入、不要開密碼驗證外，也在 Prometheus 補了基於 `libvirt-exporter` 的異常負載偵測（`VMSuspectedMinerSustainedCPU`），只要有 VM 的 vCPU 長時間維持在接近滿載，就會直接跳告警並標出是哪個專案跟使用者。另外像 Keystone 驗證失敗異常暴增、Galera、RabbitMQ、OVN 這些控制平面的告警，今年也一併補齊了。

## 硬體與多品牌 GPU

![CNTUG Infra Labs 2026 機櫃現況](./rack.webp)

今年硬體上最有趣的變化是多了不同品牌的 GPU，從以前清一色 NVIDIA，變成 NVIDIA、Intel、AMD 三家都玩得到：

- **Intel Arc Pro B50**：裝在 `openstack05` 上，搭配較新的 Linux kernel，透過 SR-IOV 切出 2 個 VF 給不同 VM 使用。
- **AMD Radeon PRO V710**：年底裝上 `openstack04` 取代其中一張 Tesla T10，在 Debian 上靠 AMD GIM（MxGPU / SR-IOV）成功跑起來，可以把單張卡彈性切分給多台 VM。
- **NVIDIA RTX A5000 與 Tesla T10**：A5000 今年拿掉了原本半張 12Q 的 vGPU 設定，改成整張 24 GB passthrough，另外還保留一張 Tesla T10。

有興趣測測看不同品牌 GPU 或是拿來跑實驗的話，歡迎申請看看。

此外，為了壓低平時待機的耗電，年底也幫閒置的 passthrough GPU 加上了低功耗管理（D3hot / `gpu-idle`），並在 AMD 主機上打開 `amd_pstate` 省電模式；順手也把 `openstack04` 的開機碟換成了 SAS SSD。

## 社群合作與使用案例

今年跟<B>源來適你（opensource4you）</B>社群的合作持續加深，他們拿 Infra Labs 跑開源專案的開發跟 CI 環境，直接把整個平台的使用率拉高了一大截。源來適你的夥伴也有在 Facebook 寫了一篇分享：[〈CNCF Infra Labs 如何成為我們貢獻開源的一股力量〉](https://www.facebook.com/share/p/17VsALY6qJ/)。

另一個亮眼的成果是今年 7 月，ChengHao Yang（Jerry / tico88612）用 Infra Labs 的環境做實驗，文章順利登上 CNCF 官方部落格：[《Understanding dynamic resource allocation in Kubernetes》](https://www.cncf.io/blog/2026/07/01/understanding-dynamic-resource-allocation-in-kubernetes/)（[中文版](https://blog.yangjerry.tw/posts/dra-nvidia-gpu-overview/)）。

## 財務說明

照去年底原本的規劃，今年正式從 CNTUG 社群專戶提領了 **80,000 NTD** 來補貼營運開銷，剩下的部分還是由我個人自費吸收。

比較頭痛的是今年有幾個月用電超過機櫃合約的額度，被收了不少額外的超電費⋯。如果大家用起來覺得這個環境還蠻有幫助的，手邊也有餘力的話，歡迎透過 [OCF 捐款頁面](https://ocf.neticrm.tw/civicrm/contribute/transact?reset=1&id=29)小額贊助一下 CNTUG 社群，讓 Infra Labs 可以撐得更久一點。

## 今年做得不夠好的地方

講完好消息，也誠實檢討一下幾個今年還是沒做好的點：

- **電力控管還是有超標**：使用率變高加上多塞了幾張 GPU 之後，有幾個月不小心超過機櫃電力上限，得多付額外的超電費。年底雖然補了閒置 GPU 跟 CPU 的省電設定，實際效果還要再觀察一陣子。
- **宣傳仍然不夠**：這點其實看[使用案例頁面](/usecase)就很明顯，一整年下來幾乎沒什麼新增。平台今年其實改進了蠻多東西，但我們對外宣傳太少，能拿出來講的代表性案例也還是偏少。
- **使用者後續貢獻追蹤沒做好**：太多使用者申請完資源之後沒有主動回報自己做了什麼，我們自己也沒有建立主動追蹤的習慣，結果很多專案用到最後就默默到期了，不太清楚大家實際產出了哪些東西。

## 2027 年打算做什麼

新的一年沒有太誇張的目標，先把幾個該補的洞補起來：

- 持續盯著耗電跟省電調校的成效，盡量不要再被罰超電費。
- 想辦法改善使用者回報跟追蹤的流程（例如在續期信或月報裡順便問問看大家最近做了什麼），多累積一點可以公開分享的使用案例。
- 繼續把 OpenStack 跟 Ceph 維持在穩定版本，也推坑大家多申請看看現在的多品牌 GPU 環境。
- 最後順便工商一下：現在 `infra-labs-ops` 都公開了，ADR 跟 runbook 也補得差不多，上手難度比以前低很多。如果對 OpenStack、Ceph 或基礎建設維運有興趣，歡迎寄信到 [infra@cloudnative.tw](mailto:infra@cloudnative.tw) 聊聊，一起加入維護團隊。

## 特別感謝

特別感謝 **tico88612** 這一年持續幫忙分擔各種營運雜事，也寫出了登上 CNCF 官方部落格的文章。也謝謝源來適你社群，還有今年所有使用、回饋跟支持 Infra Labs 的朋友。

## Reference

- [infra-labs-ops (GitHub)](https://github.com/cloud-native-taiwan/infra-labs-ops)
- [openstack-rally-monitor (GitHub)](https://github.com/ching-kuo/openstack-rally-monitor)
- [Infra Labs 狀態監控儀表板 (stats.cloudnative.tw)](https://stats.cloudnative.tw)
- [Infra Labs 資源計價方式](/docs/architecture/operations/resource-pricing)
- [Infra Labs 使用案例](/usecase)
- [OCF 捐款支持 CNTUG](https://ocf.neticrm.tw/civicrm/contribute/transact?reset=1&id=29)
