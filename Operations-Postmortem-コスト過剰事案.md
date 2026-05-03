<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📝 インシデント・ポストモーテム — TAK Pipeline コスト超過事案</h1>
<blockquote>
<p><strong>概要</strong>
設計時に月額 ¥7,650 を想定していた TAK Pipeline インフラが、実運用では月額 ¥34,105（割引前・設計値の 4.5 倍）に膨張していた事象の調査・改修記録。
犯人探しではなく、システムとプロセスの改善（Blameless Postmortem）を目的とする。</p>
</blockquote>
<hr>
<h2>📅 基本情報</h2>

項目 | 内容
-- | --
発生日時 | 2026-04-01 00:00（運用開始時点で潜在化）
検知日時 | 2026-04-30 22:00（請求コンソール日次グラフで気付き）
解消日時 | 2026-05-03 03:00（GCE単体構成への再設計完了）
所要時間 | 検知から解消まで約 53 時間（実作業時間 約 12 時間）
影響範囲 | TAK Pipeline GCP プロジェクト全体（サービス影響なし、月額課金のみ）
重要度 | High（無料クレジット枯渇後に月 ¥34,105 が露出する時限性あり）
対応者 | @tagomori0211（しなり）


<p><strong>最終削減率：割引前比 80.4%（年額 ¥329,000 削減）／ 設計目標 ¥7,650 を 13% 下回る達成</strong></p>
<hr>
<h2>💡 4. 学び・改善点</h2>
<h3>技術的な学び</h3>
<h4>「マネージドサービスは無料じゃない」の体感</h4>
<p>GKE Standard ゾーナルクラスタの「コントロールプレーン無料枠」は、実体としては「<strong>無料クレジットによる相殺</strong>」であり、永続的な無料ではなかった。マネージドサービスの真のコストは、<strong>前提条件（無料枠の継続性）が崩れた瞬間に露出する</strong>。</p>
<h4>Kubernetes の適用境界</h4>
<p><strong>「2〜3 コンテナで構成され、スケーリング要件のないワークロード」に Kubernetes は過剰</strong>。本ケースでは：</p>
<ul>
<li>GKE システム Pod 群（13 種）の常時稼働コスト</li>
<li>コントロールプレーン課金</li>
<li>Cloud NAT（プライベートクラスタの副作用）</li>
<li>LB 管理の複雑性（孤児 LB の発生）</li>
</ul>
<p>これらを合計して<strong>月 ¥27,000+</strong> が「k8s であること」自体のコストだった。同等機能を Docker Compose + GCE VM で実現すれば<strong>月 ¥4,000 で済む</strong>。</p>
<h4>「正しい問いを立てる」の重要性</h4>
<p>ACE 学習中に「<strong>この構成、k8s 必要か？</strong>」という問いを自分に立てたことが、Phase 4 の根本対応に繋がった。<strong>技術選定の妥当性を、運用フェーズで定期的に問い直す習慣</strong>は SRE の核心スキルの一つ。</p>
<h3>プロセス改善</h3>
<ul>
<li>[x] <strong>コスト監視の自動化</strong>: Cloud Billing Budget アラート設定（月 ¥10,000 で 50% / 80% / 100% 通知）</li>
<li>[ ] <strong>Billing Export → BigQuery → Looker Studio</strong>: 日次コスト推移の常時可視化（<code>tagomori-monitor.duckdns.org</code> ダッシュボードに統合予定）</li>
<li>[ ] <strong>forwarding-rule の Terraform import</strong>: GCP リソースを全て Terraform 管理下に置き、孤児リソースの発生を防止</li>
<li>[ ] <strong>CI チェック</strong>: <code>forwarding-rules count == k8s LoadBalancer Service count</code> の継続的検証（オーファン検知）</li>
<li>[ ] <strong>設計レビューチェックリスト</strong>: 「<strong>k8s が本当に必要か</strong>」の問いを設計フェーズの必須項目として追加</li>
</ul>
<h3>監視の強化</h3>
<ul>
<li>[x] <strong>Cloud Billing Budget</strong>: ¥10,000/月の閾値で Pub/Sub 通知</li>
<li>[ ] <strong>GCP Recommender API</strong>: 未使用リソース・サイズ過大リソースの定期監査</li>
<li>[ ] <strong>mc-proxy-1 のヘルスチェック</strong>: nginx / velocity / socat / tailscaled の死活監視を Prometheus に統合</li>
<li>[ ] <strong>静的 IP の VM デタッチ検知</strong>: VM 停止時の static IP 課金（¥540/月）開始を即座にアラート</li>
</ul>
<h3>ドキュメント整備</h3>
<ul>
<li>[x] 本ポストモーテム作成</li>
<li>[x] <strong>ADR-001</strong>: パブリック IP ノード採用判断の明文化（旧構成時点）</li>
<li>[ ] <strong>ADR-002</strong>: 「k8s 不採用」判断の明文化（Phase 4 の構造的決定）</li>
<li>[x] README.md にコスト削減実績セクション追加</li>
</ul>
<hr>
<h2>🎯 結論：本インシデントが示した SRE 原則</h2>
<blockquote>
<p><strong>"Kubernetes isn't always the answer."</strong>
適切な抽象化レベルの選択は、技術的判断ではなく<strong>経済的判断</strong>でもある。
月 ¥27,000 の差額は、ワークロードに対する抽象化のミスマッチがもたらした「<strong>過剰設計税</strong>」であった。</p>
</blockquote>
<hr>
<p><em>Created by: @tagomori0211（しなり）</em>
<em>Date: 2026-05-03</em>
<em>Reviewer: クロっち（AI assistant, Anthropic Claude）</em></p></body></html><!--EndFragment-->
</body>
</html>