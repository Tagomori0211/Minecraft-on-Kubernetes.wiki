# 運用監視フロー

TAK Pipeline の運用・監視に関する手順書です。

---

## 📖 目次

1. [監視体制概要](#監視体制概要)
2. [日常監視](#日常監視)
3. [ログ確認](#ログ確認)
4. [アラート対応](#アラート対応)
5. [障害対応フロー](#障害対応フロー)
6. [定期メンテナンス](#定期メンテナンス)
7. [バックアップ・リストア](#バックアップリストア)
8. [緊急連絡先・エスカレーション](#緊急連絡先エスカレーション)

---

## 監視体制概要

### 監視アーキテクチャ

```mermaid
flowchart TB
    subgraph Targets["監視対象"]
        GKE_Pods["GKE Pods"]
        K3S_Pods["k3s Pods"]
    end

    subgraph Collectors["メトリクス収集"]
        MC_Monitor["mc-monitor<br/>(Prometheus Exporter)"]
        GMP["GKE Managed<br/>Prometheus"]
    end

    subgraph Visualization["可視化"]
        Console["GCP Console"]
        Grafana["Grafana<br/>(Optional)"]
    end

    subgraph Alerting["アラート"]
        CloudMonitoring["Cloud Monitoring"]
        Discord["Discord Webhook<br/>(Optional)"]
    end

    GKE_Pods --> MC_Monitor
    K3S_Pods --> MC_Monitor
    MC_Monitor --> GMP
    GMP --> Console
    GMP --> Grafana
    GMP --> CloudMonitoring
    CloudMonitoring --> Discord
```

### 監視項目一覧

| カテゴリ | 項目 | 閾値 | 確認方法 |
|----------|------|------|----------|
| **リソース** | Pod CPU使用率 | > 80% | GCP Console / kubectl top |
| **リソース** | Pod Memory使用率 | > 85% | GCP Console / kubectl top |
| **可用性** | Pod Ready状態 | != Running | kubectl get pods |
| **ネットワーク** | Tailscale接続 | Disconnected | tailscale status |
| **アプリ** | プレイヤー数 | - | mc-monitor metrics |
| **アプリ** | TPS (Ticks Per Second) | < 18 | mc-monitor metrics |

---

## 日常監視

### 朝の確認ルーチン（推奨）

```bash
# 1. GKE Pod状態確認
kubectl get pods -n minecraft -o wide

# 期待される出力例:
# NAME                        READY   STATUS    RESTARTS   AGE
# velocity-xxxxx              2/2     Running   0          2d
# lobby-xxxxx                 2/2     Running   0          2d

# 2. オンプレ Pod状態確認（k3s）
kubectl --kubeconfig=/path/to/k3s.yaml get pods -n minecraft

# 3. Tailscale接続確認
kubectl exec -it deploy/velocity -n minecraft -c tailscale -- tailscale status

# 4. リソース使用状況
kubectl top pods -n minecraft
```

### クイックヘルスチェック

```bash
#!/bin/bash
# health-check.sh

echo "=== GKE Pods ==="
kubectl get pods -n minecraft --no-headers | \
  awk '{if($3!="Running" || $2!~/^[0-9]+\/[0-9]+$/) print "⚠️ " $0; else print "✅ " $0}'

echo ""
echo "=== Tailscale Status ==="
kubectl exec deploy/velocity -n minecraft -c tailscale -- tailscale status --json | \
  jq -r '.Peer | to_entries[] | "\(.value.HostName): \(.value.Online)"'

echo ""
echo "=== Resource Usage ==="
kubectl top pods -n minecraft --no-headers | \
  awk '{print $1 ": CPU=" $2 ", Mem=" $3}'
```

---

## ログ確認

### ログ取得コマンド

```bash
# Velocity Proxy ログ
kubectl logs -f deploy/velocity -n minecraft -c velocity

# Velocity Tailscale Sidecar ログ
kubectl logs -f deploy/velocity -n minecraft -c tailscale

# Lobby Server ログ
kubectl logs -f deploy/lobby -n minecraft -c minecraft

# オンプレ Survival Server ログ
kubectl logs -f deploy/deploy-survival -n minecraft -c minecraft

# オンプレ Industry Server ログ
kubectl logs -f deploy/deploy-industry -n minecraft -c minecraft
```

### ログ検索パターン

| 症状 | 検索キーワード | コマンド例 |
|------|---------------|-----------|
| 接続エラー | `Exception`, `Error`, `refused` | `kubectl logs deploy/velocity -c velocity \| grep -i error` |
| プレイヤー問題 | `kicked`, `disconnected`, `timeout` | `kubectl logs deploy/velocity -c velocity \| grep -iE 'kick\|disconnect'` |
| メモリ問題 | `OutOfMemory`, `GC` | `kubectl logs deploy/deploy-survival -c minecraft \| grep -i memory` |
| Tailscale問題 | `failed`, `unreachable` | `kubectl logs deploy/velocity -c tailscale \| grep -iE 'fail\|error'` |

### 過去ログ取得

```bash
# 過去1時間のログ
kubectl logs deploy/velocity -n minecraft -c velocity --since=1h

# 過去のPod（クラッシュ後）
kubectl logs deploy/velocity -n minecraft -c velocity --previous

# タイムスタンプ付き
kubectl logs deploy/velocity -n minecraft -c velocity --timestamps
```

---

## アラート対応

### アラート種別と対応

```mermaid
flowchart TD
    Alert["アラート発生"]
    
    Alert --> CheckType{"アラート種別"}
    
    CheckType -->|"Pod CrashLoop"| CrashLoop["Pod再起動確認"]
    CheckType -->|"High Memory"| Memory["メモリ確認"]
    CheckType -->|"Tailscale Down"| Tailscale["VPN確認"]
    CheckType -->|"High Latency"| Latency["ネットワーク確認"]
    
    CrashLoop --> CheckLogs["ログ確認"]
    Memory --> CheckUsage["kubectl top"]
    Tailscale --> CheckTS["tailscale status"]
    Latency --> CheckNetwork["ping / traceroute"]
    
    CheckLogs --> Fix["問題修正"]
    CheckUsage --> Fix
    CheckTS --> Fix
    CheckNetwork --> Fix
    
    Fix --> Verify["動作確認"]
    Verify --> Close["アラートクローズ"]
```

### 対応手順詳細

#### Pod CrashLoopBackOff

```bash
# 1. 状態確認
kubectl get pods -n minecraft
kubectl describe pod <pod-name> -n minecraft

# 2. ログ確認
kubectl logs <pod-name> -n minecraft --previous

# 3. よくある原因と対処
# - メモリ不足 → resources.limits 増加
# - 設定エラー → ConfigMap/Secret 確認
# - イメージ問題 → イメージタグ確認

# 4. 再デプロイ
kubectl rollout restart deploy/<deployment-name> -n minecraft
```

#### メモリ高使用率

```bash
# 1. 現在の使用量確認
kubectl top pods -n minecraft

# 2. 詳細確認
kubectl exec -it <pod-name> -n minecraft -- sh -c "cat /proc/meminfo"

# 3. 対処
# - 一時的 → Pod再起動で解放
# - 恒常的 → resources.requests/limits の見直し
```

#### Tailscale 接続断

```bash
# 1. 状態確認
kubectl exec deploy/velocity -n minecraft -c tailscale -- tailscale status

# 2. 再認証（必要な場合）
kubectl exec deploy/velocity -n minecraft -c tailscale -- tailscale up --authkey=<NEW_KEY>

# 3. ルート確認
kubectl exec deploy/velocity -n minecraft -c tailscale -- tailscale status --json | jq '.Peer'

# 4. オンプレ側確認
kubectl exec deploy/tailscale-subnet-router -n minecraft -- tailscale status
```

---

## 障害対応フロー

### 障害レベル定義

| レベル | 定義 | 例 | 対応時間目標 |
|--------|------|-----|-------------|
| **Critical** | 全サービス停止 | GKE クラスターダウン | 即時 |
| **High** | 主要機能停止 | Velocity停止、全員接続不可 | 30分以内 |
| **Medium** | 一部機能停止 | 特定サーバー接続不可 | 2時間以内 |
| **Low** | 軽微な問題 | 遅延増加、ログエラー | 24時間以内 |

### 障害対応チェックリスト

```markdown
## 障害対応記録

- [ ] 発生日時: YYYY-MM-DD HH:MM
- [ ] 検知方法: (アラート / ユーザー報告 / 定期監視)
- [ ] 影響範囲: (全体 / 一部サーバー / 特定ユーザー)
- [ ] 障害レベル: (Critical / High / Medium / Low)

### 初動対応
- [ ] 状況確認（kubectl get pods）
- [ ] ログ確認
- [ ] 影響範囲特定

### 原因調査
- [ ] 直近の変更確認
- [ ] エラーメッセージ分析
- [ ] 関連リソース確認

### 復旧作業
- [ ] 対処実施
- [ ] 動作確認
- [ ] ユーザー影響確認

### 事後対応
- [ ] 根本原因特定
- [ ] 再発防止策検討
- [ ] ドキュメント更新
```

### ロールバック手順

```bash
# Deployment のロールバック
kubectl rollout undo deploy/velocity -n minecraft
kubectl rollout undo deploy/lobby -n minecraft

# 特定リビジョンへのロールバック
kubectl rollout history deploy/velocity -n minecraft
kubectl rollout undo deploy/velocity -n minecraft --to-revision=2

# Terraform のロールバック（GKE設定）
cd Terraform
git checkout HEAD~1 -- gke.tf
terraform plan
terraform apply
```

---

## 定期メンテナンス

### 週次メンテナンス

| 作業 | 手順 | 所要時間 |
|------|------|----------|
| イメージ更新確認 | Docker Hub で最新タグ確認 | 5分 |
| セキュリティパッチ確認 | GKE / k3s のアップデート情報確認 | 10分 |
| リソース使用傾向確認 | 過去1週間のメトリクス確認 | 15分 |
| ログローテーション確認 | 古いログの削除確認 | 5分 |

### 月次メンテナンス

| 作業 | 手順 | 所要時間 |
|------|------|----------|
| Kubernetes バージョン確認 | GKE リリースノート確認 | 15分 |
| Terraform プロバイダ更新 | `terraform init -upgrade` | 10分 |
| Secret ローテーション | Tailscale AuthKey 更新等 | 30分 |
| コスト分析 | GCP Billing レポート確認 | 15分 |

### メンテナンスウィンドウ

```yaml
# GKE メンテナンスウィンドウ設定（main.tf より）
maintenance_policy {
  recurring_window {
    start_time = "2024-01-01T17:00:00Z"  # JST 02:00
    end_time   = "2024-01-01T21:00:00Z"  # JST 06:00
    recurrence = "FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR"
  }
}
```

**推奨メンテナンス時間**: 平日深夜 02:00 - 06:00 (JST)

---

## バックアップ・リストア

### バックアップ対象

| データ | 保存場所 | バックアップ方法 | 頻度 |
|--------|----------|-----------------|------|
| Survival ワールド | PVC (onprem) | `kubectl cp` / スナップショット | 日次 |
| Industry ワールド | PVC (onprem) | `kubectl cp` / スナップショット | 日次 |
| ConfigMap/Secret | Kubernetes | マニフェスト Git管理 | 変更時 |
| Terraform State | ローカル / GCS | `terraform state pull` | 変更時 |

### ワールドデータバックアップ

```bash
#!/bin/bash
# backup-worlds.sh

BACKUP_DIR="/backup/minecraft/$(date +%Y%m%d)"
mkdir -p "$BACKUP_DIR"

# Survival
kubectl exec deploy/deploy-survival -n minecraft -c minecraft -- \
  tar czf - /data/world > "$BACKUP_DIR/survival-world.tar.gz"

# Industry
kubectl exec deploy/deploy-industry -n minecraft -c minecraft -- \
  tar czf - /data/world > "$BACKUP_DIR/industry-world.tar.gz"

echo "Backup completed: $BACKUP_DIR"
ls -la "$BACKUP_DIR"
```

### リストア手順

```bash
#!/bin/bash
# restore-world.sh <server> <backup-file>

SERVER=$1
BACKUP_FILE=$2

# 1. サーバー停止
kubectl scale deploy/deploy-$SERVER -n minecraft --replicas=0

# 2. リストア
kubectl run restore-pod --image=busybox --restart=Never -- sleep 3600
kubectl cp "$BACKUP_FILE" restore-pod:/tmp/world.tar.gz
kubectl exec restore-pod -- tar xzf /tmp/world.tar.gz -C /data

# 3. サーバー再開
kubectl scale deploy/deploy-$SERVER -n minecraft --replicas=1
kubectl delete pod restore-pod
```

---

## 緊急連絡先・エスカレーション

### エスカレーションフロー

```mermaid
flowchart TD
    Incident["障害発生"]
    
    Incident --> L1["L1: 担当者<br/>初動対応・ログ確認"]
    
    L1 -->|"30分以内に解決"| Resolved["解決"]
    L1 -->|"解決困難"| L2["L2: 管理者<br/>設定変更・ロールバック"]
    
    L2 -->|"1時間以内に解決"| Resolved
    L2 -->|"解決困難"| L3["L3: 外部サポート<br/>GCP / Tailscale"]
    
    L3 --> Resolved
```

### 連絡先リスト

| レベル | 担当 | 連絡方法 | 対応内容 |
|--------|------|----------|----------|
| L1 | 運用担当 | Discord / Slack | 初動対応、ログ確認 |
| L2 | インフラ管理者 | 電話 / メール | 設定変更、緊急対応 |
| L3 | GCP サポート | GCP Console | クラウド基盤障害 |
| L3 | Tailscale サポート | Web | VPN障害 |

### 参考リンク

| サービス | URL |
|----------|-----|
| GCP Status | https://status.cloud.google.com/ |
| GKE リリースノート | https://cloud.google.com/kubernetes-engine/docs/release-notes |
| Tailscale Status | https://status.tailscale.com/ |
| k3s ドキュメント | https://docs.k3s.io/ |

---

## 📝 運用ログテンプレート

```markdown
# 運用ログ YYYY-MM-DD

## 定期確認
- [ ] Pod状態: OK / NG
- [ ] Tailscale: Connected / Disconnected
- [ ] リソース使用率: CPU __% / Mem __%
- [ ] プレイヤー数: __ 人

## インシデント
(なければ「なし」と記載)

## 作業実施
(なければ「なし」と記載)

## 備考

```

---

## 🔗 関連ドキュメント

- [OVERVIEW.md](./OVERVIEW.md) - コラボレーター向け概要
- [README.md](../README.md) - プロジェクト概要
