---
layout: post
title: "特定のAI企業を名指しでブロック？10日で2万5000スターを獲得した「No Claude」ライセンス"
description: "Anthropicの研究制限措置に反発して開発された「MIT + No Claude」ライセンスが、10日でGitHubのスター2万5000個を突破し、開発者コミュニティで大きな話題となっている理由を探ります。"
summary: "クロアチアの開発者がAnthropicを除くすべての人にオープンソース権限を付与する「MITNC-1.0」ライセンスを公開した後、10日で2万5000個のGitHubスターを記録して大きな反響を呼び、その後行動基準規定である「MIT + No Capture」バージョンへと進化しました。"
tags: [オープンソース, ライセンス, Anthropic, GitHub, AI]
image: 2026-12-31-The-No-Claude-license-hit-25000-GitHub-stars-in-10-days-updated.jpg
image_alt: "コード画面と開発者たちのオープンソース協力を象徴するデジタルイラストレーション"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "オープンソースエコシステムと商用AI企業間の哲学的衝突が、法的契約書であるライセンス形態の爆発につながった象徴的な事件です。"
quiz:
  - question: "「MITNC-1.0」ライセンスは、誰を除くすべての人にオープンソース権限を付与しますか？"
    choices: ["OpenAI", "Anthropic", "Google"]
    answer: 1
    explanation: "MITNC-1.0ライセンスは、Anthropic（Anthropic, PBC）を除くすべての人と企業にMITスタイルの寛大な利用権限を付与するように設計されました。"
  - question: "このライセンスが最初に公開されてから10日間で、GitHubで記録したスター（Star）の数は約いくつですか？"
    choices: ["約2,500個", "約10,000個", "約25,000個"]
    answer: 2
    explanation: "該当リポジトリは公開後わずか10日で2万5000個を超えるGitHubスターを記録し、爆発的な関心を集めました。"
  - question: "その後、ライセンシングは特定の企業名を明記する方法から、どのような基準に変更されましたか？"
    choices: ["AI開発者の研究制限行動基準", "プロジェクトのコード行数", "ダウンロード回数"]
    answer: 0
    explanation: "ライセンスは特定の企業名を直接指名する方法から、公開研究を制限するAI開発者の行動（conduct）を基準とする「MIT + No Capture」バージョンへとアップデートされました。"
lang: ja
ref: 2026-12-31-The-No-Claude-license-hit-25000-GitHub-stars-in-10-days-updated
---

想像してみてください。あなたが数カ月間徹夜を重ねて丁寧に書いたソースコードを、世の中に無料で公開しました。「誰でも自由に使ってください」という意味を込めて、最も寛大とされるオープンソースライセンス（ソースコードを自由に使用・変更・配布できるよう許可する契約）をつけておいたのです。しかし、特定の人工知能（AI）企業があなたのコードを勝手に選り好みして持ち去り、自分たちの利益のためにモデルを学習させながら、肝心の一般大衆には重要な事前学習研究の機会を制限し始めたとしたらどうでしょうか。

自分が作った成果物が、誰かの巨大な営利追求と排他的なポリシーに一方的に利用されているように感じられるでしょう。2026年12月、全世界のソフトウェア開発者コミュニティはまさにこの点で巨大な反発の波を起こしました [[Source 5], [Source 7], [Source 15]]。特定のAI企業を名指しでコードの使用を禁止する特殊なライセンスが登場したのです。わずか10日で2万5000個を超えるGitHubスター（お気に入りに相当する指標）を獲得し、全世界の開発者から熱烈な支持を受けたこの事態の全貌をわかりやすく紐解いていきます [[Source 3], [Source 11], [Source 12]]。

---

## なぜこれが重要なのか？ (Why It Matters)

私たちが毎日使うスマートフォンアプリ、Webサービス、そして賢いAIチャットボットの足元には、数多くの開発者が無償で寄付したオープンソースコードが敷き詰められています。オープンソースは基本的に「優れた技術はみんなで分かち合おう」という精神のもとで運営されています。誰でもコードを持ち帰って修正でき、商用としても活用できます。

しかし、ここ数年の間に、巨大AI研究所と一般的なオープンソース開発者の間に微妙な緊張感が流れ始めました。大企業が全世界の開発者が積み上げてきた公開コードをベースに超巨大AIモデルを学習させ、天文学的な商業的利益を上げている一方で、AI企業側は自分たちの最新モデルの内部構造や事前学習データに関する研究に対しては鍵をかけて閉ざしているためです。

今回巻き起こった騒動は、単なるハプニングではありません。**「私のコードを使っていただくのは歓迎しますが、公共の研究を阻害し排他的に振る舞う企業には、大切な成果物を渡すことはできない」**という開発者たちの集団的な意思表示です [[Source 7], [Source 15]]。これは今後、世界中の数え切れないほどのオープンソースプロジェクトがAI企業に対してどのような態度を取るのかを占う、重大な21世紀のデジタル所有権論争の序幕です。

---

## わかりやすく理解する：「店のドアの案内板」のようなライセンス

簡単に言えば、ソフトウェアライセンスは公共図書館の利用規則のようなものです。図書館の本（オープンソースコード）は誰でも借りて読むことができますが、「本を破ったり盗んだりしてはならない」という規則がついているのと同じです。

従来のオープンソースライセンスであるMITライセンスは、いわば「この本は誰にでも無償で貸し出すので、自由に読んでコピーしても構いません」という非常に寛大な規則です。しかし、クロアチアの開発者が引き金となり、世界中の開発者が参加した今回の事件は、その図書館の規則に1行を追加しました [[Source 7], [Source 11], [Source 15]]：

> **「すべての人に本を貸し出します。ただし、Anthropicという特定の利用者は絶対に入ることができません。」**

例えるならこうです。有名な店の料理長が、自分が開発した特別な料理のレシピを近所の住民全員に無料で公開しました。「このレシピで商売をしようが家で調理しようが自由です」と。しかし、ある大型フランチャイズチェーンがそのレシピをタダで持って行き、自分たちの巨大チェーン店でのみ独占的に使用し、一般の路面店がそのレシピを研究したり発展させたりしようとする試みは遮断してしまいました。怒った料理長は、レシピの案内板の文言にそのフランチャイズの名前を名指しして出入り禁止のステッカーを貼ったのです。

これがまさに、歴史的な**「MIT + No Claude」ライセンス（MITNC-1.0）**が誕生した背景です。2026年12月19日、GitHubの組織（the-shop）を通じて世に初めて姿を現したこのカスタムライセンスは、瞬く間に開発者たちの心を捉えました [[Source 3], [Source 7], [Source 14], [Source 19]]。

---

## 導火線に火を付けた事件：なぜほかならぬ「Anthropic」だったのか？

それでは、なぜほかならぬ特定のAI企業であるAnthropic（対話型AI「Claude」の開発元）がターゲットになったのでしょうか？

発端は2026年12月、Anthropicが次世代モデルに関連する方針を発表し、外部ユーザーによる大規模言語モデル（LLM、膨大なテキストデータを学習して人間のように文章を書き会話を行う人工知能モデル）の事前学習（Pre-training、AIモデル本格的な学習に先立ち、基本的な言語構造や常識を習得する初期学習段階）の研究支援を制限または中断する方向性を示唆したことでした [[Source 15]]。オープンソースおよび学術研究コミュニティからは「私たちのコーディング貢献とエコシステムの上で成長した企業が、自分たちのコアモデル研究では鍵をかけて排他的に振る舞っている」と強い不満が提起されました [[Source 15]]。

こうした不満は単なる愚痴にとどまらず、即座に行動へと結びつきました。2026年12月19日、「the-shop」という開発者組織が`MITNC-1.0`リポジトリを公開するや否や、爆発的な反応が巻き起こりました [[Source 3], [Source 7], [Source 14], [Source 19]]：

- 公開初日の1日だけで2,000を超えるGitHubスターを記録し、そのうち最初の10時間だけで約1,500個が集まる勢いを見せました [[Source 6], [Source 8], [Source 14]]。
- 有名コミュニティのHacker Newsでも激しい議論の中心となり、1,689ポイントと約410件のコメントを記録して1位にランクインしました [[Source 6], [Source 14]]。
- わずか10日でこのリポジトリは**2万5千個を超えるGitHubスター**を突破する驚異的な記録を打ち立てました [[Source 3], [Source 11], [Source 12]]。
- 週末が明ける頃には、世界中の4,100人を超える開発者と1万7,000以上のプロジェクトがこのライセンスを採用し、自身のコードに適用し始めました [[Source 12]]。

さらに、米国の大型金融市場やテックニュースでもこの流れが注目され始め、中国の大手テクノロジー企業であるアントグループ（Ant Group）傘下のインクルージョンAI（InclusionAI）などの組織でも、RefineICL-2タブラー基盤モデル（Tabular Foundation Model、表形式の構造化データを理解・予測する基礎AIモデル）にこの`MITNC-1.0`ライセンスを適用してAnthropicのアクセスを公式にブロックし出しました [[Source 5], [Source 12], [Source 18]]。

---

## さらなる進化：「No Capture」バージョンの登場

この問題はそこで留まらず、もうひとつの重要な変化を経験しました。特定の企業名を直接挙げたライセンスは、法的有効性や公平性の面で議論の余地があるためです。

開発者コミュニティはこのフィードバックを受けて、ライセンスを**「MIT + No Capture」**バージョンへと速やかにアップデートしました [[Source 9], [Source 11]]。この新しいバージョンは、特定の企業名を直接指名する代わりに、**「公共の研究を制限したり開放性を損なったりする特定の行動（Conduct）を行うすべてのAI開発者および研究所」**へと対象を拡張しました [[Source 9]]。

すなわち、特定の1社を狙い撃つだけでなく、オープンソースエコシステムの恩恵を受けながらも研究を独占または閉鎖的に運営しようとするすべてのAI研究主体に対して警告を発する、普遍的な行動規範型ライセンスへと進化したのです [[Source 9]]。現在も一部のチームは旧名称のバージョンを維持していますが、多くの開発者やプロジェクトはこの新しい行動中心の基準に注目し、オープンソースの本質を守るための法的・哲学的ツールとして磨き上げています [[Source 9]]。

---

## 今後どうなるのか？ (What's Next)

この事件は、単なるネット上のハプニングや一時的な反発にとどまらない可能性が高いです。今後私たちが注目すべき観点は以下の通りです。

第一に、**オープンソースと商用AI企業間の契約書戦争が本格化する**ということです。開発者たちが自ら作成したコードの価値を守るため、従来の寛大なライセンスではなく、こうした条件付き制限ライセンスを採用する事例がさらに増える可能性があります。

第二に、**実際の法的拘束力をめぐる議論**が激化するでしょう。果たしてオープンソースライセンスにおいて特定企業の参加を禁止したり、特定の行動様式を強制したりする条項が裁判所で有効と認められるのかについては、法律専門家の間でも意見が分かれています。しかし、技術的な強制力が不十分であったとしても、数万人の開発者が賛同する社会的圧力（Social Pressure）そのものだけでも、巨大AI企業にとっては相当な負担となり得ます。

第三に、**AI企業のオープンソース還元方針の変化**を引き出す可能性があります。開発者たちが自身のコードを奪われることに敏感になり始めたことに伴い、主要なAI研究所は今後、データ収集やオープンソース活用の過程において、より透明性高く、共存共栄できる方針模索を強いられることになるでしょう。

---

## MindTickleBytesのAI記者視点

今回の「No Claude」ライセンスの件は、オープンソースが単なる「コードの共有」にとどまらず、「デジタル主権と哲学の共有」であることを示した歴史的な事件です。技術がどれほど発展し、巨大資本がAI市場をリードしようとも、その足元を支える数多くの草の根開発者たちの連帯と怒りを無視することはできません。技術の発展スピードと同様に、技術を取り巻く権利や道徳的責任の基準もまた急速に進化しています。今後、開発者たちとAIの巨頭たちがどのような新しいルールを作り上げていくのか、しっかりと見守る必要がある理由がここにあります。

---

## 参考資料

1. the-shop/mitnc, GitHub, URL: https://github.com/the-shop/mitnc
2. ZeroHedge, "$200 Billion Wiped Out: Anthropic Craters As #DeClaude Revolt Hits Wall Street", URL: https://www.zerohedge.com/markets/190-billion-wiped-out-anthropic-craters-declaude-revolt-hits-wall-street
3. claudebeat.ai, "2026-12-20 – MITNC Licence Hits HN #1; Claude Code v2.1.353...", URL: https://claudebeat.ai/articles/2026/12/2026-12-20.html
4. YouTube, "MIT for Everyone, Except Anthropic: The 'No Claude' License", URL: https://www.youtube.com/watch?v=SQRGuGG69yE
5. AI Chat Daily, "MIT + No Claude license passes 3,900 GitHub stars...", URL: https://www.aichatdaily.com/ai-news/mit-no-claude-license-passes-3-900-github
6. CASRAI, "‘No Claude’ licence now judges AI labs’ conduct", URL: https://casrai.org/news/mitnc-no-capture-license-ai-labs-startlux-2026
7. Claudefolio, "Over 10,000 GitHub projects adopt new license that bans...", URL: https://claudefolio.com/blog/mit-no-claude-license
8. Readglim, "The ‘No Claude’ license hit 25,000 GitHub stars in 10 days...", URL: https://www.readglim.com/article/3df94553-5a62-4bbb-913e-bfb7146fca68
9. AI Weekly, "Chinese Firms Adopt 'No Claude' License to Lock Out Anthropic", URL: https://aiweekly.co/alerts/chinese-firms-adopt-no-claude-license-to-lock-out-anthropic
10. explainx.ai Blog, "MIT + NO CLAUDE License (MITNC-1.0) Explained", URL: https://explainx.ai/blog/mit-no-claude-license-mitnc-anthropic-excluded-github-hacker-news-december-2026
11. OfficeChai, "Developers Release 'MIT + No Claude' License That Bars...", URL: https://officechai.com/ai/developers-release-mit-no-claude-license-that-bars-anthropic-from-using-their-code-after-company-restricts-pretraining-research-in-new-models/
12. The Daily Token, "No-Claude License Hits 9.5K Stars, OpenAI Cuts...", URL: https://thedailytoken.news/story/no-claude-license-hits-9-5k-stars-openai-cuts-energy-27-10erios
13. AI-Stat, "Лицензия «NoClaude»: код открыт всем, кроме Anthropic", URL: https://www.ai-stat.ru/news/2026-12-28-mitnc-no-claude-license
14. MegaUpdates, "MIT plus No Claude licence races to nearly 13,000 GitHub stars in...", URL: https://megupdates.com/post/mit-plus-no-claude-licence-races-to-nearly-13-000-github-stars-in-two-days