# Infra Labs OpenStack Deployment

:::note
Infra Labs 使用 Ansible Vault 加密含有機敏資訊的文件，新進管理員如需操作請詢問 Vault 密碼。
:::

## 前言  {#introduction}

Infra Labs 使用 OpenStack Kolla-Ansible 部署 OpenStack。部署設定、Ansible playbook、架構決策紀錄（ADR）與維運手冊統一放在公開的 [infra-labs-ops](https://github.com/cloud-native-taiwan/infra-labs-ops) repository，原本的 `infra-labs-kolla-ansible` repository 已併入其中。

本頁只列出各項操作的入口，實際步驟以 infra-labs-ops 內的文件為準，避免兩邊內容不同步。

## 安裝 Kolla-Ansible {#install}

Kolla 設定位於 infra-labs-ops 的 `kolla/` 目錄。安裝與部署主機的準備步驟請參考 repository 中的 `docs/quickstart.md`。

## 升級 OpenStack 版本 {#upgrade}

升級前請先閱讀 [Kolla-Ansible Release Notes](https://docs.openstack.org/releasenotes/kolla-ansible/) 的 Upgrade Notes，並依照 infra-labs-ops 中的升級 runbook（例如 `docs/openstack-2026.1-upgrade-runbook.md`）進行，包含設定檢查、prechecks 以及執行前的 health gate 檢查（ADR-0017）。

## 新增/移除節點 {#adding-and-removing-hosts}

新增移除節點請參考[官方文件](https://docs.openstack.org/kolla-ansible/latest/user/adding-and-removing-hosts.html)，主機設定則由 infra-labs-ops 的 Ansible inventory 與 `host_vars` 管理。

## 更新憑證 {#update-certificate}

Infra Labs 的憑證使用 [Let's Encrypt](https://letsencrypt.org/) 簽發，更新已自動化：部署主機上的 systemd timer 每天執行兩次憑證更新 playbook，分別更新 Kolla HAProxy、邊緣 HAProxy 與 Harbor 的憑證，不需要手動操作。設計與細節請參考 infra-labs-ops 的 ADR-0019。
