# 02. Meta公式の配信AI: Andromeda / GEM / GenRecs / Lattice

## 全体像

Metaの広告配信は大きく **①候補選び（リトリーバル）→ ②順位付け（ランキング）** の2段階です。

- **Andromeda**: ①候補選び。数千万件の広告から数千件の候補に絞る（Andromeda 2024年記事の説明）
- **GenRecs**: ①を補強。広告の中身を「語彙（セマンティックトークン）」で表し、実績の少ない広告も扱えるようにする
- **GEM**: ②順位付けの土台になる基盤モデル。学んだことを、実際に配信を決める多数のモデルに渡す
- **Lattice**: 目的・配信面ごとに分かれていた多数の小さなランキングモデルを、まとめて学習するアーキテクチャ

Meta for Business の記事（2026-10-28）は、これらの改善は自動で適用され、広告主が切り替える設定や新しいキャンペーン種別はないと書いています。そのうえで、成果を左右するのは「最適化させる成果（アウトカム）」「共有するデータの質（効果測定を含む）」「最適化をモデルに任せる度合い」だとしています。

## 時系列

| 時期 | 出来事 | 出典 |
| --- | --- | --- |
| 2024-12-02 | Andromeda の技術記事。Instagram・Facebook に展開済み | Engineering at Meta |
| 2025-03 | GEM 導入（Meta for Business 2026-10-28 の記事による） | Meta for Business |
| 2025-03-27 | Meta for Business「広告ランキングにおけるAIイノベーション」4つ（GEM / Lattice / Andromeda / 逐次学習）を紹介 | Meta for Business |
| 2025-11-10 | GEM の技術記事 | Engineering at Meta |
| 2025-12-09 | 論文「Meta Lattice」arXiv 投稿（KDD 2026 採録） | arXiv |
| 2026-10-13 | GEM スケーリングの技術記事 | Engineering at Meta |
| 2026-10-19 | GenRecs Tokenization の技術記事 | Engineering at Meta |
| 2026-10-28 | Andromeda 次世代版の技術記事、3つをまとめた Meta for Business 記事 | Engineering at Meta / Meta for Business |

## Andromeda（候補選び）

### 2024年版
- 広告推薦の最初の段階であるリトリーバル向けの、Meta独自のMLシステム
- NVIDIA Grace Hopper Superchip と Meta の MTIA を活用し、モデル・システム・ハードウェアを協調設計
- Instagram・Facebook への展開で、リトリーバルの取りこぼしの少なさ（リコール） **+6%**、一部の層で広告品質 **+8%**
- Advantage+ の自動化や生成AIによるクリエイティブ作成で広告の候補数が増えることを前提に設計
- Meta for Business（2025-03-27）: リトリーバル用モデルの複雑さを1万倍にできる。Andromeda により広告品質が8%向上

### 2026年 次世代版（2026-10-28）
- LLMに着想を得た Mixture-of-Experts（MoE）を導入。広告ごとに専門の「エキスパート」モデルへ振り分ける
- 候補選びの段階で、順位付けに近い精度の判断をするようになった
- 本番で毎秒10億件超の広告を評価（2024年版の100倍のスループット）
- 2025年以降、Facebook のコンバージョン **+2.4%**
- Meta for Business（2026-10-28）: 2026年第3四半期に計算コストを増やさず複雑さを10倍に。Facebook のコンバージョン +1.37%、Instagram リール +0.24%。「広告主が作った広告・クリエイティブのバリエーション・商品のうち、より多くが各ユーザーの候補として検討される」

## GEM（順位付けの基盤モデル）

- LLMに着想を得た、数千GPUで学習する広告推薦の基盤モデル（2025-11-10 記事）
- 学習データは広告の中身と、広告・オーガニック両方でのユーザー行動。行動履歴などの「系列特徴」と、属性などの「非系列特徴」を扱う
- 直接配信を決めるのではなく、知識蒸留などで他のモデルに知識を渡す（教師と生徒の関係）
- 2025-11-10 記事: 元のランキングモデルより、同じデータ・計算量での性能向上効率が4倍。知識転移の効果は標準的な蒸留の2倍
- 2026-10-13 記事: 新しいアーキテクチャ「Kunlun」で以前の2.5倍のモデル複雑度。本番でユーザーの長い行動履歴を読む長さを2倍に
- 成果（2026-10-13 記事 / Meta for Business 2026-10-28）: 過去1年で、Meta の広告面・目的全体でコンバージョン **+18.9%**、クリック率 **+12%**。対象ユーザーで Facebook +5.8%、Instagram +4.1%、Meta外のコンバージョン +1.6%
- Meta for Business（2026-10-28）: コンバージョンが少ないキャンペーンも、GEM が他のクリックデータから学んだことを活用できる。GEM は Facebook・Instagram・リール・Meta外コンバージョン全体の基盤モデルになっている

## GenRecs（生成型推薦・トークン化）

- Generative Recommenders の略。LLM で広告の中身とユーザーの好みを同時に理解する方向の取り組み
- **GenRecs Tokenization**: 事前学習済みのマルチモーダルモデルが広告・商品・ページのテキストと画像を読み、埋め込みに変換。それを人々の反応から学んだ表現と組み合わせ、短い離散トークン列に量子化する。似たアイテムはトークンを共有する
- 実績の少ない「テール」の広告や新しい広告でも、似た広告の学習を引き継げる（コールドスタートの改善）
- 成果: GEM および Adaptive Ranking Model と組み合わせて、広告主のコンバージョン **+0.35%**
- Meta for Business（2026-10-28）: 2026年第3四半期に Facebook フィードの生成型リトリーバルへ GenRecs を拡大し、対象セグメントでコンバージョン約 +2%。GenRecs は「その人に理想的な広告のセマンティックID」を生成し、実在する広告と照合する形で Andromeda を補強する

## Lattice

- 論文「Meta Lattice: Model Space Redesign for Cost-Effective Industry-Scale Ads Recommendations」（arXiv:2512.09200、2025-12-09 投稿、KDD 2026 採録）
- 複数ドメイン・複数目的の学習を、モデルや目的を超えて広げる枠組み。ドメイン間の知識共有、データ統合、モデル統合、蒸留、システム最適化を組み合わせる
- 論文の報告: Meta での導入により、売上に関わる主要指標 +10%、ユーザー満足 +11.5%、コンバージョン率 +6%、計算容量 20% 削減
- Meta for Business（2025-03-27）: 目的・配信面ごとに最適化された多数の小さなモデルに代わるもの。広告品質が12%近く向上、広告コンバージョンが最大6%増加

## 運用への影響（解説・見解）

以下は公式の記述ではなく、日本語解説や X 上の実務者の見解です。

- SIGNALZ（2026-11-03）の整理:
  - Andromeda: 評価される広告が増える。選ばれるかは中身の勝負になる
  - GenRecs: 似た広告は同じものとして扱われやすい。訴求の違いが選択肢を増やす
  - GEM: 送ったコンバージョンイベントを起こしやすい人に届く。イベントの選び方が配信の質を決める
  - 公表値は「最大」「対象層」などの条件付きが多く、数字どうしを足したり比べたりできず、すべて Meta の自己申告
- @ad_cate2016（2026-11-25）: 軽い修正だけのクリエイティブは既存と類似と判断され、新しい配信機会を得にくい可能性がある。訴求や切り口を根本から変えるべき
- @hidek1_m のX記事（2026-11-30）: Meta の AI が進化するほど、クリエイティブとその先の LP の重要性が増している、という見解
- @Dutch_TIU のX記事（2026-12-05）: 店舗向けに「届く相手は広告の中身で決まる」とし、切り口・登場人物・形式を変えた広告を並べることを紹介

### 研究01との関係（読み方の注意）
- StefanBrain 研究では「勝ち広告のフックだけを差し替えた作り直し」の勝率が高い一方、Andromeda 時代の実務者は「軽い修正は似た広告とみなされる」と指摘しています。フック差し替えが「軽い修正」に当たるか、配信上どう扱われるかは、公式には確認できていません。自社データで確かめる項目です（skill-prep 参照）。

## 出典

- Meta Andromeda（2024-12-02）: https://engineering.fb.com/2024/12/02/production-engineering/meta-andromeda-advantage-automation-next-gen-personalized-ads-retrieval-engine/
- Meta Andromeda 次世代版（2026-10-28）: https://engineering.fb.com/2026/10/28/ml-applications/meta-andromeda-next-gen-ads-retrieval-gpu-co-design/
- GEM（2025-11-10）: https://engineering.fb.com/2025/11/10/ml-applications/metas-generative-ads-model-gem-the-central-brain-accelerating-ads-recommendation-ai-innovation/
- GEM スケーリング（2026-10-13）: https://engineering.fb.com/2026/10/13/ml-applications/generative-ads-model-gem-scaling-frontier-ads-ai/
- GenRecs Tokenization（2026-10-19）: https://engineering.fb.com/2026/10/19/ml-applications/genrecs-tokenization-transforming-ads-recommendation-at-meta-with-stable-model-vocabulary/
- Inside the Three New AI innovations in Ads Ranking（2026-10-28）: https://business.meta.com/news/three-new-ai-innovations-in-ads-ranking/
- 広告主のパフォーマンスを高める: Metaの広告ランキングにおけるAIイノベーション（2025-03-27）: https://business.meta.com/news/ai-innovation-in-metas-ads-ranking-driving-advertiser-performance/
- Meta Lattice 論文: https://arxiv.org/abs/2512.09200
- SIGNALZ（2026-11-03）: https://signalz.jp/news/meta-andromeda-gem-genrecs-explained
