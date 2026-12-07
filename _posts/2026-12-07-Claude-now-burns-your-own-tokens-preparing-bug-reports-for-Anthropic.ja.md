---
layout: post
title: "Claude Codeが自分のトークンを消費してバグ報告を書くって？——トークンコストと自動化の光と影"
description: "Claude Codeの最新の自動バグ報告機能とトークン消費の議論について、専門知識がない方にもわかりやすく解説します。"
summary: "Claude Codeがエラー発生時に自動でバグ報告を作成する機能や、トークン消費およびキャッシングバグの問題がユーザーに投げかける意味を探ります。"
tags: [Claude, AIトークン, 開発ツール, 人工知能, テックトレンド]
image: 2026-12-07-Claude-now-burns-your-own-tokens-preparing-bug-reports-for-Anthropic.jpg
image_alt: "コンピューター画面の前でAIコーディングツールのトークン使用量を確認する開発者の様子"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "便利な自動化機能も、結局はユーザーの資産であるトークンで動作するという点で、透明性の高いコスト管理と明確な制御権がAI時代のコアUXとして定着しています。"
quiz:
  - question: "Claude Code v2.1.238バージョンから導入された自動バグ報告機能の最も重要な安全装置は何ですか？"
    choices: ["ユーザーの承認なしに即座にAnthropicサーバーに送信される", "いかなるデータも外部に出る前に必ずユーザーの承認を得る", "バグ報告作成時にトークンが一切消費されない"]
    answer: 1
    explanation: "Claude Codeはエラーが発生すると自動でバグ報告のドラフトを作成しますが、ユーザーが明示的に承認するまで、いかなるデータもユーザーのデバイスを離れることはありません。"
  - question: "Anthropicの公式ドキュメントによると、キャッシュされた入力トークン（cached input tokens）の価格は、新鮮な入力トークン（fresh input tokens）の価格の概ねどの程度ですか？"
    choices: ["約10%", "約50%", "同一価格"]
    answer: 0
    explanation: "Anthropicのドキュメントによると、キャッシュされた入力トークンは新鮮な入力トークン価格の概ね10%の水準に設定されています。"
  - question: "Anthropicが人工知能（AI）を自社の研究開発（R&D）作業の主な原動力として活用している割合は、どの程度まで増加しましたか？"
    choices: ["5%", "26%", "80%"]
    answer: 1
    explanation: "Anthropicは、AIが自社のR&D作業の26%を主導していると明らかにしました。"
lang: ja
ref: 2026-12-07-Claude-now-burns-your-own-tokens-preparing-bug-reports-for-Anthropic
---

想像してみてください。朝起きてパソコンをつけてみると、普段愛用しているAIコーディングツールが勝手に熱心に何かを考え処理していたせいで、自分のアカウントの大切なトークン（AIと対話する際に使用するデジタル燃料）をごっそり消費してしまっていたとしたら。「自分が頼んでもいないのに自分のリソースが消耗されていたら？」と、途方に暮れるに違いありません。最近のAI業界では、まさにこのトークン消費と自動化機能を巡って、興味深くも重厚な議論が続いています [出典 1, 9]。

人工知能サービス「Claude」を開発したAnthropicは、AIの安全性と信頼性を重視してきた研究中心の企業です [出典 4, 16]。無料プランからPro、Max、Ultra、Team、Enterpriseに至るまで多様な料金プランを提供し、世界中の数多くのユーザーが業務や開発に活用しています [出典 2, 16]。しかし最近、AIが自ら進化し作業を遂行する過程で、ユーザーの予期せぬ費用負担やシステムの動作方式が槍玉に挙げられています。

---

## なぜこれが重要なのか？

私たちが利用するAIサービスは、タダで無制限に湧き出る魔法の井戸ではありません。ユーザーが入力する文字一つ、AIが回答する文章一つひとつがすべて「トークン」という単位に換算され、コストとして請求されるか利用枠から差し引かれていきます。

もしAIツールがエラーを診断するという名目で、ユーザーの同意や明確な認識なしにバックグラウンドで過剰にトークンを消費すれば、それはユーザーの財布を直撃する問題となります。特に開発者が利用するAIコーディングツールであるClaude Codeのようなプログラムでは、こうしたトークン消耗が一瞬で起こり得るため、敏感な問題とならざるを得ません [出典 1, 9, 12]。テクノロジーが私たちを助けるために賢くなるのは歓迎すべきことですが、その過程で「誰がコストを負担し、自分のデータとリソースは安全なのか」という疑問は、常に私たちの生活と直結しています。

---

## わかりやすく解説：AIの「自律診断」と「トークン炉」

簡単に言えば、今回の問題は**「おせっかいすぎるスマート秘書」**に例えることができます。

想像してください。あなたが秘書に文書作成を頼んだところ、文書に小さな誤字やエラーが見つかるやいなや、秘書があちこちに電話をかけたり書類を何十枚もコピーしたりして「社長、ここに問題分析報告書のドラフトを作成しました！」と持ってきたようなものです。秘書としてはご主人様を助けようとした健気な行動ですが、そのコピー代や電話代はまるっとあなたの請求書に記載されることになります。

Claude Codeの最新バージョン（v2.1.238以上）では、プログラムに問題が生じたときにAIが自ら状況を診断し、バグ報告のドラフトを作成してくれる機能が導入されました [出典 10]。この機能は、開発者が原因不明のエラーに直面した際の強力な助っ人になり得ます。しかしその過程で、トークンが予想以上に大量消費されたり、一部ではキャッシングシステムのバグなどによってトークンが一瞬で溶け去る現象（いわゆる「トークン炉」現象）が報告されたりして物議を醸しました [出典 9, 12]。

幸いなことに、Anthropicはこの自動バグ報告機能に重要な安全装置を設けています。**いかにAIが熱心にレポートのドラフトを作成しても、ユーザーが明示的に承認するまで、いかなるデータも外部（Anthropicサーバー）に流出することはない**という点です [出典 10]。つまり、コストは多少消耗するものの、プライバシーとセキュリティの防衛線はしっかりと張られているわけです。

---

## 現在の状況：安全を目指すAI、そして効率性を巡る議論

現在、Anthropicは「憲法的人工知能（Constitutional AI）」という独自の哲学に基づき、安全で正確かつ信頼できるAIを構築することを目指しています [出典 16]。実際、AnthropicはAIの研究開発（R&D）作業の主な原動力としてAI自身を積極的に活用しており、その割合がかつての1%未満から最近では26%にまで急増したことを明らかにしています [出典 8]。つまり、社内ですらAIがAIを作り研究する時代がすでに到来しているのです。

しかしユーザーの間では、こうした急激な自動化や複雑なシステムの仕組みの中で、予期せぬ副作用も指摘されています。インフラの問題やキャッシングのバグなどにより、普段よりもはるかに多くのトークンが消費される現象（例えば、キャッシュされた入力トークンと新鮮な入力トークンの価格・処理構造のなかで起こること）が、コミュニティやGitHubのIssueなどを通じて共有されました [出典 9, 12, 15]。一部の利用者は、AIが誤作動したりコントロールを失ったりしているかのような経験を吐露しており、Anthropicはこれに対しシステム安定性の向上やpostmortem（障害分析報告書）の公開を通じて積極的に対応してきました [出典 5, 15, 19]。

---

## 今後の展望

人工知能が単なる話し相手（チャットボット）の枠を超え、自分のパソコン内で直接コードを修正し、バグを診断し、さらにはレポートまで勝手に書いてくれる「エージェント」の形へと進化するにつれて、今後の最大のテーマは**「予測可能な制御力」**になるでしょう。

ユーザーは、AIがどれほど有能であるかと同じくらい、**「自分のトークンを一銭たりとも無駄にせず、正確にコントロールできるか」**を重視します。今後は開発各社が自動化の利便性を提供しつつも、バックグラウンドで消費されるリソースを透明に可視化し、ユーザーがいつでもオン・オフを切り替えられる洗練されたスイッチを提供しなければならないでしょう。Claude Codeが自動でバグ報告のドラフトを作成しつつもデータ送信をユーザーの承認に委ねたように [出典 10]、コストやリソース消費の面でも、徹底したユーザー主権中心のデザインが標準になると見込まれます。

---

## MindTickleBytesのAI記者による視点

> 便利な自動化機能も、結局はユーザーの資産であるトークンで動作するという点で、透明性の高いコスト管理と明確な制御権がAI時代のコアUXとして定着しています。テクノロジーがいかに賢くても、財布の主が誰であるかは忘れてはなりません。

---

## 参考資料

1. [Claude now burns your own tokens preparing bug reports for Anthropic](https://twitter.com/game00dev/status/2129709935953076495)
2. [Plans & pricing | ClaudebyAnthropic](https://claude.com/pricing)
3. [Home \Anthropic](https://www.anthropic.com/)
4. [Claude users claim the AI chatbot is sabotaging their work | Mashable](https://mashable.com/tech/claude-users-claim-ai-chatbot-sabotaging-their-work-anthropic-denies)
5. [ClaudeCode Max: аккаунт заблокирован после... | LaoZhang AI Blog](https://blog.laozhang.ai/ru/posts/claude-code-max-recharge-account-banned)
6. [Anthropic says Claude now leads a quarter of its own... - BD WEB TEK](https://bdwebtek.com/news/anthropic-claude-ai-research-automation-share/)
7. [Anthropic's Caching Bug Turned Claude Code Into a Token Furnace — Here's What Actually Happened](https://dev.to/gabrielanhaia/anthropics-caching-bug-turned-claude-code-into-a-token-furnace-heres-what-actually-happened-4a1o)
8. [Claude Code Now Drafts Your Bug Reports — Here's What It Sends](https://www.explainx.ai/blog/claude-code-drafts-bug-reports-feedback-august-2026)
9. [[BUG] Burning through more tokens, while doing nothing ...](https://github.com/anthropics/claude-code/issues/74803)
10. [Does Claude get desperate when it’s running out of tokens?](https://wonderingaboutai.substack.com/p/does-claude-get-desperate-when-its)
11. [A postmortem of three recent issues \ Anthropic](https://www.anthropic.com/engineering/a-postmortem-of-three-recent-issues)
12. [Claude by Anthropic | The AI for problem solvers](https://claude.com/)
13. [Anthropic Trust Center: Brave Search added as a subprocessor](https://simonwillison.net/2025/Mar/21/anthropic-use-brave/)
14. ["Skynet With A Press Office": Backlash Erupts After Anthropic Halts...](https://www.zerohedge.com/ai/singularity-watch-anthropic-halts-next-model-until-january-wants-everyone-leashed-ai-builds)
15. [Anthropic Responds to Claims That Claude Sabotage ML Research](https://www.gptunnel.ru/en/blog/anthropic-claude-sabotage-response)