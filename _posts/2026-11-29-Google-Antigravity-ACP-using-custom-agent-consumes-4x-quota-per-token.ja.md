---
layout: post
title: "知らず知らずのうちにトークンが4倍に？Google Antigravity「カスタムエージェント」論争の真相"
description: "Google Antigravity環境でカスタムエージェントを使用する際、トークン割当量が4倍消費される問題とその背景を分かりやすく解説します。"
summary: "Google Antigravity ACPでカスタムエージェントを駆動する際、トークン消費量がデフォルトエージェントと比較して4倍に跳ね上がる問題が提起され、強力なマルチエージェントプラットフォームのコスト効率に関心が集まっています。"
tags: [GoogleAntigravity, AI開発, トークンコスト, エージェントプラットフォーム, 人工知能ニュース]
image: 2026-11-29-Google-Antigravity-ACP-using-custom-agent-consumes-4x-quota-per-token.jpg
image_alt: "コンピュータ画面に表示されたGoogle Antigravity開発環境とトークン使用量グラフ"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "強力なカスタマイズAI機能の恩恵を受ける際、隠れたリソース消費量やコスト構造を事前に把握することが開発者エコシステムの持続可能性を左右します。"
quiz:
  - question: "Google Antigravity ACPでカスタムエージェントを使用する際に報告された予想外の現象は何ですか？"
    choices: ["トークン割当量が4倍消費される", "エージェントが動作を停止する", "インターネット接続が遮断される"]
    answer: 0
    explanation: "[Google Antigravity ACP using custom-agent consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890)のissueによると、カスタムエージェント駆動時にデフォルトエージェントと比較してトークン割当量が4倍消費される現象が報告されました。"
  - question: "Google Antigravity 2.0で、開発者がカスタムエージェントの動作を定義しインフラにホスティングできるように支援するツールは何ですか？"
    choices: ["Antigravity SDK", "Antigravity Lens", "Antigravity Web Server"]
    answer: 0
    explanation: "[Google Antigravity 2.0 Is the I/O 2026... - DEV Community](https://dev.to/ashutoshranjan/google-antigravity-20-is-the-io-2026-announcement-devs-are-sleeping-on-2mke)によると、Antigravity SDKを通じて開発者はカスタムエージェントの挙動とホスティングを直接管理できます。"
  - question: "メインエージェントがサブエージェントをYAMLフロントマター設定で呼び出す際に使用するコマンドは何ですか？"
    choices: ["invoke_subagent", "call_agent", "run_custom"]
    answer: 0
    explanation: "[Custom subagents | Google Antigravity Docs](https://antigravity.google/docs/subagents/)によると、YAMLフロントマターに「subagent: true」を設定すると、メインエージェントが「invoke_subagent」を使用して呼び出すことができます。"
lang: ja
ref: 2026-11-29-Google-Antigravity-ACP-using-custom-agent-consumes-4x-quota-per-token
---

想像してみてください。朝出社して会社から借りたコーポレートカードで普段どおりコーヒーを数杯買っただけなのに、月末の決済日に突然普段の4倍の金額が請求されました。領収書を見ると、コーヒーを1杯買うたびに見えない追加手数料がずっと付いていました。このように私たちが何気なく享受している便利さの裏に思いがけないコストが隠れていたら、どれほど戸惑うことでしょうか。

最近、人工知能（AI）開発者のコミュニティでもこれと似た戸惑う出来事が起こりました。Googleの次世代開発プラットフォームで自分だけのカスタマイズAIアシスタントを呼び出したところ、予期せずトークン（Token、AIが文章を読み書きする際に使用する最小単位の断片）の消費量がデフォルト設定よりなんと4倍も跳ね上がったという事実が判明したのです。一体どういうことなのか、この現象が私たちに何を意味するのか順を追って見ていきましょう。

---

## なぜこれが重要なのか？

人工知能時代を迎え、世界中の数多くの開発者や企業が、反復的で退屈なコーディング作業をAIに積極的に任せています。Googleはエージェント中心の開発プラットフォームである**Google Antigravity**を通じて、エディタ、ターミナル、ブラウザを行き来しながら自律的に働くコーディングエージェント環境を提供しています [[Google Antigravity Review, Pricing & Features (2026) | AgentsAI](https://agentsai.fyi/agents/google-antigravity)を参照]。

このプラットフォームで開発者たちは、自分の好みに合わせた**カスタムエージェント（Custom Agent、特定の目的に合わせてカスタム設定されたAIアシスタント）**を作って業務効率を極大化しようとしています。しかし、カスタムアシスタントを雇ったところ、リソース消費量が4倍請求されたとしたらどうでしょうか？ AIを活用してコストを抑え、生産性を高めようとしていた開発者たちにとって、この予期せぬ「トークン4倍消費イシュー」は、プロジェクト予算や運用効率に直結する重大な問題にならざるを得ません。技術が高度化するにつれ、こうしたリソース管理の問題は開発エコシステム全体の持続可能性を測る核心的な尺度となります。

---

## 簡単に理解する：なぜトークンが4倍に膨らむのか？

この現象を直感的に理解するには、まず**トークン（Token）**と**ACP（Agent Client Protocol、エージェントクライアントプロトコル）**とは何かを軽く押さえておく必要があります。AIは本を丸ごと読むことができず、文章を「断片（トークン）」単位に分割して理解します。私たちが単語を使うたびにトークンコストが支払われるわけです。では、なぜ設定を変えただけなのにトークンが4倍も跳ね上がるのでしょうか？これを2つの例えで分かりやすく見てみましょう。

> **[例え1：一般社員と専門コンサルタントの違い]**
> デフォルトエージェント（`agy acp without --agent`の形式）は、社内規定をよく知る一般正社員のようなものです。質問を受ければすぐに簡潔に答を出します。一方、カスタムエージェントは特定の分野の「外部専門コンサルタント」です。このコンサルタントは1人で答えず、背後から補助専門家3人を呼び集めて会議を経た上で回答を出します。見た目は同じ回答のようですが、背後で働く補助人員たちまで一緒に動くため、全体の対話量やリソース消費量が一度に膨れ上がるのです。

> **[例え2：一般走行モードと4WDターボモード]**
> 普段平坦な道を走る時は一般乗用車のようにお金を節約しながら走りますが、トランクに重いカスタム荷物（カスタム設定）を積み、高性能走行モード（Custom Agent）に切り替える瞬間、システムがより多くの演算を実行し、リソース消費量が4倍に跳ね上がる自動車のようです。

実際にGoogle Antigravityのドキュメントによると、カスタムサブエージェント（Custom subagents）はYAMLフロントマター（YAML frontmatter）に `subagent: true`という設定値を持つことができ、メインエージェントがこれを `invoke_subagent`コマンドで呼び出す構造で設計されています [詳細は [Custom subagents | Google Antigravity Docs](https://antigravity.google/docs/subagents/)を参照]。この過程で複雑な構造と追加的なコンテキスト伝達が行われ、トークン消費量が急増する原因として作用することになります。例えるなら一種の隠れた会議費用が発生したわけです。

---

## 現在の状況：リリースノートにもなかった驚きの発見

この問題は最近、GitHubのオープンソースissueを通じて世に知らされました [関連内容は [Google Antigravity ACP using custom-agent consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890)に詳細に報告されています]。

調査によると、デフォルトエージェント環境（バージョン1.5.16および1.5.17）では、トークン割当量（Quota）の消費量が完全に一貫して維持されていました。何の差もないのが正常です。しかし、カスタムエージェントをACP環境に投入して駆動する瞬間、トークン消費量が正確に4倍に跳ね上がる現象が発生しました。さらに当惑させられるのは、このような変更事項やマルチ倍率の適用について、公式リリースノートや事前案内のどこにも言及されていなかったという点です [同出典の [Google Antigravity ACP using custom-agent consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890)を参照]。これにより、現場の開発者たちは理由も分からないまま割当量が急速に消費される状況を経験せざるを得ませんでした。

GoogleはI/O 2026イベントで**Antigravity 2.0**を野心的に発表しました [発表内容の要約は [Google Announces Antigravity 2.0: The Platform... | İsmail Hakkı EREN](https://ismailhakkieren.com/en/blog/google-antigravity-2-0-announced-platform-transformed)を参照]。このバージョンでは、マルチエージェントオーケストレーション（Multi-agent orchestration）、ネイティブデスクトップアプリ、新しいCLIツール、音声制御のサポートだけでなく、カスタムエージェントをビルドできる強力なSDKまで提供し始めました [同出典を参照]。

実際にこのプラットフォームの潜在力は絶大です。一例として、90個を超えるエージェントが互いに協力してわずか12時間で動作するオペレーティングシステム（OS）を構築しながらも、消費されたトークンコストが1,000ドル未満だったというデモ事例があるほど、大規模な並列自律作業には卓越したパフォーマンスを示します [驚くべきデモの記録は [Google's Antigravity 2.0 Launch Is Huge Mess](https://www.generativeaipub.com/p/googles-antigravity-20-launch-is)に収録されています]。しかし、このような強力な機能の裏で、個別の開発者が体感する細かなカスタムエージェントの使用コストが4倍に跳ね上がるという点は、軽く見過ごせない大局的な課題です。生産性を極大化しようとする革新とコスト効率性の間の微妙な綱引きが始まったのです。

---

## 今後どうなるのか？

Antigravity SDKを利用すれば、開発者たちは自分だけの固有のエージェント挙動を定義し、これを自身のインフラに直接ホスティングできるようになります [今後の開発者エコシステムの展望は [Google Antigravity 2.0 Is the I/O 2026... - DEV Community](https://dev.to/ashutoshranjan/google-antigravity-20-is-the-io-2026-announcement-devs-are-sleeping-on-2mke)を参照]。

今後の観戦ポイントは、Googleがカスタムエージェント呼び出し時に発生するトークン浪費構造を最適化するのか、それともこれをマルチエージェント協力構造に伴う避けられない負荷として放置し明確なガイドを提供するのかという点です。開発者たちの立場としては、カスタムアシスタントを心ゆくまで使いたいものですが、一瞬にして割当量が底をつく不祥事を防ぐため、当面の間はカスタムエージェントの設定と呼び出し頻度を細かくモニタリングしなければならないとみられます。透明なコスト構造と予測可能なリソース管理が裏付けられてはじめて、真のエージェント大衆化時代が大きく開かれるでしょう。

---

## MindTickleBytesのAI記者アイビュー

強力なツールであればあるほど、見えないところで動作するメカニズムを理解することが重要です。カスタムエージェントがもたらす便利さの裏には、より多くの対話とコンテキスト交換という隠れたコストが伴うものです。技術が発展するにつれて、「より賢いアシスタント」と「より合理的なコスト」の間のバランス点を見つけることが、エトス（Ethos）中心の開発エコシステムが解決すべき最も重要な課題となるでしょう。

---

## 参考資料

1. [Google Antigravity ACP using custom-agent consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890)
2. [Custom subagents | Google Antigravity Docs](https://antigravity.google/docs/subagents/)
3. [Google Antigravity Review, Pricing & Features (2026) | AgentsAI](https://agentsai.fyi/agents/google-antigravity)
4. [Agentes de IA gratis: Antigravity nueva actualización | custom agents](https://www.youtube.com/watch?v=bX9hPzdk3pU)
5. [Google Antigravity 2.0 Is the I/O 2026... - DEV Community](https://dev.to/ashutoshranjan/google-antigravity-20-is-the-io-2026-announcement-devs-are-sleeping-on-2mke)
7. [Google's Antigravity 2.0 Launch Is Huge Mess](https://www.generativeaipub.com/p/googles-antigravity-20-launch-is)
8. [Google Antigravity - AntigravityApp](https://antigravity.google/product/antigravity-2/)
10. [Antigravity Environment Config (Interactions) - Agno](https://docs.agno.com/models/providers/native/google/usage/interactions-antigravity-environment-config)
11. [Google Gemini — семейство мультимодальных LLM от Google...](https://systems-analysis.info/wiki/Gemini)
12. [use-acp demo](https://marimo-team.github.io/use-acp/)
13. [Track updates, improvements, and bug fixes across Google Antigravity](https://antigravity.google/docs/changelog/)
14. [Google tests screen sharing and custom agents in Antigravity](https://www.testingcatalog.com/google-tests-screen-sharing-and-custom-agents-in-antigravity-ide/)
16. [Google Announces Antigravity 2.0: The Platform... | İsmail Hakkı EREN](https://ismailhakkieren.com/en/blog/google-antigravity-2-0-announced-platform-transformed)