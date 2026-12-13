---
sidebar_position: 3
---

# 監控與可觀測性

本文件描述 Infra Labs 的監控堆疊與監控涵蓋範圍。告警規則本身維護於 [infra-labs-ops](https://github.com/cloud-native-taiwan/infra-labs-ops) 儲存庫的 [`kolla/config/prometheus/`](https://github.com/cloud-native-taiwan/infra-labs-ops/tree/main/kolla/config/prometheus) 目錄。

## 監控堆疊

| 元件 | 角色 |
|------|------|
| Prometheus server | 指標收集與儲存（運行於 openstack01、openstack02） |
| Alertmanager | 告警路由，將通知推送給維運人員 |
| Grafana | 儀表板與視覺化 |
| Node exporter | 系統層級指標（CPU、記憶體、磁碟、網路），含 textfile collector 回報的自訂指標 |
| cAdvisor | 容器指標 |
| Libvirt exporter | VM 指標 |
| MySQL/MariaDB、Memcached、Valkey exporter | 叢集服務指標 |
| OpenStack exporter、OpenStack network exporter | OpenStack API 指標與 OVS/OVN 指標 |
| Ceph MGR Prometheus 模組 | Ceph 叢集健康、OSD 與 pool 指標 |
| IPMI exporter | 硬體指標（溫度、風扇轉速、電力） |
| SNMP exporter / node exporter（Arista） | 核心交換機介面與系統指標 |
| Blackbox exporter | 公開端點探測與 TLS 憑證到期檢查 |
| Fluentd + OpenSearch | 服務日誌收集，短期保留（數天）供故障排查 |

## 監控涵蓋範圍

### 控制平面

MariaDB Galera、RabbitMQ、OVN 資料庫叢集成員與 Kolla 容器存活皆有告警（[ADR-0023](https://github.com/cloud-native-taiwan/infra-labs-ops/blob/main/docs/adr/0023-control-plane-alerting.md)）。這些告警重用了與維運操作前健康檢查（health gate）相同的判斷條件。

### 主機與硬體

磁碟空間、inode、OOM、記憶體 ECC 錯誤、硬體溫度、磁碟延遲、bond 降級及整體電力使用等皆有告警。

### 儲存

Ceph 叢集健康狀態與 OSD 狀態由 Ceph MGR 的 Prometheus 模組提供，並有對應的告警規則。

### 公開端點

Blackbox exporter 探測 OpenStack API / Horizon、Skyline 主控台及 S3 物件儲存端點的可達性與 TLS 憑證到期時間。公開的服務狀態可於 [status.cloudnative.tw](https://status.cloudnative.tw) 與 [stats.cloudnative.tw](https://stats.cloudnative.tw) 查看。

### 排程工作

部署主機上的排程工作（資料庫備份、憑證更新、帳號自動化、用量報表等）會回報最後成功時間；工作逾期未成功或部署主機離線時會發出告警。

### 安全偵測

- 持續高 CPU 使用率的 VM（疑似挖礦）偵測（[ADR-0024](https://github.com/cloud-native-taiwan/infra-labs-ops/blob/main/docs/adr/0024-cryptominer-detection.md)）。
- Keystone 驗證失敗異常激增偵測。

## 告警模型

新的告警規則先以警告（warning）等級上線觀察，確認不會誤報後才提高嚴重度。各告警對應的處理方式記錄於 ops 儲存庫的 runbook（例如 [control-plane-alerts.md](https://github.com/cloud-native-taiwan/infra-labs-ops/blob/main/docs/runbooks/control-plane-alerts.md)）。
