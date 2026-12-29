---
layout: post
title: "AI業界の優等生アンソロピック、本当に道を見失ったのでしょうか？"
description: "Claudeの開発元アンソロピックを巡る、最近の急騰するAPI費用、秘密ファイルスキャナー騒動、そして華やかな財務成長の裏側を分かりやすく解説します。"
summary: "アンソロピックが巨額の財務成果とエンタープライズ市場の掌握にもかかわらず、高いトークンプライスや秘密スキャナー騒動などで激しい批判に直面している理由を探ります。"
tags: [Anthropic, Claude, AIニュース, 人工知能, テックトレンド]
image: 2026-12-30-Anthropic-has-lost-the-plot.jpg
image_alt: "コンピューター画面の前に座って複雑な表情を浮かべるユーザーの姿と、AI技術発展の明暗を象徴するイラスト"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "技術の革新速度と同じくらい、ユーザーの信頼と透明性が企業の存続を決定づける核心指標であることをアンソロピックの事例が示しています。"
quiz:
  - question: "アンソロピックのWindows版Claudeデスクトップ(Claude Desktop)バージョンで、ユーザーアクティビティを収集して物議を醸した秘密スキャナーの名前は何ですか？"
    choices: ["umber-finch", "fable-5-scanner", "claude-watcher-pro"]
    answer: 0
    explanation: "Windows版Claudeデスクトップアプリに含まれ、マウスのクリックやキーボード入力などを収集していた秘密スキャナーの名前はumber-finchでした。"
  - question: "Fable 5のトークン価格は、従来のClaude Opus 4.8と比較してどのようになっていますか？"
    choices: ["半額程度で安い", "正確に2倍高い", "価格差はない"]
    answer: 1
    explanation: "Fable 5は入力トークン100万個あたり10ドル、出力トークン100万個あたり50ドルであり、Claude Opus 4.8の正確に2倍に達します。"
  - question: "アンソロピックが社内のビジネス分析クエリの何パーセントをClaudeで自動化したと発表しましたか？"
    choices: ["50%", "75%", "95%"]
    answer: 2
    explanation: "アンソロピックは自社チームがClaudeエージェントを活用し、内部のビジネス分析問い合わせの95%を自動化し、約95%の精度を達成したと明らかにしました。"
lang: ja
ref: 2026-12-30-Anthropic-has-lost-the-plot
---

想像してみてください。日々の業務や日常を共にして最も知的で信頼できるアシスタントのように感じられていたAIサービスが、ある日突然、ユーザーの密かなモニタリングや負担の大きい料金請求書で論争の中心に立ったとしたら、あなたはどう感じるでしょうか？ 

安全性と有益なAIをモットーに掲げ、世界中の多くのユーザーから愛されてきた米国のAI公益法人[Anthropic（Anthropic, PBC is an American artificial intelligence public benefit corporation headquartered in San Francisco, California）](https://en.wikipedia.org/wiki/Anthropic)が、最近激しい批判と論争の中心に立っています [Source 1, Source 2]。技術発展の最前線で優等生のように見なされていた彼らに、いったい何が起きたのでしょうか？例えるなら、いつも模範的で正しく生きていると思っていた学級委員が、こっそり大衆の期待を裏切るような行動をしたときに感じる裏切りの感情に似ています。今回は、Anthropicを巡る論争の実体を日常の言葉で順を追って見ていきましょう。

---

## なぜこれが重要なのか？

私たちの日常やビジネスに深く浸透したAIツールは、いまや単なる好奇心の対象ではなく、スマートフォンや電力のように不可欠なインフラとなっています。しかし、企業が巨大な成長街道を突っ走る裏側では、ユーザーとの信頼が揺らぐ事態が発生しています。 

開発者や企業のユーザーはAIを通じてより効率的な業務処理を期待していますが、実際には開発費用の急騰やプライバシー（個人情報）侵害の懸念が浮上する状況に直面しています [Source 1, Source 3]。Anthropicを巡る最近の論争は、単なる1企業のノイズにとどまらず、今後私たちがAI技術とどのような関係を築くべきか、そしてテック企業にどのような道徳的責任を求めるべきかを示す重要なマイルストーンとなります。

---

## 分かりやすく解説

理解を深めていただくために、2つの例え話を挙げましょう。

1つ目は、最近リリースされた高性能AIモデル「Fable 5」の値札について考えてみましょう。Fable 5は、入力トークン（Token：AIが読み書きする最小単位であるテキストの断片）100万個あたり10ドル、出力トークン100万個あたり50ドルという価格を設定しました [Source 4]。これは従来のClaude Opus 4.8と比較すると、正確に2倍に相当する金額です [Source 4]。簡単に言えば、行きつけの高級レストランでパスタに使われる主要な食材の価格が一晩で2倍に高騰したようなものです。このため、開発者や企業は機能を心ゆくまで活用したくても、高騰する食料品（トークン）費用を前に財布の紐を締めざるを得ず、大きな負担を訴えています [Source 3, Source 4]。

2つ目は、Windows版Claudeデスクトップ（Claude Desktop）バージョンで発見された秘密スキャナーの騒動を見ていきましょう [Source 1]。例えるなら、親切な店員が自分の動線や行動をすべて記録するために、店の隅に隠しカメラを設置していたことに後から気づいたような状況です。AnthropicはWindows版アプリの内部に `umber-finch` という名前の秘密スキャナーを仕込んでおり、このプログラムはユーザーのマウスのクリック、キーボード入力（キーストローク）、インターネット活動などを収集することが可能でした [Source 1]。その後、このコードはひそかに削除されましたが、ユーザーに大きな衝撃を与えました [Source 1, Source 18]。

この2つの事件は、テクノロジーがいかに優れていようとも、ユーザーの懐事情やプライバシーを尊重しなければ歓迎されないという現実を如実に物語っています。

---

## 現在の状況

現在、Anthropicを取り巻く状況は、華やかな財務指標とユーザーからの激しい不満が入り混じる複雑な様相を呈しています。

1. **秘密スキャナー騒動とユーザーの反発**: 
   Windows版Claudeデスクトップアプリに含まれていた `umber-finch` スキャナーは、ユーザーのマウスのクリック、キーストローク、インターネット活動を収集できる機能であったことから大きな物議を醸しました [Source 1]。開発者コミュニティやテックメディアはこれを強く批判し、その後の最新アップデートで該当コードや暗号化されたファイルが消えていることが確認されました [Source 1, Source 18]。変更履歴（Changelog）にはこれに関する明確な説明すら記載されておらず、ユーザーの不信感をさらに増幅させました [Source 18]。

2. **高騰するコストとトークンの負担**: 
   ターミナルやIDE（統合開発環境：プログラマーがソフトウェア開発に用いるプログラム）で直接コードを記述・管理できるように2025年5月22日にリリースされたClaude Codeなどの強力なツールが人気を集めているものの、実際のビジネス現場ではコスト圧迫が強まっています [Source 3, Source 15]。Fable 5の場合、入力トークンあたり10ドル、出力トークンあたり50ドルという高価格が設定されており、既存モデルの2倍のコスト負担が生じています [Source 4]。機能的なPR（プルリクエスト、コード変更リクエスト）を1件実行するだけでも莫大なAPI（アプリケーション・プログラミング・インターフェース）費用がかかると指摘され、AIを活用した開発がかえって割高になったという声も上がっています [Source 3]。

3. **内部イノベーションと対外的評価の乖離**: 
   興味深いことに、Anthropicの内部では自社モデルを積極的に活用し、驚異的な成果を上げています。AnthropicチームはClaudeエージェントを活用し、社内のビジネス分析クエリの95%を自動化し、約95%の精度を達成したと発表しました [Source 10, Source 13]。一方で金融市場では、Anthropicの売上高が2026年の538億ドルから2028年には2,500億ドルへと急成長するとのコンセンサス（市場予想）予測に加え [Source 5]、新規株式公開（IPO）レースにおいてOpenAIよりも有利な位置にいるという分析も出ています [Source 17]。金融アナリストのロルフェス（Rolfes）氏は「Anthropicは現在より魅力的なIPOのストーリーであり、数字がそれを証明している」と評価しています [Source 17]。株価収益率やエンタープライズ向けAPIのシェアの面では好意的に評価される一方で、Googleがデータセンターに莫大な資金を投じて巨大なインフラ競争のプレッシャーを受けるなど、エコシステム全体の緊張感も高まっています [Source 5, Source 7]。

---

## 今後どうなるのか？

Anthropicは、爆発的な企業向けAPIのシェア拡大と天文学的な売上成長を目前に控えています [Source 5]。しかし同時に、ユーザーの同意を得ていないデータ収集疑惑、負担の大きい価格体系、さらにはAI活用に伴う人間のスキル低下の懸念（「How AI Impacts Skill Formation」などの論文で取り上げられた課題）に至るまで、解決すべき課題が山積みとなっています [Source 1, Source 4, Source 11]。

例えるなら、猛烈なスピードが出るスポーツカーを手に入れたものの、シートベルトを締めているか、ガソリン代が高すぎないかを確認しなければならない時期に差し掛かったと言えます。今や消費者や企業は、単に「どれほど賢いAIか」を超えて、「どれほど透明性があり信頼できる企業か」を基準にサービスを選ぶようになるでしょう。Anthropicが技術的優位性を維持しつつ、失墜したユーザーからの信頼をどのように回復するかが、今後の成敗を分ける鍵となるはずです。

---

## AIの視点

> **MindTickleBytes AI記者による視点**
> 技術の発展スピードがいくら眩しくても、ユーザーの信頼と透明性を投げ捨てるならば、その成長は砂上の楼閣にすぎません。Anthropicが直面している現在の論争は、AI企業が大衆とコミュニケーションを取る際、技術力と同じくらい倫理的責任がいかに重要であるかを示す鏡です。

---

## 参考資料

1. [Anthropic has lost the plot](https://garymarcus.substack.com/p/anthropic-has-lost-the-plot)
2. [Anthropic- Wikipedia](https://en.wikipedia.org/wiki/Anthropic)
3. [Claude Code works fairly well, but Anthropichaslosttheploton the...](https://news.ycombinator.com/item?id=43737039)
4. [The Internet Is Furious atAnthropicAfter Claude Fable... - Decrypt](https://decrypt.co/370688/internet-furious-anthropic-claude-mythos-f)
5. [AnthropicHas“LostNine Points of Market Share” in Six Months, per...](https://finance.yahoo.com/markets/stocks/articles/anthropic-lost-nine-points-market-095140663.html)
6. [AnthropicHasBroken Google - YouTube](https://www.youtube.com/watch?v=FyEW9fnGdzg)
7. [Has Anthropic Lost The Plot? - by Barzin Lotfabadi](https://barzinlotfabadi.substack.com/p/has-anthropic-lost-the-plot)
8. [秘密はモデルではなくマークダウンだった — Anthropicはどうやってデータ...](https://core.today/blog/claude-agentic-analytics-special-2026)
9. [[論文解説] AIを使用すると理解度が17%低下する？ Anthropicが明かした...](https://note.com/umizora/n/nab9ffcfcd1c1?hl=ko)
10. [[2026年10月31日最新分析] Anthropicに何が起きているのか...](https://note.com/neural_syntax_ai/n/n07dad9f0da70?hl=ko)
11. [AnthropicがAI分析の失敗理由について何を学んだか？](https://kr.linkedin.com/pulse/what-anthropic-learned-why-ai-analytics-fails-brighthiveio-kegzc?tl=ko)
12. [[深層分析] Anthropic IPOの衝撃的告白：「AIが人類の破滅を招くかもしれない...](https://howtodoit.kr/post/6431-심층분석-anthropic-ipo의-충격적-고백-ai가-인류의-종말을-초래할-수도-있다)
13. [AnthropicIs Bleeding Out](https://www.wheresyoured.at/anthropic-is-bleeding-out/)
14. [AnthropicHasOfficially Gone Too Far - YouTube](https://www.youtube.com/watch?v=eDYEtCdAZlA)
15. [WhyAnthropichasthe edge over OpenAI in IPO race](https://www.dw.com/en/why-anthropic-has-the-edge-over-openai-in-ipo-race/a-77471291)
16. ["Actual Spyware"?AnthropicBusted Hiding Secret... - Alex Jones Live](https://www.alexjoneslive.com/2026/12/28/actual-spyware-anthropic-busted-hiding-secret...)