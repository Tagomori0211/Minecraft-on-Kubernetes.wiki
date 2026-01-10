# Postmortem Template

## 概要
- 発生日時:
- 影響範囲:
- 対応者:

## 何が起きたか
（ここに状況を書く）

## 調査プロセス
（使ったコマンドとその結果）

## 対応内容
（何を変更したか）

## 学び・改善点
（次回同じことが起きないために）

# Postmortem : PaperMC ファイル競合

## 概要
- 発生日時: 2026-01-09
- 影響範囲: Lobby/Survival サーバに接続不可
- 対応者: ポテト君

## 何が起きたか
deploy-lobby と deploy-survival の Paper コンテナが起動後すぐにクラッシュ  
原因は以下に集約される:  

Paper の設定テンプレート (paper-global.yml.template) が起動時に毎回上書きされる仕様  

↓  

設定上書き時にファイルの上書きを拒否される  

↓  

CrashLoopBackOff

## 調査プロセス

#### 1. Pod 状況確認
```sh
kubectl get pods -n minecraft
```
↓  
Lobby/Survival が CrashLoopBackOff

#### 2. ログ確認
```sh
kubectl logs deploy/deploy-lobby -n minecraft
kubectl logs deploy/deploy-survival -n minecraft
```
↓
```
ERROR : Failed to sync and interpolate /config into /data/config:
FileAlreadyExistsException: /data/config/paper-global.yml
```
configファイルの上書きエラー

#### 3. 設定チェック (ConfigMap / Volume)
```sh
kubectl describe deploy deploy-lobby -n minecraft
kubectl describe deploy deploy-survival -n minecraft
```
↓
```
Mounts:
  /config/paper-global.yml from velocity-config (ConfigMap)
```
/config 側の設定 ... ConfigMapから  
/data 側の設定 ... PVCから  
この2つが競合

## 対応内容
以下の対応を実施  

#### 1. ConfigMapからの設定コピーを停止(lobby)
```
kubectl edit deployment deploy-lobby
```
↓
volumeMountsから
```
- mountPath: /data/config/paper-global.yml
  name: velocity-config
  subPath: paper-global.yml
```
を削除
#### 2. 再デプロイ(lobby)
```
kubectl rollout restart deployment deploy-lobby
```
↓  
2つPodができ、片方だけが起動  
↓  
```
kubectl scale deploy deploy-lobby --replicas=0
kubectl scale deploy deploy-lobby --replicas=1
```
正しいPodが1つだけ動くようになった  
lobbyの問題は解消
#### 3. ConfigMapでコピー先の変更(survival)
```
kubectl edit deployment deploy-survival
```
↓
変更前
```
mountPath: /data/config/paper-global.yml
```
変更後
```
mountPath: /config/paper-global.yml
```
設定は /config 側に置くのが本来推奨されている  
#### 4. 再デプロイ(survivalで2と同じ手順)
survivalの問題は解消
#### 5. velocityのロールバック
本来動いていたvelocityを変更したことにより別の障害が発生  
今回の障害とは関係がなかったので設定をロールバックし解消  

以上の手順によりすべてのPodが正常に動作するようになった

## 学び・改善点
設定はConfigMapかgit管理のどちらか片方に集約させるべき  
問題への理解と切り分けをより早く行えば、寄り道せずにストレートに問題を解決できるはず  
lobbyとsurvivalで障害の原因は同様であることに対し、問題解決の方法が別々になっている