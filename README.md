# Meta広告リサーチまとめ（meta-ads-research）

Meta広告（Facebook / Instagram 広告）に関する **実証研究・Meta公式の技術記事・Xで話題になった投稿/記事** を1か所にまとめたリポジトリです。
あとで **AIスキル化** し、**クライアントの実運用データと突き合わせて検証する** ための準備資料として作りました。

- 作成日: 2026-12-21（JST）
- 数字・日付・URLは、各ファイルの「出典」に書いた一次情報・記事を確認して記載しています。確認できなかったことは「未確認」と書いています。
- 本文はすべて要約です。原文の転載はしていません。

## ディレクトリ構成

```
meta-ads-research/
├── README.md                                   このファイル（目的・全体サマリー・注意点）
├── papers/
│   ├── 01-stefanbrain-107048-meta-ads-2026.md  StefanBrain「Meta広告10万7,048本」研究の詳細＋再現研究
│   ├── 02-meta-official-ai-andromeda-gem-genrecs.md  Meta公式の配信AI（Andromeda / GEM / GenRecs / Lattice）
│   └── 03-attribution-mmm-incrementality.md    効果測定（Conversion Lift / Ghost Ads / Robyn MMM / GeoLift）
├── x-articles/
│   └── README.md                               Xの注目投稿・X記事の一覧（URL・投稿者・日付・要点）
└── skill-prep/
    └── hypotheses-and-checks.md                スキル化・実データ突合用のチェックリスト
```

## 全体サマリー

### 1. StefanBrain 研究（2026-12-15）: 「Meta広告の98%は失敗する。勝負は3日目でつく」
- 月10万ドル以上使うD2C ECアカウントの、12か月分・決着済みクリエイティブ **107,048本** を分析。勝ち広告は **1,878本（1.75%）**。
- **3日目**: 3日目までに「消化がCPAの0.5倍未満かつ購入0件」だった58,146本のうち、のちに勝ったのは **109本（0.19%）**。勝ち広告の **77%**（アカウント中央値）は3日目までに購入3件以上。
- **作り直し**: 勝ち広告の作り直しの勝率 **6.48%**、新規案 **1.60%**、勝っていない広告の作り直し **1.16%**。勝ち広告の冒頭（フック）差し替えは **11.0%**。一方で実際の作り直しは「勝っていない広告」に27,162本、「勝ち広告」に1,142本（約24対1）。
- **まとめ出し**: 100本あたりの勝ち本数は、1本ずつ出すと7.1本、16本以上まとめて出すと0.9本。
- **勝ち広告の寿命**: ピーク維持は中央値 **17日**、最初の作り直しが出るのは中央値 **23日目**。
- 詳細は [papers/01](papers/01-stefanbrain-107048-meta-ads-2026.md)。

### 2. 再現研究（Common Thread Collective Research、2026-12-17）: 「3日目が予測するのは勝ちか、配信が付くかか」
- 58のECアカウントで107,048本を作り直し、数字はほぼ再現（3日目に冷え込んだ68,702本のうち、のちに勝ったのは108本＝0.16%）。
- ただし **「勝ち」の定義が配信量（消化額）に基づく** ため、3日目の数字は「その後どこに予算が回るか」を当てているだけで、**ROAS（費用対効果）はほとんど当てていない** と指摘。3日目に好調だった広告のその後のROASは、同じ広告セットの他の広告と同等（1.00倍）。
- → 「3日目で止める／残す」の判断は、**配信が付くかの判断** であって、**儲かるかの判断** とは限らない、という読み方が必要。

### 3. Meta公式の配信AI: Andromeda / GEM / GenRecs / Lattice
- **Andromeda**: 数千万件の広告から数千件に絞る「候補選び（リトリーバル）」の仕組み。2024年導入、2026年10月に次世代版。
- **GEM**: 広告推薦の基盤モデル（2025年3月導入）。学んだことを実際に配信を決める多数のモデルに渡す。
- **GenRecs**: 広告のテキスト・画像を読み、中身を表す「語彙（トークン）」で広告を表現。実績の少ない新しい広告にも似た広告の学習を引き継ぐ。
- 共通する方向性: 広告主が細かくターゲティングするより、**広告の中身と、広告主が送る成果データ** から配信先が決まる。
- 詳細は [papers/02](papers/02-meta-official-ai-andromeda-gem-genrecs.md)。

### 4. 効果測定（因果の検証）
- 広告マネージャの成果数は「広告のあとに起きた成果」であって、「広告がなければ起きなかった成果（増分）」とは限らない。
- **Conversion Lift**（ランダム化したテスト群／対照群の比較）、**Ghost Ads**（対照群の作り方を工夫する手法）、**Robyn**（MetaのオープンソースMMM）、**GeoLift**（地域単位の実験）を整理。
- 詳細は [papers/03](papers/03-attribution-mmm-incrementality.md)。

### 5. Xの注目投稿
- 元ポスト（@coleschfr、2026-12-15 UTC）は、確認時点で表示 約73万、ブックマーク 約1.1万。
- 日本語では @kwm_co_jp のスレッド、@CMOAI_icra の要約、@hidek1_m のX記事（年3億円運用の考え方）などが反応大。
- 詳細は [x-articles/README.md](x-articles/README.md)。

## 実務・中小アカウントに当てはめるときの注意点

1. **対象規模が違う**: StefanBrain・再現研究とも、月10万ドル（約1,500万円）以上など大規模ECの配信ログ。月数万〜数十万円の店舗アカウントでは、3日で購入3件がそもそも集まらないことが多い。
2. **「勝ち」の定義が独自**: 勝ち＝配信量・消化額を継続して稼いだ広告。利益やROASで勝った広告とは限らない（再現研究の指摘）。
3. **相関であって因果ではない**: どちらも配信ログの観察研究。作り直し方やまとめ出しを変えたら勝率が上がる、とまでは示していない。
4. **購入までの時間が長い商材は不利**: 3日目の購入が少なく数えられる（StefanBrain自身が限界として記載）。無料体験・来店など成果が遅れて出るビジネスでは「3日目ルール」をそのまま使えない。
5. **民間レポートで査読なし**: 元データは非公開。StefanBrainは広告制作ツールの会社（デジタルレクラメの指摘）。
6. **公式の数字は自己申告**: Meta公式記事の改善率は「最大」「対象層」などの条件付きが多く、第三者検証はない（SIGNALZの指摘）。
7. **だから「仮説」として扱う**: 論文の数字は運用ルールにせず、[skill-prep/hypotheses-and-checks.md](skill-prep/hypotheses-and-checks.md) の項目で自社データと突き合わせて確かめる。

## 収録ソース一覧（主なもの）

| 種別 | タイトル | URL |
| --- | --- | --- |
| 研究 | StefanBrain Research「Why Do 98% of Meta Ads Fail? The Verdict Is In by Day 3.」（2026-12-15） | https://x.com/coleschfr/status/2132931820601933866 （投稿に5ページの画像として添付） |
| 再現研究 | Common Thread Collective Research「Does Day 3 Predict a Winning Ad, or a Funded One?」（2026-12-17） | https://x.com/TaylorHoliday/status/2133706305588326564 |
| 報道 | AdTechRadar「Study of 107,000 Meta Ads Goes Viral」（2026-12-15） | https://adtechradar.com/2026/12/15/meta-ads-study-paid-social/ |
| 日本語解説 | セルフプラス（2026-12-18） | https://self-plus.co.jp/knowledge/ec-news/meta-ads-107048-creatives-study-2026-12/ |
| 日本語解説 | デジタルレクラメ（2026-12-19） | https://www.digital-reclame.co.jp/blog/meta-ads-creative-study-202612/ |
| 日本語解説 | SIGNALZ「Meta広告の配信AI『Andromeda』『GEM』『GenRecs』の仕組み」（2026-11-03） | https://signalz.jp/news/meta-andromeda-gem-genrecs-explained |
| Meta公式 | Andromeda（2024-12-02） | https://engineering.fb.com/2024/12/02/production-engineering/meta-andromeda-advantage-automation-next-gen-personalized-ads-retrieval-engine/ |
| Meta公式 | Andromeda 次世代版（2026-10-28） | https://engineering.fb.com/2026/10/28/ml-applications/meta-andromeda-next-gen-ads-retrieval-gpu-co-design/ |
| Meta公式 | GEM（2025-11-10） | https://engineering.fb.com/2025/11/10/ml-applications/metas-generative-ads-model-gem-the-central-brain-accelerating-ads-recommendation-ai-innovation/ |
| Meta公式 | GEM スケーリング（2026-10-13） | https://engineering.fb.com/2026/10/13/ml-applications/generative-ads-model-gem-scaling-frontier-ads-ai/ |
| Meta公式 | GenRecs Tokenization（2026-10-19） | https://engineering.fb.com/2026/10/19/ml-applications/genrecs-tokenization-transforming-ads-recommendation-at-meta-with-stable-model-vocabulary/ |
| Meta公式 | Inside the Three New AI innovations in Ads Ranking（2026-10-28） | https://business.meta.com/news/three-new-ai-innovations-in-ads-ranking/ |
| Meta公式 | 広告主のパフォーマンスを高める: Metaの広告ランキングにおけるAIイノベーション（2025-03-27、Lattice紹介） | https://business.meta.com/news/ai-innovation-in-metas-ads-ranking-driving-advertiser-performance/ |
| 論文 | Meta Lattice（arXiv:2512.09200、KDD 2026採録） | https://arxiv.org/abs/2512.09200 |
| 論文 | Robyn（arXiv:2403.14674） | https://arxiv.org/abs/2403.14674 |
| 論文 | Ghost Ads（Johnson, Lewis, Nubbemeyer, Journal of Marketing Research, 2017） | https://journals.sagepub.com/doi/10.1509/jmr.15.0297 |
| 論文 | Designing Experiments to Measure Incrementality on Facebook（arXiv:1806.02588） | https://arxiv.org/abs/1806.02588 |
| Meta公式 | Conversion Lift Measurement for Facebook Ads | https://business.meta.com/news/conversion-lift-measurement/ |
