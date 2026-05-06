# Kubernetes Setup with Ansible

このAnsibleプロジェクトは、Ubuntu 24.04サーバー上にKubernetesクラスタを自動的にセットアップすることを目的としています。

## 概要

このプロジェクトでは、以下のコンポーネントを使用してKubernetesクラスタを構築します：

- **オペレーティングシステム**: Ubuntu 24.04
- **コンテナランタイム**: containerd
- **ネットワークプラグイン**: Calico
- **Kubernetesバージョン**: 1.31.0 (設定可能)

## プロジェクト構造

```bash
.
├── inventories/
│   └── prod/
│       ├── hosts.ini          # ターゲットホストの定義
│       └── group_vars/
│           └── all.yml        # 共通変数の定義
├── playbooks/
│   ├── k8s-cluster-create.yml # メインのプレイブック
│   └── argocd.yml             # ArgoCDインストール用プレイブック
├── roles/
│   ├── common/                # 共通前提条件 (swap, sysctl, ufw, etc.)
│   ├── containerd/            # containerdのインストールと設定
│   ├── kubernetes/            # Kubernetesパッケージのインストール
│   ├── control_plane/         # コントロールプレーンの初期化とCalicoデプロイ
│   └── worker/                # ワーカーノードのクラスタ参加処理
├── ansible.cfg                # Ansibleの設定ファイル
├── requirements.yml           # 必要なAnsible Collectionの定義
└── README.md                  # このファイル
```

## セットアップ手順

### 1. 前提条件

- Ansible 2.10以上がインストールされた制御ノード
- Ubuntu 24.04がインストールされた少なくとも2つのターゲットノード（1つのmasterノードと1つ以上のworkerノード）
- ターゲットノードへのSSHアクセスとsudo権限

### 2. 必要なCollectionのインストール

```bash
ansible-galaxy collection install -r requirements.yml
```

### 3. Inventoryファイルの設定

`inventories/prod/hosts.ini`ファイルを編集して、実際のホスト情報に合わせてください：

```ini
[master]
master1 ansible_host=<MASTER_IP_ADDRESS>

[worker]
worker1 ansible_host=<WORKER_IP_ADDRESS>

[all:vars]
ansible_user=ubuntu
ansible_password=<YOUR_PASSWORD>
ansible_become=yes
ansible_become_method=sudo
ansible_become_password=<YOUR_PASSWORD>
ansible_ssh_common_args='-o PreferredAuthentications=password'
k8s_version=1.31.0
pod_cidr=192.168.0.0/16
```

### 4. クラスタの構築

以下のコマンドを実行して、Kubernetesクラスタを構築します：

```bash
ansible-playbook -i inventories/prod/hosts.ini playbooks/k8s-cluster-create.yml
```

### 5. ArgoCDのインストール（オプション）

Kubernetesクラスタ構築後に、ArgoCDをインストールすることができます：

```bash
ansible-playbook -i inventories/prod/hosts.ini playbooks/argocd.yml
```

## ロールの詳細

### common
- swapの無効化
- 必要なパッケージのインストール (curl, gnupg, lsb-release等)
- sysctlパラメータの設定 (Kubernetes用)
- UFW (Uncomplicated Firewall) の設定

### containerd
- containerdのインストール
- containerdの設定ファイルの生成とカスタマイズ
- systemd cgroup driverの有効化

### kubernetes
- KubernetesのAPTリポジトリの追加
- Kubernetesパッケージ (kubelet, kubeadm, kubectl) のインストール
- パッケージの自動アップデート防止のためのhold設定

### control_plane
- kubeadmによるコントロールプレーンの初期化
- kubeconfigファイルのユーザーディレクトリへのコピー
- Calicoネットワークプラグインのデプロイ
- workerノード用のjoinコマンドの生成と保存

### worker
- masterノードからのjoinコマンドの取得
- kubeadmによるクラスタへの参加

## 注意事項

- このプロジェクトは、テスト環境や開発環境向けに設計されています。本番環境で使用する際は、セキュリティ設定等を適切に調整してください。
- inventoryファイルにパスワードを直接記述するのはセキュアではありません。実際の運用では、Ansible Vault等を使用することを推奨します。
- Kubernetesのバージョンは`inventories/prod/group_vars/all.yml`ファイルの`k8s_version`変数で変更可能です。

## ライセンス

MITライセンスのもとで公開されています。
