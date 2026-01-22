# 📝 インシデント・ポストモーテム: PaperMC ファイル競合

> **概要**
> このドキュメントは発生した事象を客観的に記録し、再発防止に繋げるためのものです。
> 犯人探しではなく、システムとプロセスの改善（Blameless Postmortem）を目的とします。

---

## 📅 基本情報

| 項目 | 内容 |
|------|------|
| 発生日時 | 2026-01-09 |
| 解消日時 | 2026-01-09 |
| 影響範囲 | Lobby / Survival サーバーに接続不可 |
| 対応者 | @ポテト君 |

---

## 🔍 1. 何が起きたか（状況）

### 事象概要

`deploy-lobby` と `deploy-survival` の Paper コンテナが起動後すぐにクラッシュし、CrashLoopBackOff 状態に陥った。

### 原因の連鎖

```
Paper の設定テンプレート (paper-global.yml.template) が起動時に毎回上書きされる仕様
    ↓
設定上書き時にファイルの上書きを拒否される
    ↓
CrashLoopBackOff
```

### タイムライン

- `--:--`: Lobby/Survival サーバーの CrashLoopBackOff を検知
- `--:--`: ログ確認により FileAlreadyExistsException を特定
- `--:--`: ConfigMap と PVC の競合を原因として特定
- `--:--`: Lobby の暫定対応（volumeMounts 削除）実施
- `--:--`: Survival の恒久対応（mountPath 変更）実施
- `--:--`: Velocity の誤変更をロールバック
- `--:--`: 全 Pod の正常動作を確認、復旧完了

---

## 🔬 2. 調査プロセス

### 2.1 Pod 状況確認

```bash
kubectl get pods -n minecraft
```

**結果**: Lobby / Survival が CrashLoopBackOff

### 2.2 ログ確認

```bash
kubectl logs deploy/deploy-lobby -n minecraft
kubectl logs deploy/deploy-survival -n minecraft
```

**結果**:

```
ERROR : Failed to sync and interpolate /config into /data/config:
FileAlreadyExistsException: /data/config/paper-global.yml
```

→ config ファイルの上書きエラーを確認

### 2.3 設定チェック（ConfigMap / Volume）

```bash
kubectl describe deploy deploy-lobby -n minecraft
kubectl describe deploy deploy-survival -n minecraft
```

**結果**:

```yaml
Mounts:
  /config/paper-global.yml from velocity-config (ConfigMap)
```

### 特定された原因

| パス | ソース | 説明 |
|------|--------|------|
| `/config` | ConfigMap | Velocity設定からマウント |
| `/data` | PVC | 永続ボリューム |

**→ この2つのパスで `paper-global.yml` が競合していた**

---

## 🛠️ 3. 対応内容

### 暫定対応（Lobby）

#### 3.1 ConfigMap からの設定コピーを停止

```bash
kubectl edit deployment deploy-lobby -n minecraft
```

volumeMounts から以下を削除:

```yaml
- mountPath: /data/config/paper-global.yml
  name: velocity-config
  subPath: paper-global.yml
```

#### 3.2 再デプロイ

```bash
kubectl rollout restart deployment deploy-lobby -n minecraft
```

**結果**: 2つの Pod が作成され、片方だけが起動

```bash
kubectl scale deploy deploy-lobby -n minecraft --replicas=0
kubectl scale deploy deploy-lobby -n minecraft --replicas=1
```

**結果**: 正しい Pod が1つだけ動作するようになった → **Lobby 復旧**

---

### 恒久対応（Survival）

#### 3.3 ConfigMap のマウントパス変更

```bash
kubectl edit deployment deploy-survival -n minecraft
```

**変更前**:

```yaml
mountPath: /data/config/paper-global.yml
```

**変更後**:

```yaml
mountPath: /config/paper-global.yml
```

> **Note**: 設定は `/config` 側に置くのが本来推奨されている

#### 3.4 再デプロイ（3.2 と同じ手順）

**結果**: → **Survival 復旧**

---

### 追加対応（Velocity ロールバック）

#### 3.5 Velocity の設定ロールバック

本来動いていた Velocity を変更したことにより別の障害が発生。
今回の障害とは関係がなかったため、設定をロールバックして解消。

**結果**: → **全 Pod 正常動作を確認**

---

## 💡 4. 学び・改善点

### 今回の教訓

| 観点 | 学び |
|------|------|
| 設定管理 | ConfigMap と Git 管理のどちらか片方に集約すべき |
| 問題切り分け | より早く理解・切り分けを行えば、寄り道せずに解決できた |
| 対応の一貫性 | Lobby と Survival で原因は同じなのに解決方法が異なってしまった |

### アクションアイテム

- [ ] **設定管理の統一**: ConfigMap による設定注入の方針をドキュメント化
- [ ] **マニフェストの修正**: 恒久対応（mountPath を `/config` に統一）を Git にコミット
- [ ] **Runbook 作成**: CrashLoopBackOff 発生時の調査手順を OPERATIONS.md に追記
- [ ] **テスト強化**: 設定変更時の事前検証手順を確立

---

## 📎 参考情報

### 関連リソース

- `deploy-lobby` - Lobby サーバー Deployment
- `deploy-survival` - Survival サーバー Deployment
- `velocity-config` - Velocity 設定 ConfigMap

### 正しい設定構成

```yaml
# 推奨: /config にマウントし、/data との競合を避ける
volumeMounts:
  - name: velocity-config
    mountPath: /config/paper-global.yml
    subPath: paper-global.yml
```

---

*Created by: ポテト君 Chaged by Tagomori0211*
