# mikopbx-playbook

Ansible Playbook を用いて、MikoPBX 向け Linux Container を自動的に構築します。\
この Playbook によって、以下が実現されます:

- PBX 用 Linux Container の内部的な構築を自動的に実施する
- **\[未対応\]**: Proxmox VE 上に PBX 用 Linux Container を自動的に作成する

基本的な構築プロセスは [いまさら VoIP 網 - Zenn (KusaReMKN)](https://zenn.dev/kusaremkn/articles/abd760f9f2f450) に準じます。

## 使用法

```
$ apt -y install ansible python3-proxmoxer
$ ansible-galaxy collection install -r requirements.yaml
$ ansible-playbook -i "<Proxmox の IPv4 アドレス>," make-lxc.yaml
$ ansible-playbook -i "<Linux Container の IPv4 アドレス>," install.yaml
```
