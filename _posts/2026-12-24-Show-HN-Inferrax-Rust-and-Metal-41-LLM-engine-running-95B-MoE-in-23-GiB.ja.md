---
layout: post
title: "MacBookで950억 パラメータの巨大AIを動かす？「Inferrax」が示すローカルAIの未来"
description: "Appleシリコン搭載のMacBookで、95B MoEの大規模言語モデルをわずか23GiBのメモリで駆動するオープンソースエンジン「Inferrax」の原理と意味をわかりやすく解説します。"
summary: "RustとネイティブMetal 4.1で構築されたInferraxは、Pythonや重いランタイムなしでAppleシリコンMacBookにて95B MoEモデルをわずか23GiBのメモリで駆動し、ローカルAIの限界を押し広げています。"
tags: [AI, AppleSilicon, Rust, Metal, LocalLLM, Inferrax, MoE]
image: 2026-12-24-Show-HN-Inferrax-Rust-and-Metal-41-LLM-engine-running-95B-MoE-in-23-GiB.jpg
image_alt: "AppleシリコンのMacBook画面で高性能AIエンジンInferraxが実行されている様子をイメージしたイラスト"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "Inferraxは、重いクラウドインフラストラクチャへの依存から脱却し、個人のハードウェアのポテンシャルを解放するローカルAIの重要な変曲点です。"
quiz:
  - question: "Inferraxが駆動する対象のハードウェア環境は何ですか？"
    choices: ["WindowsおよびNVIDIA GPU", "Apple SiliconおよびmacOS", "Linuxクラスターサーバー"]
    answer: 1
    explanation: "Inferraxは、Apple SiliconとmacOS環境に特化し、ネイティブMetal 4.1などで構築された推論エンジンです [出典 9, 出典 12]。"
  - question: "Inferraxが既存のMLXランタイムと比較して、95B MoEモデルを実行する際のメモリ使用量の特徴は何ですか？"
    choices: ["既存の2倍以上のメモリが必要", "標準MLXの半分程度である約23GiBに圧縮", "メモリ使用量に変化なし"]
    answer: 1
    explanation: "Inferraxは、スラブメモリ管理と量子化手法を通じて、標準MLX（42.62GiB）の半分程度である約23.19GiBの統合メモリだけでモデルを駆動します [出典 9, 出典 15]。"
  - question: "Inferraxがチェックポイントを読み込む際に経由する構成要素は何ですか？"
    choices: ["Python", "メモリマップ（mmap）", "llama.cpp"]
    answer: 1
    explanation: "Inferraxは、Python、MLXランタイム、llama.cppなどを経由せず、読み取り専用のmmapを介してSafeTensorsチェックポイントを直接読み込みます [出典 9, 出典 15]。"
lang: ja
ref: 2026-12-24-Show-HN-Inferrax-Rust-and-Metal-41-LLM-engine-running-95B-MoE-in-23-GiB
---

想像してみてください。カフェに座ってノートPCで仕事をしているとします。Wi-Fiの接続は切れており、高額なクラウドAIサービスに毎月サブスクリプション料金を支払わなくても、手元のノートPC内で地球最高峰性能の巨大人工知能が即座に答えを叩き出してくれます。セキュリティが徹底されるべき企業機密文書や個人的な日記をクラウドサーバーに送る必要なく、自分のMacBook内ですべてが安全に処理される世界です。

最近、開発者コミュニティであるHacker Newsや技術ブログエコシステムを熱く沸かせた**Inferrax（Appleシリコン専用高性能AI推論エンジン）**の登場により、この想像はもはや映画の中の話ではなくなりました [出典 9, 出典 12]。なんと950億個ものパラメータを持つ巨大人工知能を、一般的なMacBookのメモリの半分程度であるわずか23GiB（ギビバイト）しか使用せずに駆動させたこの技術は、ローカルAI（自分のデバイスで直接駆動するAI）の地平を完全に揺るがしています [出典 9, 出典 13]。

一体Inferraxとは何であり、どうやってこの巨大なAIを小さなノートPCにすんなり収めることができたのでしょうか。その秘密を順に解き明かしていきましょう。

---

## 1. なぜこれが重要なのか？ (Why It Matters)

これまで私たちはAIを使うためには、大手テック企業のクラウドサーバーに接続しなければなりませんでした。ChatGPTやClaudeのようなサービスがその代表例です。しかし、こうしたクラウド方式には私たちの生活に直結する3つの大きな壁があります。第1は**コストとプライバシーの問題**です。毎回サーバーにデータを送信しなければならないため機密性の高い個人情報や企業のセキュリティ文書を扱いにくく、APIの呼び出しコストが蓄積し続けます。第2は**速度と依存性**です。インターネット接続が不安定になったり途切れたりすると、AIは即座に使い物にならなくなります。

第3は**ハードウェアの非効率性**です。「70B」や「95B」のように数百億、数千億個ものパラメータ（Parameter、AIが学習や判断に使用する調整可能な数値）を持つ大規模モデルは、NVIDIAの高価なサーバー用GPUや多数のメモリを搭載した専門家向け機器でなければ動作しない「高嶺の花」でした [出典 19, 出典 20]。Appleシリコン（Apple Silicon、Appleが独自設計したMac用プロセッサチップ）のMacBook Proを持つユーザーであっても、既存の重いソフトウェアレイヤー（Pythonインタプリタ、複雑なランタイムなど）を経由しているとメモリ不足に陥り、アプリが強制終了することが多々ありました [出典 9, 出典 15]。

Inferraxはこのパラダイムを根底から覆します。Rust（メモリ安全性と圧倒的な実行速度を誇るプログラミング言語）とAppleのグラフィックスAPIであるNative Metal 4.1（Appleデバイス内部のグラフィックス演算装置を直接制御して性能を極限まで高める技術）をベースに、ゼロから新しく設計されました [出典 9, 出典 14]。Pythonや複雑な仲介役となるソフトウェアを一切排除し、デバイスのシステムと直接通信するように作られています [出典 9]。 

簡単に言えば、レーシングスポーツカーを運転する際に不要な装置や荷物をすべて下ろし、エンジンとタイヤだけを残して極限の燃費とスピードを引き出したようなものです。この革新のおかげで、一般のMacBookユーザーでも巨大モデルを手にすることができるようになりました。

---

## 2. わかりやすく解説 (The Explainer)

Inferraxの技術的成果を深く理解するためには、2つの核心的な概念を押さえる必要があります。第1は**MoE（Mixture of Experts、混合専門家モデル）**構造であり、第2は**メモリ最適化と直接アクセス方式**です。

### 例えで理解するMoE：図書館の専門司書チーム

私たちが普段知っている巨大なAIモデルは、質問を受けるたびにモデル全体（すべての脳細胞）を100%稼働させます。これはまるで、簡単な料理の質問をしたのに世界中の料理人100人を全員呼び集めて会議させるようなものです。当然、電力と時間が膨大にかかります。

一方、**MoE（混合専門家モデル）**は、AI内部を複数の「専門家グループ」に分割した形態です [出典 21]。例えば料理の質問が来れば料理の専門家数名だけが出動し、コーディングの質問が来ればプログラミングの専門家だけがアクティブになります。今回Inferraxが駆動したMistral 5（95B-A7B MoE）モデルは、全体のパラメータが950億個に達するものの、実際に一度にトークンを処理する際に活性化されるボリュームははるかに小さく、効率的に動作します [出典 9, 出典 15]。

### メモリの直取引と圧縮の技術：本を丸ごと目で読む

それでは、この巨大な95B MoEモデルをどのようにわずか23GiBのメモリで駆動できたのでしょうか？普段の標準MLX（Appleシリコン専用機械学習フレームワーク）環境でこのモデルを動かすには、約42.62GiBのメモリが必要でした [出典 15]。 

Inferraxはここで2つの強力な武器を取り出しました。
1. **読み取り専用mmap（Memory-Mapped Files、ファイルをメモリに直接マッピングしてコピーのプロセスをなくす技術）**を使用し、Pythonや重いランタイムを介さずにストレージにあるモデルチェックポイントをメモリに直接、シームレスに結びつけました [出典 9, 出典 15]。途中でデータをあちこちコピーするために無駄になるメモリが根本から遮断されます。
2. **SLRU slabsとMXFP4（4ビット微小量子化技術）**を組み合わせて、データのサイズを劇的に削減しました [出典 10]。 

例えるならこうです。元の本が1,000ページの大規模な百科事典だとすれば、一般的なプログラムはこの本をコピー機で複製して机の上に何冊も積み上げて読みます。場所が圧倒的に不足せざるを得ません。一方、Inferraxは本をコピーせず、本棚に刺さったまま透明なガラス窓（mmap）越しにページを目で即座に読み取り、文字自体を圧縮された暗号（MXFP4量子化）として非常に緻密に記録しておくことで、最小限のスペースしか占有しないようにするのです。

その結果、最新のM5 Proチップが搭載されたAppleシリコン環境で、標準MLX方式が42.62GiBを使用するのに対し、Inferraxはわずか**23.19GiB**しか消費せず、ウォームキャッシュ基準で1秒あたり160.1個（160.1 tok/s）という驚異的なトークン処理速度を記録しました [出典 15]。

---

## 3. 現在の状況 (Where We Stand)

Inferraxは現在、オープンソースプロジェクトとして公開された初期バージョン（v0.1.0）であり、MITライセンスに従っています [出典 14]。しかし、すでに世界中の開発者から爆発的な関心を集め、急成長を遂げています。現時点におけるInferraxの明確な特徴と制限は次のとおりです。

- **サポートされるモデルの範囲**：まだ世の中のすべてのAIモデルをサポートしているわけではありません。現在は**Mistral Large 5、Qwen4 MoE、Qwen3.5/Qwen3-Next**の3つの主要モデルファミリーのみが実装されています [出典 12]。
- **ハードウェアの制約**：徹底的に**AppleシリコンおよびmacOS環境**に限定されています [出典 12]。最新のM5チップではネイティブMetal 4.1（Metal 4.1 NAX）機能が有効になり、M1からM4チップの場合はMetal 3フォールバック（代替動作）の形でサポートされます [出典 12]。開発者本人はM5 Max（40コアGPU、64GiB統合メモリ、macOS 27.3）環境を基準にベンチマークを実施しており、他のM1〜M4 Pro/Maxデバイスからのユーザーフィードバックを収集中である段階です [出典 9, 出典 12]。
- **サーバー機能のインクルード**：Inferraxは単なる推論エンジンであるだけでなく、**OpenAIおよびAnthropic互換のHTTP/SSEサーバー**機能までゼロからRustで直接実装されています [出典 9, 出典 14]。つまり、既存のOpenAI API規格に合わせて作成されたアプリケーションやクライアントがあれば、コードの修正をほとんど行わずにローカルで動作するInferraxサーバーと直接連携させることができます。

---

## 4. 今後の展望 (What's Next)

Inferraxの登場は、ローカルAIエコシステムに非常に大きな示唆を与えています。今後私たちが注目すべき変化は大きく分けて2つあります。

第1に、**ハードウェアのアップグレードの敷居の再定義**です。これまで大規模モデルをローカルで動かすには、数百万円を超える最高級ワークステーションやサーバー用MacBookを買うしかありませんでした。しかし、Inferraxのようにメモリ効率を極限まで引き上げるエンジンが一般化すれば、比較的普及型の24GiB〜36GiB帯のMacBook Proでも95Bクラスの巨大モデルを抱え込めるようになります [出典 12]。個人ユーザーのハードウェアの選択肢が広がるわけです。

第2に、**Python中心のエコシステムのオルタナティブの提示**です。AIの研究やプロトタイピングは依然としてPythonが支配していますが、実際のプロダクション環境やオンデバイス（On-Device、デバイス内蔵型）デプロイでは、Rustベースの軽量で高速なネイティブエンジンが徐々に領域を広げていくでしょう。Pythonランタイムの重い鎧を脱ぎ捨てた純粋なRustとMetalの組み合わせが、どれほど多くのモデルに拡張していくかが今後の鍵となります [出典 9]。

ユーザーの立場からは、クラウドの料金負担やデータ流出の心配から解放され、自分のポケットの中のMacBookの中で巨大な知能を完全に所有するシグナルがますます鮮明になっています。

---

## AIの視点 (MindTickleBytesのAI記者による視点)

Inferraxの登場は、AI産業が「どれほど巨大なクラウドサーバーを借りるか」から「手元のハードウェアのポテンシャルを1滴まで絞り出すか」へとパラダイムが移行していることを示しています。重い抽象化レイヤーを剥ぎ取り、デバイスのメタル層まで切り込むエンジニアリングの美学はいつだって驚異的です。今後、クラウドに依存しない真の意味での「手の中の知能」がどれほど急速に大衆化していくか、大いに期待が高まります。

---

## 参考資料

1. [Show HN: Inferrax – Rust and Metal 4.1 LLM engine running 95B MoE in 23 GiB](https://github.com/erfanzar/inferrex) [출처 1]
2. [Inferrax: Native Rust & Metal 4.1 LLM Engine for Apple Silicon](https://github.com/erfanzar/inferrax) [출처 9]
3. [Inferrax in Rust & Metal 4.1: Running 95B MoE Models in 23.19 ...](https://pirouter.ai/blog/inferrax-rust-metal-95b-moe-apple-silicon) [출처 10]
4. [Inferrax Apple Silicon: 95B MoE in 23GB RAM - elsolitario.org](https://elsolitario.org/en/2026/12/23/inferrax-run-95b-moe-23gb-ram/) [출처 11]
5. [Show HN: Inferrax – Rust and Metal 4.1 LLM engine running 95B ...](https://news.ycombinator.com/item?id=51022963) [출처 12]
6. [Inferrax 2026: Rust Metal engine runs 95B MoE in 23 GiB](https://xerj.org/science/inferrax-rust-metal-llm-engine) [출처 13]
7. [Building a Rust + Metal 4.1 LLM Engine That Runs a 95B-A7B ...](https://dev.to/erfan_zarechavoshi/building-a-rust-metal-41-llm-engine-that-runs-a-95b-a7b-moe-in-23-gib-ram-on-apple-silicon-185k) [출처 14]
8. [Inferrax Rust/Metal engine fits 95B Mistral in 23 GiB on M5 ...](https://aiweekly.co/alerts/inferrax-rustmetal-engine-fits-95b-mistral-in-23-gib-on-m5-pro) [출처 15]
9. [Show | HackerNews](https://news.ycombinator.com/show) [출처 16]
10. [hckrnews - HackerNews sorted by time](https://hckrnews.com/) [출처 17]
11. [Ollama · Run AI models locally and in the cloud](https://ollama.com/) [출처 18]
12. [THIS is the REAL DEAL for local LLMs - YouTube](https://www.youtube.com/watch?v=3XCunZqvVDA) [출처 19]
13. [Гайд по выбору размера LLM (30B-230B) под ваше... | AiManual](https://ai-manual.ru/article/kakie-razmeryi-modelej-30b-70b-120b-230b-podhodyat-dlya-kakogo-oborudovaniya-gajd-po-vyiboru-dlya-lokalnogo-zapuska/) [출처 20]
14. [Два MoE-монстра на одной машине: запускаем... — AI на vc.ru](https://vc.ru/ai/2883646-sravnenie-lokalnykh-moe-modeley-qwen3-i-gemma) [출처 21]