# コラボレーター向け概要ガイド

このドキュメントは、TAK Pipeline プロジェクトに参加するコラボレーター向けの概要説明です。

---

## 📖 目次

1. [プロジェクト概要](#プロジェクト概要)
2. [アーキテクチャ概要](#アーキテクチャ概要)
3. [ディレクトリ構成](#ディレクトリ構成)
4. [環境構成](#環境構成)
5. [開発環境セットアップ](#開発環境セットアップ)
6. [ブランチ戦略](#ブランチ戦略)
7. [コントリビューションガイドライン](#コントリビューションガイドライン)

---

## プロジェクト概要

### 何を作っているのか

**TAK Pipeline** は、Minecraftマルチサーバーを **ハイブリッドクラウド構成** で運用するためのインフラ基盤です。

```
プレイヤー → GKE (プロキシ/ロビー) → Tailscale VPN → オンプレミス (ゲームサーバー)
```

### なぜこの構成なのか

| 要件 | 解決策 |
|------|--------|
| グローバルアクセス | GKE LoadBalancer で固定IP公開 |
| 低コスト | Spot Pod + オンプレ活用 |
| 高メモリ要求 | オンプレの大容量メモリ（192GB）でMODサーバー稼働 |
| セキュア接続 | Tailscale によるゼロトラストVPN |

### 主要な技術選定理由

| 技術 | 選定理由 |
|------|----------|
| **GKE Autopilot** | ノード管理不要、Spot Pod対応、Pod単位課金 |
| **k3s** | 軽量、シングルバイナリ、オンプレ向き |
| **Tailscale** | 設定簡単、NAT越え自動、WireGuardベース |
| **Velocity** | 高性能プロキシ、modern forwarding対応 |

---

## アーキテクチャ概要

### コンポーネント関係図

```mermaid
flowchart LR
    subgraph Entry["エントリーポイント"]
        LB[LoadBalancer]
        Velocity[Velocity Proxy]
    end

    subgraph GKE["GKE Autopilot"]
        Lobby[Lobby Server]
    end

    subgraph OnPrem["オンプレミス k3s"]
        Survival[Survival Server]
        Industry[Industry Server]
    end

    subgraph Network["ネットワーク"]
        TS[Tailscale VPN]
    end

    LB --> Velocity
    Velocity --> Lobby
    Velocity <--> TS
    TS --> Survival
    TS --> Industry
```

### データフロー

1. **プレイヤー接続**: `mc.example.com:25565` → GKE LoadBalancer
2. **プロキシ処理**: Velocity がサーバー振り分け（lobby/survival/industry）
3. **GKE内通信**: Lobby は同一クラスター内で直接接続
4. **オンプレ通信**: Tailscale Sidecar → Subnet Router → k3s Service

### Secret の流れ

```mermaid
flowchart TD
    K8S_Secret["Kubernetes Secret<br/>(velocity-secret)"]
    InitContainer["initContainer"]
    ConfigFile["forwarding.secret"]
    Velocity["Velocity Proxy"]
    Paper["Paper Server"]

    K8S_Secret -->|"環境変数注入"| InitContainer
    InitContainer -->|"ファイル生成"| ConfigFile
    ConfigFile -->|"Volume Mount"| Velocity
    K8S_Secret -->|"同じSecretを共有"| Paper
```

---

## ディレクトリ構成

```
.
├── README.md                 # プロジェクト概要（ポートフォリオ向け）
├── LICENSE                   # MIT License
├── docs/                     # ドキュメント
│   ├── OVERVIEW.md          # ← このファイル
│   └── OPERATIONS.md        # 運用監視フロー
│
├── Ansible/                  # 構成管理
│   ├── ansible.cfg          # Ansible設定
│   ├── inventory.ini        # ホスト定義
│   ├── install_k3s.yml      # k3sセットアップ
│   └── deploy_minecraft.yml # マニフェストデプロイ
│
├── Terraform/                # インフラプロビジョニング
│   ├── main.tf              # メイン設定
│   ├── gke.tf               # GKE/VPC/NAT定義
│   ├── proxmox.tf           # オンプレVM定義
│   ├── variables.tf         # 変数定義
│   ├── output.tf            # 出力定義
│   └── *.tfvars             # 変数値
│
└── k8s/                      # Kubernetesマニフェスト
    ├── gke/                  # GKE用
    │   ├── 00-namespace.yaml
    │   ├── 01-secrets.yaml.template
    │   ├── 02-velocity-config.yaml
    │   ├── 10-velocity-deployment.yaml
    │   ├── 11-lobby-deployment.yaml
    │   └── 20-services.yaml
    │
    └── onprem/               # オンプレk3s用
        ├── backend-servers.yaml
        └── proxy.yaml
```

### ファイル命名規則

| パターン | 意味 |
|----------|------|
| `00-`, `01-`... | 適用順序（数字が小さい順に適用） |
| `*.template` | Secret等を含むテンプレート（Git管理外推奨） |
| `deploy-*` | Deployment リソース |
| `svc-*` | Service リソース |
| `pvc-*` | PersistentVolumeClaim |

---

## 環境構成

### GKE (Google Kubernetes Engine)

| 項目 | 値 |
|------|-----|
| クラスター名 | `tak-entrance` |
| リージョン | `asia-northeast1` (東京) |
| モード | Autopilot |
| Namespace | `minecraft` |

### オンプレミス

| 項目 | 値 |
|------|-----|
| 仮想化基盤 | Proxmox VE |
| Kubernetes | k3s |
| 物理サーバー | PRIMERGY TX2540 M1 |
| スペック | Xeon 20C/40T, 192GB ECC RAM |

### ネットワーク

| CIDR | 用途 |
|------|------|
| `10.100.0.0/20` | GKE Subnet |
| `10.101.0.0/16` | GKE Pod CIDR |
| `10.102.0.0/20` | GKE Service CIDR |
| `10.43.0.0/16` | k3s Service CIDR (Tailscale advertise) |

---

## 開発環境セットアップ

### 必要なツール

```bash
# 必須
terraform --version   # >= 1.5.0
ansible --version     # any recent
kubectl version       # any recent
gcloud --version      # any recent

# 推奨
k9s                   # Kubernetes TUI
tailscale             # VPN クライアント
```

### 認証設定

```bash
# GCP認証
gcloud auth login
gcloud auth application-default login

# GKEクレデンシャル取得
gcloud container clusters get-credentials tak-entrance \
  --region asia-northeast1 \
  --project YOUR_PROJECT_ID

# Tailscale認証（必要な場合）
tailscale up
```

### ローカルでのマニフェスト検証

```bash
# 構文チェック
kubectl apply --dry-run=client -f k8s/gke/

# Terraform検証
cd Terraform
terraform validate
terraform plan
```

---

## ブランチ戦略

```mermaid
flowchart LR
    subgraph main["main"]
        M1((init)) --> M2((v1.1.0))
    end

    subgraph develop["develop"]
        D1((feature-A)) --> D2((merge))
    end

    subgraph feature["feature/*"]
        F1((update velocity))
    end

    M1 -.-> D1
    F1 --> D2
    D2 --> M2
```
ブランチフロー:

main から develop を作成
develop から feature/* ブランチを作成
作業完了後 develop にマージ
リリース時に main へマージしてタグ付け

| ブランチ | 用途 |
|----------|------|
| `main` | 本番環境適用済みの安定版 |
| `develop` | 開発統合ブランチ |
| `feature/*` | 機能追加 |
| `fix/*` | バグ修正 |
| `docs/*` | ドキュメント更新 |

---

## コントリビューションガイドライン

### コミットメッセージ規約

```
<type>(<scope>): <subject>

<body>
```

**Type:**
- `feat`: 新機能
- `fix`: バグ修正
- `docs`: ドキュメント
- `refactor`: リファクタリング
- `chore`: 雑務（依存更新等）

**例:**
```
feat(gke): Add HPA for lobby server

- Configure min/max replicas
- Set CPU threshold to 70%
```

### プルリクエスト手順

1. `develop` から feature ブランチを作成
2. 変更を実装・コミット
3. `terraform validate` / `kubectl --dry-run` で検証
4. PR作成、レビュー依頼
5. レビュー承認後、`develop` にマージ

### 変更時の確認事項

| 変更対象 | 確認事項 |
|----------|----------|
| Terraform | `terraform plan` で差分確認 |
| k8s マニフェスト | `--dry-run=client` で構文確認 |
| Ansible | `--check` モードで事前確認 |
| Secret関連 | `.template` ファイルのみ変更、実値はコミットしない |

---

## 🔗 関連ドキュメント

- [README.md](../README.md) - プロジェクト概要
- [OPERATIONS.md](./OPERATIONS.md) - 運用監視フロー
- [Terraform Variables](../Terraform/variables.tf) - インフラ変数定義

---

## ❓ FAQ

### Q: オンプレ環境がないと開発できない？

**A:** GKE側のみの変更であれば不要です。`k8s/gke/` 配下のマニフェストは GKE 単体でテスト可能です。オンプレ連携部分は Tailscale の接続確認が必要です。

### Q: Secret の値はどこで管理している？

**A:** 本番環境の Secret は直接 Kubernetes に作成しており、Git には `.template` ファイルのみ含まれています。実値は別途セキュアに管理してください。

### Q: Spot Pod が中断されたらどうなる？

**A:** GKE が自動的に再スケジュールします。Velocity/Lobby はステートレス設計のため、30秒程度で復旧します。プレイヤーは一時的に切断されますが、再接続で復帰可能です。
