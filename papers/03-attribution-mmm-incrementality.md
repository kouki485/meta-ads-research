# 03. 広告効果測定: インクリメンタリティ・Conversion Lift・Ghost Ads・MMM（Robyn）・GeoLift

## なぜ必要か

- 広告マネージャに出る成果数は、広告に接触した人の成果を数えたもの。「広告がなかったら起きなかった成果」＝**増分（インクリメンタル）効果** とは限らない。
- StefanBrain 研究や再現研究の「勝ち」は配信量・消化額に基づくラベルで、再現研究は「3日目の数字は配信先を予測するが、ROAS はほとんど予測しない」と指摘している（[01](01-stefanbrain-107048-meta-ads-2026.md)）。
- クライアントの実データと突き合わせるときは、**広告の成果数** と **実際の売上・来店・成約** を分けて持ち、可能なら増分を確かめる設計が要る。

## Conversion Lift（Meta のリフト測定）

Meta「Conversion Lift Measurement for Facebook Ads」による仕組み:
1. キャンペーン作成時に、ランダムに **テスト群（広告を見る人）** と **対照群（広告を見ない人）** を作る
2. 広告主がコンバージョンデータを Meta と安全に共有する（ピクセルや、POS などのデータ）
3. テスト群と対照群のコンバージョンを比べ、広告による追加分（リフト）を出す
4. 結果は広告マネージャで確認できる

同記事が挙げる課題意識: ラストクリックへの依存（クリックしなくても広告を見た効果がある）、モバイルへの移行と実店舗での購入が多いこと、デジタル広告の因果を測る標準がなかったこと。

事例（同記事）: Open Colleges は、Conversion Lift で測った獲得単価が、ラストクリックモデルの示す値より23%低かった。The Land of Nod は Facebook による獲得リフト12%。

関連論文: C. H. Bryan Liu, Elaine M. Bettaney, Benjamin Paul Chamberlain「Designing Experiments to Measure Incrementality on Facebook」（arXiv:1806.02588、2018年、AdKDD & TargetAd Workshop 2018 採録）。Facebook のリフトテストは通常のA/Bテストと違うため、検出力や必要サンプルサイズの計算方法を示し、複数セルのリフトテストにも拡張している。

## Ghost Ads（対照群の作り方を工夫する手法）

- Garrett A. Johnson, Randall A. Lewis, Elmar I. Nubbemeyer「Ghost Ads: Improving the Economics of Measuring Online Ad Effectiveness」（Journal of Marketing Research, 2017）
- 広告効果を測るには「広告を見なかったらどう行動したか」を知る必要がある。Ghost Ads は、ランダム化実験の中で、広告を見た人に対応する対照群の人（本来なら広告が表示されるはずだった人）を特定して比較する
- 論文要旨によると、PSA（公益広告）を対照群に見せる方式や Intent-to-Treat 型のA/Bテストに比べ、実験コストを下げ、測定精度を上げ、配信をリアルタイムに最適化する広告プラットフォームでも使える
- ネット小売のディスプレイ・リターゲティングで、サイト訪問 +17%、購入 +11% という結果を示した
- Intent-to-Treat や PSA の実験と比べ、同程度の精度で、少なくとも1桁少ない費用でリフトを測れるとしている

## MMM（マーケティング・ミックス・モデリング）と Meta Robyn

- Robyn は Meta Marketing Science の、実験的でオープンソースの MMM パッケージ（公式ドキュメント）
- 論文: Julian Runge, Igor Skokan, Gufeng Zhou, Koen Pauwels「Packaging Up Media Mix Modeling: An Introduction to Robyn's Open-Source Approach」（arXiv:2403.14674、2024-03-08 投稿、2025-01-24 改訂）
  - プライバシー重視の変化で、個人単位の決定的なアトリビューションが難しくなり、MMM が再び注目されている
  - 中小企業は高度な独自モデリングを導入する人材・体制が乏しい。Robyn は MMM を「パッケージ化」して導入しやすくし、よくあるバイアスを抑えることを狙う
  - 著者自身、ここで述べた解決策は確定的なものではなく、進化中の取り組みの整理だとしている

Robyn 公式ドキュメントが挙げる特徴:
- **人のバイアスを減らす**: Facebook の AI ライブラリ Nevergrad の進化的アルゴリズムでハイパーパラメータを自動最適化。多重共線性と過学習を抑えるリッジ回帰。Prophet でトレンド・季節性・祝日を自動分解
- **正解（ground truth）に合わせる**: 地域ベースの実験、Facebook のリフト、MTA などの結果でモデルを較正（キャリブレーション）する
- **意思決定に使える**: 予算を再配分して成果を最大化する予算アロケーター
- **プライバシーに配慮**: 個人情報や個人単位のログが不要。Cookie やピクセルに依存しない

## GeoLift（地域単位の実験）

- facebookincubator/GeoLift: 地域ベースの実験を設計・分析するオープンソースの Python パッケージ。合成コントロール法に基づき、広告キャンペーンの真の増分効果（リフト）を測る
- Meta 上で地理的なホールドアウトを宣言でき、実験後は地域×日の成果データを渡して分析する

## 実店舗クライアントでの使い方（考え方の整理）

| やりたいこと | 使える手段 | 必要なデータ |
| --- | --- | --- |
| 広告のあとに起きた成果を見る | 広告マネージャの成果数、ピクセル／コンバージョンAPI | 広告レポート |
| 実際の売上・来店と合わせる | 広告レポートと POS・予約・来店データの突き合わせ | 日次・週次の売上、来店動機など |
| 広告がなかったら起きなかった成果を測る | Conversion Lift、地域ホールドアウト（GeoLift） | テスト設計、十分な期間と規模 |
| 複数施策をまとめて評価する | MMM（Robyn など）＋実験結果での較正 | 週次などの媒体別費用と成果の時系列、季節要因 |

※ 小規模な店舗でリフト実験や MMM が十分な精度で回るかは、データ量次第。ここでは手法の整理にとどめ、実施可否は実データで判断する。

## 出典

- Meta「Conversion Lift Measurement for Facebook Ads」: https://business.meta.com/news/conversion-lift-measurement/
- Meta ビジネスヘルプセンター「About Conversion Lift」: https://www.facebook.com/business/help/221353413010930
- Designing Experiments to Measure Incrementality on Facebook: https://arxiv.org/abs/1806.02588
- Ghost Ads（SAGE, Journal of Marketing Research 2017）: https://journals.sagepub.com/doi/10.1509/jmr.15.0297 （要旨は NBER 会議論文版 PDF https://conference.nber.org/conf_papers/f84173.pdf で確認）
- Robyn 論文: https://arxiv.org/abs/2403.14674
- Robyn 公式ドキュメント: https://facebookexperimental.github.io/Robyn/
- Robyn GitHub: https://github.com/facebookexperimental/Robyn
- GeoLift GitHub: https://github.com/facebookincubator/GeoLift
