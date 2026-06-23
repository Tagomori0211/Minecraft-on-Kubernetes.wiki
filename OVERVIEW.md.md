```mermaid
flowchart LR
    %% ───────────── TAK-Pipeline ─────────────
    subgraph TAK["TAK-Pipeline"]
        direction LR
        Terraform["Terraform"]
        Ansible["Ansible"]
        K3s["Kubernetes"]
        Terraform --> Ansible
        Ansible --> K3s
    end

    %% ───────────── Style ─────────────
    style TAK fill:#000,color:#fff,stroke:#fff,stroke-width:2px,textcolor:#fff;
    style Terraform fill:#7c3aed,color:#fff,stroke:#5b21b6,stroke-width:2px;
    style Ansible fill:#eb3325,color:#fff,stroke:#cd0025,stroke-width:2px;
    style K3s fill:#2563eb,color:#fff,stroke:#1e40af,stroke-width:2px;
```

# Minecraft Hybrid Cloud Infrastructure — Overview

本ドキュメントは `Minecraft-on-Kubernetes` リポジトリの**公開版構成説明**です。
Minecraft Java / Bedrock マルチサーバーを、自宅オンプレミス基盤とクラウドを組み合わせた**ハイブリッドクラウド構成**で運用するためのインフラ全体像を記載します。

> 本ドキュメントは公開用に再編集した概要資料です。実運用上の識別子、アドレス、詳細な接続手順、復旧オペレーションの一部は意図的に抽象化しています。

---

## 目次

1. [[プロジェクト概要](#プロジェクト概要)
2. [[アーキテクチャ概要](#アーキテクチャ概要)
3. [[コンポーネント詳細](#コンポーネント詳細)
4. [[ネットワーク構成](#ネットワーク構成)
5. [[監視・ログ基盤](#監視ログ基盤)
6. [[バックアップ戦略](#バックアップ戦略)
7. [[ディレクトリ構成](#ディレクトリ構成)
8. [[運用ルール](#運用ルール)
9. [[ブランチ戦略・コミット規約](#ブランチ戦略コミット規約)

---

# プロジェクト概要

## 何を作っているのか

**TAK Pipeline** は、Minecraft (Java版 / Bedrock版) のマルチサーバーを **ハイブリッドクラウド構成** で運用するためのインフラ基盤です。

プレイヤーからの接続はクラウド上の軽量プロキシVMで受け、VPN経由でオンプレミスの Kubernetes クラスタへ転送します。
これにより、**グローバル公開はクラウド側に集約しつつ、ゲームサーバー本体は自宅ラボ上で柔軟に運用**できます。

### 接続イメージ

```text
Player
  → Cloud Proxy VM
  → Tailscale VPN
  → On-prem k3s Cluster
  → Minecraft Server Pods
```

---

## 技術スタックの概要

| レイヤー      | 技術                    | 役割                                       |
| --------- | --------------------- | ---------------------------------------- |
| クラウド入口    | GCE + Docker Compose  | Java / Bedrock 接続の透過転送                   |
| VPN       | Tailscale (WireGuard) | クラウド ↔ オンプレの閉域接続                         |
| ゲームバックエンド | k3s (オンプレ VM)         | Java / Bedrock サーバーのコンテナ実行基盤             |
| 監視        | GCE + Docker Compose  | VictoriaMetrics / VictoriaLogs / Grafana |
| 長期分析      | BigQuery              | メトリクス長期保存・可視化                            |
| IaC       | Terraform + Ansible   | GCP・オンプレVM・クラスタ構成の宣言的管理                  |

---

# アーキテクチャ概要

```mermaid
flowchart LR
    Player["Player"]

    subgraph GCE_Proxy["Cloud Proxy VM"]
        socat_tcp["socat-tcp\nTCP :25565"]
        socat_bedrock["socat-bedrock\nUDP :19132"]
        ts_proxy["tailscaled"]
    end

    subgraph Tailscale["Tailscale VPN"]
        ts_net["Private Mesh Network"]
    end

    subgraph OnPrem["On-prem k3s Cluster"]
        survival["deploy-survival\nJava Server"]
        bedrock["deploy-bedrock\nBedrock Server"]
        bq_pod["bq-metrics"]
        vector_ds["Vector DaemonSet"]
    end

    subgraph GCE_Mon["Cloud Monitoring VM"]
        vm["VictoriaMetrics"]
        vml["VictoriaLogs"]
        grafana["Grafana"]
    end

    Player -->|"TCP 25565"| socat_tcp
    Player -->|"UDP 19132"| socat_bedrock
    socat_tcp --> ts_proxy
    socat_bedrock --> ts_proxy
    ts_proxy -->|Tailscale| survival
    ts_proxy -->|Tailscale| bedrock
    survival -->|"PromQL"| bq_pod
    bq_pod -->|"Streaming Insert"| BQ[(BigQuery)]
    vector_ds -->|"Log Forwarding"| vml
    OnPrem -->|"Metrics Push"| vm
    GCE_Proxy -->|"Host Metrics Push"| vm
    vm --> grafana
    vml --> grafana
```

---

## 接続フロー

### Java Edition

```text
Player
  → Cloud Proxy VM :25565/TCP
  → socat TCP forwarder
  → Tailscale VPN
  → k3s Service (NodePort)
  → Java Minecraft Pod
```

### Bedrock Edition

```text
Player
  → Cloud Proxy VM :19132/UDP
  → socat UDP forwarder
  → Tailscale VPN
  → Bedrock Server Pod
```

---

# コンポーネント詳細

## 1. クラウドプロキシ層

クラウド側には、Minecraft クライアントからの入口となる**軽量なプロキシVM**を配置しています。
このVMではゲームサーバー本体は動かさず、TCP/UDP の透過転送のみを担当させています。

### 主な役割

* Java版の TCP 接続をオンプレ k3s へ転送
* Bedrock版の UDP 接続をオンプレ k3s へ転送
* ホストメトリクスの収集・監視基盤への送信

### 採用意図

* パブリック公開範囲をクラウド側に限定できる
* 自宅回線へ直接ポート公開しない構成にできる
* ゲームサーバー本体の負荷と公開入口の責務を分離できる
* プロキシ層を将来的に再設計・差し替えしやすい

### 代表的なサービス

| コンテナ / サービス     | 役割                  |
| --------------- | ------------------- |
| `socat-tcp`     | Java TCP 接続の透過転送    |
| `socat-bedrock` | Bedrock UDP 接続の透過転送 |
| `node-exporter` | VM ホストメトリクス収集       |
| `vmagent-host`  | 監視基盤へのメトリクス送信       |

---

## 2. オンプレ k3s バックエンド

ゲームサーバー本体は、オンプレミスの仮想化基盤上に構築した **k3s クラスタ**で稼働しています。
Java版・Bedrock版をコンテナ化し、Kubernetes 上で運用しています。

### 主な役割

* Java サーバーの稼働
* Bedrock サーバーの稼働
* ログ転送
* メトリクスの集約と長期保存用データ生成
* バックアップジョブの定期実行

### ゲームサーバー構成

| Deployment         | 役割           | 公開方式                          |
| ------------------ | ------------ | ----------------------------- |
| `deploy-survival`  | Java版サーバー    | Kubernetes Service (NodePort) |
| `deploy-bedrock`   | Bedrock版サーバー | hostPort / 直接公開               |
| `mc-log-shipper`   | ゲームログ転送      | サイドカー / 補助Deployment          |
| `bq-metrics`       | メトリクス長期保存連携  | Deployment                    |
| `vector-daemonset` | ノードログ収集      | DaemonSet                     |

### 設計上のポイント

* **Java版と Bedrock版を分離**し、それぞれに最適な公開方式を採用
* **監視・ログ・バックアップをゲームプロセスから分離**
* ワールド運用や MOD 構成に合わせて、Kubernetes 側の構成変更がしやすい形を維持

---

## 3. クラウド監視層

監視基盤はゲームクラスタとは別のクラウドVM上に分離しています。
これにより、**ゲームクラスタ側に障害が発生しても監視系が巻き込まれにくい構成**にしています。

### 主な役割

* メトリクス保存
* ログ保存
* ダッシュボード可視化
* アラート評価・通知

### 構成要素

| コンポーネント           | 役割               |
| ----------------- | ---------------- |
| `VictoriaMetrics` | メトリクスTSDB        |
| `VictoriaLogs`    | ログ保存             |
| `vmagent`         | メトリクス受信 / ルーティング |
| `Vector`          | ログ受信 / 加工        |
| `Grafana`         | ダッシュボード          |
| `Alertmanager`    | アラート通知           |
| `vmalert`         | アラートルール評価        |

### 設計意図

* ゲームサーバー基盤から**独立した観測者**を置く
* 監視データの可視化と分析をクラスタ障害時にも継続しやすくする
* 小規模構成でもメトリクス / ログ / アラートを一貫管理できるようにする

---

# ネットワーク構成

## 基本方針

* プレイヤーからの通信は**クラウド側のプロキシVM**で受ける
* クラウド ↔ オンプレ間は **Tailscale VPN** で接続する
* オンプレ側のゲームサーバーは原則としてインターネットへ直接公開しない

## ポートマッピング

| プロトコル | 外部ポート | 転送先                 |
| ----- | ----- | ------------------- |
| TCP   | 25565 | Java Minecraft サーバー |
| UDP   | 19132 | Bedrock サーバー        |

---

# 監視・ログ基盤

## メトリクス収集

```text
Cloud Proxy VM
  └─ host metrics → VictoriaMetrics

On-prem k3s Cluster
  ├─ Minecraft metrics
  └─ node / pod metrics
      → VictoriaMetrics
```

### 収集対象の例

* Minecraft サーバーの TPS / MSPT / プレイヤー数
* ノードの CPU / メモリ / ディスク使用量
* コンテナ / Pod 単位の状態情報
* プロキシVMのホストメトリクス

## 長期保存

短期監視は VictoriaMetrics 側で保持し、長期分析に必要なメトリクスは BigQuery へ集約しています。
これにより、**監視用途の軽さと、分析用途の保存性を分離**しています。

### BigQuery を使う理由

* 長期間の傾向分析がしやすい
* ダッシュボード / レポート基盤と連携しやすい
* 低頻度集約データを保存する用途と相性が良い

## ログ収集

```text
Minecraft Pods
  └─ log shipper → VictoriaLogs

k3s Nodes
  └─ Vector DaemonSet → VictoriaLogs
```

### 収集対象

* Minecraft サーバーログ
* ノードのシステムログ
* 補助コンポーネントの動作ログ

---

# バックアップ戦略

バックアップは、**ローカル保存 + 遠隔保存**の多層構成にしています。

## 方針

* ゲームワールドは定期バックアップ
* ローカルオブジェクトストレージへ一次退避
* 遠隔クラウドストレージへ二次退避
* 手動リストア可能な状態を維持

## バックアップ対象

* Java版ワールドデータ
* Bedrock版ワールドデータ
* 必要に応じて設定ファイル / 補助データ

## 設計意図

* 誤操作やワールド破損への備え
* 単一ストレージ障害に対する冗長化
* 長期保管コストと復旧性のバランス確保

---

# ディレクトリ構成

```text
.
├── Terraform/                # GCP・オンプレリソースの IaC
│   ├── gce.tf
│   ├── monitoring.tf
│   ├── proxmox.tf
│   ├── gcs_backup.tf
│   └── billing.tf
│
├── k8s/onprem/               # k3s クラスタ用マニフェスト
│   ├── backend-servers.yaml
│   ├── helm/
│   ├── bds-backup-cronjob.yaml
│   ├── gcs-backup-cronjob.yaml
│   ├── bq-metrics.yaml
│   ├── mc-log-shipper.yaml
│   └── vector-daemonset.yaml
│
├── gce/
│   ├── compose.yaml          # プロキシVM構成
│   ├── cloud-init.yaml
│   ├── monitoring/
│   └── monitoring-cloud-init.yaml
│
├── Ansible/                  # k3s セットアップ・デプロイ自動化
├── Grafana/                  # ダッシュボード JSON
├── mods/                     # カスタム MOD / 補助コード
├── ModList/                  # MODパック関連スクリプト
└── Documents/
    ├── README/               # ADR / Overview
    ├── Mermaids/             # アーキテクチャ図
    └── OperationPostmortem/  # 障害記録・運用知見
```

---

# 運用ルール

## Pod 再起動ポリシー

Minecraft サーバー系 Deployment は、**メモリ負荷の高いワークロード**として扱っています。
そのため、再起動時は旧 Pod と新 Pod の同時起動によるメモリ圧迫を避ける必要があります。

### 方針

* ローリング再起動を安易に使わない
* 必要に応じて明示的にスケールダウン → スケールアップする
* ワールド整合性とノードメモリを優先する

## kubectl / helm 運用

クラスタ操作は、**管理対象ノード経由で実行する運用**を前提にしています。
これにより、ローカル環境差分や誤接続を避け、運用経路を固定化しています。

## Terraform 運用

* `plan` を確認してから `apply`
* 機密値はコードへ直書きせず外部化
* GCP / オンプレ構成変更は IaC を正とする

---

# ブランチ戦略・コミット規約

## ブランチ運用

| ブランチ        | 用途       |
| ----------- | -------- |
| `main`      | 本番反映済み構成 |
| `feature/*` | 機能追加     |
| `fix/*`     | バグ修正     |
| `docs/*`    | ドキュメント更新 |

## コミットメッセージ

```text
<type>(<scope>): <subject>
```

| type       | 用途       |
| ---------- | -------- |
| `feat`     | 新機能      |
| `fix`      | バグ修正     |
| `docs`     | ドキュメント   |
| `refactor` | リファクタリング |
| `chore`    | 依存更新・雑務  |

### scope 例

* `gce`
* `k8s`
* `terraform`
* `monitoring`
* `backup`
* `bedrock`

---

# このリポジトリで表現したいこと

このプロジェクトは、単に Minecraft サーバーを立てるためのものではなく、以下のような**運用設計の一貫性**を示すことを目的としています。

* **クラウド入口 + オンプレ実行基盤**という役割分離
* **Terraform / Ansible / Kubernetes** を用いた段階的な構成管理
* **監視・ログ・長期分析・バックアップ**を含めた運用設計
* 個人開発環境であっても、**再現性・可観測性・復旧性**を意識したインフラ設計

---

# 関連ドキュメント

* `ADRs.md` : 技術的意思決定の記録
* `OperationPostmortem/` : 障害記録・運用上の学び
* `Grafana/` : ダッシュボード定義
* `k8s/onprem/` : ゲームサーバー / 補助コンポーネントのマニフェスト
* `Terraform/` : GCP / オンプレの IaC 定義

```
```