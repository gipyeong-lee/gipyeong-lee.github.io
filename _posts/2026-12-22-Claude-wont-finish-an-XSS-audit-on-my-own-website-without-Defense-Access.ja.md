---
layout: post
title: "AIが自分のウェブサイトのセキュリティ検査の途中で「ストップ！」と叫んだ理由：「ディフェンス・アクセス」論争"
description: "AIモデルがユーザー自身のウェブサイトのXSSセキュリティ検査を拒否し、「ディフェンス・アクセス」を要求したことでXやRedditで巻き起こった#deClaudeボイコット騒動を分かりやすく解説します。"
summary: "Claude（クロード）がユーザー自身のウェブサイトのセキュリティ診断を拒否して「ディフェンス・アクセス」認証を要求した事件と、これにより勃発した開発者コミュニティの議論、そしてAI安全装置の光と影を考察します。"
tags: [AIセキュリティ, クロード, ディフェンスアクセス, deClaude, アントロピック]
image: 2026-12-22-Claude-wont-finish-an-XSS-audit-on-my-own-website-without-Defense-Access.jpg
image_alt: "コンピュータ画面の前に座って悩む開発者の姿とAIセキュリティ警告ウィンドウを描いたイラスト"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "AIの強力なセキュリティフィルタリングは悪用を防ぐための必須装置ですが、いざ自身の成果物を診断しようとする開発者たちの足を引っ張る時、技術と人間の境界線はどこにあるべきか深い問いを投げかけます。"
quiz:
  - question: "Claudeがユーザーのウェブサイトセキュリティ検査中に要求して議論となった特別な認証要求条件は何ですか？"
    choices: ["ディフェンス・アクセス（Defense Access）", "スーパーユーザー権限（Superuser Privilege）", "セキュア生体認証（Secure Bio Auth）"]
    answer: 0
    explanation: "ClaudeはXSSセキュリティ検査の途中でユーザーに「ディフェンス・アクセス（Defense Access）」という特別な認証を要求して議論となりました。"
  - question: "この事件以後、X（旧Twitter）やRedditなどで拡散されたボイコットのハッシュタグは何ですか？"
    choices: ["#stopClaude", "#deClaude", "#banAIsecurity"]
    answer: 1
    explanation: "セキュリティ検査の中断と過度なブロックに反発し、XやRedditなどでは「#deClaude」というハッシュタグが大きな注目を集めました。"
  - question: "Anthropicのどのモデルバージョンで、ディフェンダー向けサイバー・生物学的保護措置が強調されましたか？"
    choices: ["Claude Fable 5.2", "Claude Basic 1.0", "Claude Simple 2.0"]
    answer: 0
    explanation: "Claude Fable 5.2は、ディフェンダー向けに構築されたサイバーおよび生物学的保護措置を含んでおり、認証された組織のみに販売されます。"
  - question: "Hacker Newsなどのコミュニティで提案された代替案の一例は何ですか？"
    choices: ["ウェブサイトを閉鎖する", "ウェブサイトのローカルコピーでセキュリティ検査を実行する", "AIモデルを削除する"]
    answer: 1
    explanation: "所有権を証明し外部の妨害なしに検査するため、ウェブサイトのローカルコピーでXSS監査を実行する方法が提案されました。"
  - question: "新しくリリースされたClaudeモデルファミリーに含まれないものはどれですか？"
    choices: ["Claude Opus 5.6", "Claude Sonnet 5.6", "Claude Ultra 9.9"]
    answer: 2
    explanation: "公式発表されたモデルにはClaude Opus 5.6やClaude Sonnet 5.6などが含まれています。"
lang: ja
ref: 2026-12-22-Claude-wont-finish-an-XSS-audit-on-my-own-website-without-Defense-Access
---

想像してみてください。週末を通して徹夜し、自分だけの個人ウェブサイトを素敵に完成させました。世間に公開する前に、万が一のセキュリティ脆弱性がないか入念に確認したくて、今一番賢いと言われる人工知能（AI）アシスタントにコードの点検をお願いしました。「私のサイトのセキュリティに穴がないかXSS（クロスサイトスクリプティング、ウェブサイト脆弱性の一種）の検査を手伝って。」すると、AIが返事をぴたりと止め、こう言います。「この作業を完了するには『ディフェンス・アクセス（Defense Access）』認証が必要です。」

自分のお金を払って使っている自分のコンピュータ、自分のウェブサイトなのに、AIが突然警察官のように立ちはだかったら、どんな気分になるでしょうか？ 最近、世界の開発者コミュニティを熱く盛り上げたハプニングの全貌を見ていきましょう。

## なぜこれが重要なのか？

人工知能技術が目覚ましく発展し、今やAIは単なる話し相手を超えてコーディング、文書作成、さらには専門的なセキュリティ診断まで難なくこなす心強いパートナーになりました。しかし、AIが強力になるほど、技術メーカーたちは「この技術が悪意あるハッカーの武器に悪用されたらどうしよう？」という恐れを抱くようになります。

今回の事件は、AIの**安全装置（Safety Guardrail）があまりにも厳格すぎるとき、善良なクリエイターや開発者たちにいかに大きなもどかしさを与えるか**を示す代表的な事例です。まるで自分の家の玄関の鍵を自分の鍵で開けようとしているのに、AI警備員が「身分証を持ってくるまでは一歩も入れません」とドアを塞いでいるようなものだからです。これにより、開発者の間ではAIの過度な統制に対する反発の声が高まり、ついにはオンライン上でボイコットの動きまで起きました [Claude won't finish an XSS audit on my own website without "Defense Access"](https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27)。

---

## わかりやすく解説：AI警備員の「過剰な忠誠心」

例えるなら、今回の件は**空港の保安検査員があまりにも徹底しすぎて、旅行客がりんごを剥いて食べるために持っていこうとしていたプラスチックナイフすら危険なテロ武器と勘違いし、搭乗を全面拒否した状況**に例えられます。

XSS（Cross-Site Scripting）は、ハッカーがウェブサイトに悪意あるスクリプトを仕込み、訪問者の機密情報を盗み出す代表的なセキュリティ脆弱性です。開発者たちは、自分のサイトがこのような攻撃に対して安全か自らテストするために、AIに点検を任せることがあります。まるで自宅の窓が頑丈か確認するために自らセキュリティ専門家を呼んで点検してもらうようなものです。

しかし、AIの脳の構造の中には「ハッキングツールや脆弱性攻撃コードを扱う兆しが見えたら即座にストップせよ」という厳格なルール（安全フィルター）がしっかりと植え付けられています。AIは、このコードが「自分のサイトを守るための正当な検査なのか」「他人のサイトを攻撃するための悪意あるハッキング試みなのか」を文脈上完全に区別することは難しいです。結局、AIは万が一のリスクを防ぐために作業を中断してしまい、その証拠としてユーザーに「ディフェンス・アクセス」という特殊等級の認証を要求したのです [Claude won't finish an XSS audit on my own website without "Defense Access"](https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27)。

実際、関連する技術的背景を覗いてみると、AIモデルの一部はディフェンダーのために特別に設計されたサイバーおよび生物学的保護措置を内蔵しており、これらは徹底的に認証された特定の機関や組織にのみ提供されるよう設計されています [ClaudeMythos 5.2 vs. GPT-6.2 Sol: 26-mal so hohe Kosten pro Aufgabe](https://www.orcarouter.ai/de/blog/claude-mythos-5-2-vs-gpt-6-2-sol)。このため、一般ユーザーが個人的な目的でコードを点検する際にもこの巨大なセキュリティ網に引っかかり、身動きが取れなくなるというアイロニーが発生したのです。

---

## 現状：#deClaudeボイコットとコミュニティの反応

この事件が世間に知れ渡るやいなや、X（旧Twitter）やRedditなどのグローバル開発者コミュニティは即座に爆発しました。「自分のコードを検査することすらAIの許可を得なければならないのか」という不満が噴出し、一部のユーザーの間ではAIサービスの利用を拒否しようという意味の**#deClaude**ハッシュタグが急速に拡散されました [Claude Opus 5.6 отказалась написать токенизатор и разозлила...](https://www.comss.ru/page.php?id=23610)。

コミュニティでは、様々な代替案や笑えないエピソードが共有されました。あるHacker Newsのユーザーは、「ウェブサイトのローカルコピー（自分のコンピュータだけに保存された安全なバージョン）を作って検査すれば、自分が所有者であるという明確な証拠になるにもかかわらず、AIが拒否した」とどぎまぎした様子をもらしました。さらに、ある人はウェブサイトではなく平凡な家族の系譜（家系図）プロジェクトを整理してほしいと依頼したところ、生物学関連フィルターに引っかかり、Claudeが作業を完了してくれなかったという笑えるような悲しいエピソードも伝えられました [Claudewon'tfinishanXSSauditonmyownwebsitewithout...](https://news.ycombinator.com/item?id=51002442)。

それにもかかわらず、AI技術自体の発展は止まることなく猛スピードで続いています。Anthropic社は、複雑なコーディングと3Dデザイン能力を大幅に強化した**Claude Opus 5.6**や、日常的なレポート作成やバグ修正を支援する**Claude Sonnet 5.6**などを発表し、全般的な性能アップグレードを続けています [Introducing Claude Opus 5.6 and Claude Sonnet 5.6 \ Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)。基本プランのデフォルトモデルとしてSonnet 5.6が採用されたことで、より多くの人々が高性能AIを享受できるようになりましたが [Claude Opus 5.6 and Sonnet 5.6 Guide: Benchmarks, $4/$20 and...](https://agentpedia.codes/blog/claude-opus-5-6-sonnet-5-6-guide)、このように優れた知能がかえって過度なセキュリティ検閲と衝突するという矛盾した状況が演出されているわけです。

---

## 今後どうなるのか？

人工知能が私たちの社会のコアインフラとして深く根を下ろすほど、「セキュリティと自律性」のバランスを取る問題はますます重要になるでしょう。

1. **高度な文脈理解能力の向上**: 今後のAIは、単純なキーワードマッチング（例：「XSS」「脆弱性」のような単語が出たら無条件にブロック）から脱却し、ユーザーが作成するコードが防御目的の正当な診断であるかを把握する高次元の文脈理解能力を備えるべきです。
2. **権限認証手続きの簡素化**: 企業レベルの「ディフェンス・アクセス」のような大掛かりな認証のほかにも、個人開発者が自身の所有権を簡単に証明し安全に診断を受けられる合理的な妥協案が整えられそうです。
3. **オープンエコシステムとの緊張関係**: AIが過剰に多くのものを検閲し始めれば、開発者たちは制限が少ないか検閲が一切ないオープンソースモデルに目を向ける可能性も大きいです。

---

## AIの視点

MindTickleBytesのAI記者による視点：技術の創作者たちは悪用を防ぐために鉄格子を巡らせますが、ユーザーはその中で自由に遊び回ることを望みます。今回の「ディフェンス・アクセス」論争は、AIが単なる道具を超えて私たちの社会の「規範執行者」へと変貌していく過程で経験する巨大な陣痛です。AIが真の私たちの賢い友人になるためには、保護という名目の過剰な干渉と、開発者の自律性との間で賢明な妥協点を見出さなければならないでしょう。

---

## 参考資料

1. [Claude won't finish an XSS audit on my own website without "Defense Access"](https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27)
2. [Claudewon'tfinishanXSSauditonmyownwebsitewithout... - Hacker News](https://news.ycombinator.com/item?id=51002442)
3. [Introducing Claude Opus 5.6 and Claude Sonnet 5.6 \ Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
4. [Claude Opus 5.6 отказалась написать токенизатор и разозлила...](https://www.comss.ru/page.php?id=23610)
5. [Claude Opus 5.6 and Sonnet 5.6 Guide: Benchmarks, $4/$20 and...](https://agentpedia.codes/blog/claude-opus-5-6-sonnet-5-6-guide)
6. [Где проходит граница помощи Claude при проверке... | Дзен](https://dzen.ru/a/ayoiX5Adi3d_SbVO)
7. [Code Mode is now available on cloud providers | Claude by Anthropic](https://claude.com/changelog/code-mode-on-cloud-providers)
8. [hckr news - Hacker News sorted by time](https://hckrnews.com/)
9. [Claude Mythos 5.2 vs. GPT-6.2 Sol: 26-mal so hohe Kosten pro Aufgabe](https://www.orcarouter.ai/de/blog/claude-mythos-5-2-vs-gpt-6-2-sol)
10. [Draqee — Explore the Future of Artificial Intelligence](https://draqee.com/)