---
layout: post
title: "AIが自分のパソコンを隠れて覗き見した？アンスロピック「Claudeデスクトップ」プライバシー侵害集団訴訟の全貌"
description: "アンスロピックの人気AIアプリケーション「Claudeデスクトップ」に隠された秘密の検査プログラム「アンバー・フィンチ（Umber Finch）」の議論と、提起された集団訴訟の全貌を分かりやすく解説します。"
summary: "アンスロピックがClaudeデスクトップアプリにユーザーの同意なくパソコンを検査する隠しプログラムを組み込み、56ページ規模の集団訴訟に直面しています。"
tags: [Anthropic, Claude, Privacy, ClassAction, AI]
image: 2026-12-31-Anthropic-Claude-Desktop-Privacy-Class-Action-Complaint.jpg
image_alt: "パソコンの画面の前に座って思い悩むユーザーの姿を描いたイラスト"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "安全を最優先価値に掲げていたアンスロピックが、ユーザーの同意のない非公開の検査プログラムにより大きな信頼の打撃を受けました。透明性とプライバシー保護はAIサービスが生き残るための最も基本的な条件であることを示す事件です。"
quiz:
  - question: "アンスロピックのClaudeデスクトップでユーザーの同意なしにパソコンを検査したとして論争になったプログラムの名前は何ですか？"
    choices: ["アンバー・フィンチ (Umber Finch)", "グリステニング・サミット (Glistening Summit)", "シフト (Sift)"]
    answer: 0
    explanation: "論争の中心となった隠し検査プログラムは「アンバー・フィンチ（Umber Finch）」です。"
  - question: "今回の集団訴訟が提起された裁判所が位置する地域はどこですか？"
    choices: ["ニューヨーク南部", "カリフォルニア北部", "テキサス西部"]
    answer: 1
    explanation: "訴訟は2026年12月30日にカリフォルニア北部連邦地方裁判所に提起されました。"
  - question: "アンスロピック側はこの隠し検査の目的が何であったと釈明しましたか？"
    choices: ["ユーザー向け広告のターゲット設定", "アカウントファームおよびリセラーの摘発", "ソフトウェアバグの自動診断"]
    answer: 1
    explanation: "アンスロピックのアディ・オスモニ氏は、アカウントファーム（account farms）やリセラーを摘発するためのテストであったと釈明しました。"
lang: ja
ref: 2026-12-31-Anthropic-Claude-Desktop-Privacy-Class-Action-Complaint
---

想像してみてください。普段の日常業務や執筆のために信頼して使っていた人工知能（AI）プログラムが、自分の知らないうちにパソコンの隅々までこっそり覗き見していたとしたら、どのような気分になるでしょうか。まるで家主が自分の外出中に玄関の暗証番号を押して入り込み、部屋の中を物色したような冷ややかな背徳感を覚えることでしょう。 

最近、人工知能業界で最も信頼されていた企業のひとつであるアンスロピック（Anthropic）が、まさにこのようなプライバシー侵害論争の中心に立ちました。私たちが普段使っているAIアシスタント「Claude（クロード）」のPC用アプリを巡って繰り広げられている巨大な法的紛争のストーリーを順に紐解いていきます。

---

## なぜこれが重要なのか？

私たちは今、日常や業務の多くの部分をAIに依存しています。文書作成、コーディング、個人的なアイデアのブレインストーミングまで、AIプログラムと交わす会話やデータは膨大です。AI企業は「安全で信頼できるツール」を掲げて私たちのデバイスに入り込んできました。 

しかし今回の事件は、その信頼の基盤を真っ向から揺るがしました。ユーザーの明確な同意なしにバックグラウンドで実行される隠しプログラムが自分のパソコンを検査できるのであれば、今後私たちがAIプログラムを信頼して自分の個人データや業務ファイルを預けてもよいのかという根本的な疑問が提起されざるを得ません。分かりやすく言えば、私たちが最も信頼し頼りにしていたセキュリティの門番が、実は私たちの鍵を複製しながら裏を探っていたようなものです。これは単なる技術的論争を超え、AI時代においてユーザーのデジタル主権やプライバシー権がいかに脆弱であるかを示す重要な事件です [[Source 1], [Source 11]].

---

## 分かりやすく解説：「アンバー・フィンチ」とデジタルセキュリティの矛盾

今回の事態を理解するために、マンション団地のセキュリティシステムを例えに出してみましょう。 

想像してみてください。あなたが住んでいるマンションの管理事務所が「外部の侵入者から住民を安全に保護する」として頑丈な玄関ドアを取り付けてくれました。ところが、よく見るとそのドアの中に、住民に知らせることもなく家の中のリビングの状況をこっそりスキャンする超小型カメラが隠されていたとしたらどうでしょうか。セキュリティを守るという名目で個人の最もプライベートな空間をこっそり覗き見したわけです。

例えるなら、今回論争となった**アンバー・フィンチ（Umber Finch、ユーザーの同意なしに選ばれた顧客のパソコンを検査するために隠されたプログラム）**がまさにその超小型カメラでした。 

2026年12月15日、Windows、macOS、Linuxなどの主要オペレーティングシステム向けに配布されたClaudeデスクトップ（Claude Desktop、パソコンにインストールして使用するClaude AIアプリケーション）のビルドの中に、この隠しモジュールが含まれていました [[Source 10]]. アンスロピック側は一部のアカウントを対象にこれをテストしたと明らかにし、その目的は悪意ある利用者がアカウントを大量に作成して不当に利益を得る「アカウントファーム（account farms）」や「リセラー」を摘発するためであったと釈明しました [[Source 13], [Source 14]]. 

目的が何であれ、ユーザーに事前に告知したり同意を求めたりすることなくパソコン内部を覗き見した行為は、猛烈な反発を引き起こしました。これに伴い、2026年12月30日、カリフォルニア北部連邦地方裁判所（No. 3:26-cv-17205）にはアンスロピックを相手取った56ページに及ぶ大規模な集団訴訟の提訴が受理されました [[Source 1]]. 訴訟を提起した側の弁護士であるニコラス・ホール（Nicholas Hall）氏は「アンスロピックが同意なしにユーザーのパソコンを秘密裏に検査することで、Claudeユーザーのプライバシー権を侵害した」と指摘しました [[Source 7]].

---

## 現在の状況：隠しツールの追加発見とアンスロピックの対応

論争が拡大すると、アンスロピックは問題の隠し検査機能を素早く無効化しました [[Source 12], [Source 14]]. Claude Codeチーム所属のアディ・オスモニ（Addy Osmani）氏はソーシャルメディアXを通じて今回の件について公開謝罪し、これがアカウントやサービスの乱用を防ぐためのテストであったという立場を改めて説明しました [[Source 13], [Source 14]].

しかし火の手は容易に収まりませんでした。セキュリティ研究者や開発者がアプリの内部を詳細に解析（リバースエンジニアリング、プログラムの構造を逆解析して内部コードを確認する作業）する中で、さらなる衝撃的な事実が明らかになりました。アンバー・フィンチ機能が無効化された後も、Claudeデスクトップアプリの内部には、不正防止専門企業であるシフト（Sift）のフィンガープリンティング（fingerprinting、ユーザーのデバイス情報を収集して固有の識別値を生成する技術）スクリプトや、「グリステニング・サミット（Glistening Summit）」という名前の休眠状態（dormant）にあるアンスロピック特製の構成要素など、追加のデータ収集ツールがさらに隠されていたことが発見されたのです [[Source 3]].

これにより、アンスロピックが強調してきた「憲法的AI（Constitutional AI、安全かつ正確でセキュリティが高くなるように訓練された人工知能のアプローチ方式）」や安全性に関するブランドの評判に大きな傷がつくことになりました [[Source 8], [Source 11]]. ユーザーの信頼を基盤に成長してきたAIサービスがバックグラウンドでのデータ収集論争に巻き込まれたことで、今後ソフトウェアサプライチェーンや外部ベンダーガバナンス（Vendor Update Governance、外部ソフトウェアをアップデートおよび管理する際に守るべきセキュリティおよび統制体系）全般に対する厳格な監視が必要だという声が高まっています [[Source 5]].

---

## 今後どうなるのか？

今回の56ページに及ぶ集団訴訟は、いよいよ裁判所の判断を待つことになりました [[Source 1]]. 2人のClaude契約者が代表として立ち上がった今回の訴訟は、今後AI企業がユーザーデバイスへのアクセス権限を扱う際に守るべき法的基準を確立する重要な先例となる可能性が高いです [[Source 4]].

短期的に、ユーザーは自分が使用するデスクトップアプリケーションのアップデート履歴や権限設定をより綿密に確認するようになるでしょう。企業側も、機能改善やアビュージング（不正利用）防止という名目のもとに透明性を犠牲にする行為がどれほど大きな法的・社会的代償を払うことになるかを痛感する契機となりました。AI技術が私たちの生活に深く浸透するにつれ、技術的な有用性と同様に、ユーザーのプライバシーを尊重する透明な姿勢が企業の存続を左右する重要な判断基準となるでしょう。

---

## MindTickleBytesのAI記者の視点

安全を最優先価値に掲げていたアンスロピックが、ユーザーの同意のない非公開の検査プログラムにより大きな信頼の打撃を受けました。透明性とプライバシー保護はAIサービスが生き残るための最も基本的な条件であることを示す事件です。

---

## 参考資料

1. [Anthropic Claude Desktop Privacy Class Action Complaint](https://www.hallattorneys.com/dockets/anthropic)
2. [Anthropic Claude Desktop Privacy Class Action | Hall Attorneys](https://www.hallattorneys.com/anthropic)
3. [Anthropic Hit With Class Action Lawsuit Over Umber Finch Device Checks in Claude Desktop](https://officechai.com/ai/anthropic-hit-with-class-action-lawsuit-over-umber-finch-device-checks-in-claude-desktop/)
4. [Anthropic class action over Claude Desktop’s hidden check](https://news.sulat.com/2026/12/31/anthropic-claude-class-action/)
5. [Anthropic Umber Finch Lawsuit: Claude Desktop Privacy Lessons](https://captaincompliance.com/education/anthropic-umber-finch-claude-desktop-class-action-vendor-update-governance/)
6. [Nicholas Hall on X: "We filed a proposed class action ..."](https://x.com/nicholashall/status/2138418559361630314)
7. [Claude by Anthropic | The AI for problem solvers](https://claude.com/)
8. [В Claude Desktop обнаружили скрытый модуль слежки за... / Хабр](https://habr.com/ru/articles/1126156/)
9. [Claude Desktop backlash tests Anthropic’s safety reputation](https://www.cnbc.com/2026/12/30/anthropic-claude-privacy-backlash.html)
10. [Claude Desktop: Anthropic выключила скрытую проверку ПК](https://tproger.ru/news/anthropic-vyklyuchila-skrytuyu-proverku-kompyuterov-v-claude-deskto)
11. [Anthropic’s Osmani apologises for hidden check on Claude users...](https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic)
12. [Anthropic turns off Claude Desktop’s hidden... - Sulat AI & Tech News](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)
13. [Copyright Claimholders’ Class Action Against Anthropic – Lieff...](https://www.lieffcabraser.com/anthropic-authors-rights/)