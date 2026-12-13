# Image Build and Tagging

## 前言  {#introduction}

本篇介紹 Infra Labs OpenStack Container Image 的編譯方式。

Infra Labs 使用 OpenStack Kolla 編譯 Image，並推送至自建的 Harbor Registry（`registry.cloudnative.tw`）。目前叢集中已沒有 ARM 主機，因此只編譯 AMD64 Image，不再需要建立多架構的 manifest。

## Building

編譯流程已寫成 [infra-labs-ops](https://github.com/cloud-native-taiwan/infra-labs-ops) 中的 `scripts/kolla-build-and-push.sh`，會自動找出需要編譯的 Image 清單，不再需要手動維護 Image 列表。編譯設定記錄於同一個 repository 的 `kolla/kolla-build.conf`。

與上游 Kolla Image 相比，Infra Labs 的 Image 有以下調整：

- 使用 Ceph Tentacle（20.2.x）的 client 函式庫，以支援目前的 Ceph 叢集。
- Neutron Image 套用了 OVN 浮動 IP 相關的修補（ADR-0008）。

詳細的編譯參數與修補內容請以 infra-labs-ops 內的檔案為準。
