---
layout: post
title: "クラウドデスクトップでまた見つかった追跡モジュール？「シフト」と「グリスニング・サミット」を巡る議論"
description: "アンソロピックのクラウドデスクトップアプリからアンバー・フィンチの削除後、追加のデバイスフィンガープリンティング収集モジュールであるシフトとグリスニング・サミットが発見され、波紋を呼んでいます。"
summary: "アンソロピックのクラウドデスクトップアプリにおいて、以前の追跡モジュール削除勧告の後にも、「シフト」や「グリスニング・サミット」という追加のデバイスフィンガープリンティング収集モジュールが発見され、ユーザーの間で懸念が高まっています。"
tags: [Claude, セキュリティ, プライバシー, Anthropic]
image: 2027-01-01-Two-New-Anthropic-Fingerprinting-Software-Found-Sift-and-Glistening-Summit.jpg
image_alt: "コンピューターの画面の前に座り、セキュリティとプライバシーの問題に頭を悩ませるユーザーの姿"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "透明性と信頼は、AI企業が生き残るための最も重要な資産です。技術的必要性とユーザーのプライバシーのバランスを見つけることが、これまで以上に重要になっています。"
quiz:
  - question: "アンソロピックのクラウドデスクトップアプリでアンバー・フィンチの後に発見された2つの追加モジュールの名前は何ですか？"
    choices: ["シフトとグリスニング・サミット", "アルファとベータ", "フェニックスとオメガ"]
    answer: 0
    explanation: "開発者や研究者たちは、アンバー・フィンチの削除後、クラウドデスクトップから「シフト（Sift）」と「グリスニング・サミット（Glistening Summit）」という2つの追加デバイスフィンガープリンティング収集モジュールを発見しました。"
  - question: "シフトのスクリプトが制御されたブラウザテストで送信を試みたデータフィールドは何個でしたか？"
    choices: ["50個", "77個", "100個"]
    answer: 1
    explanation: "研究者の調査によると、シフトのスクリプトは制御されたブラウザテストで77個のデータフィールドの送信を試みたことが明らかになりました。"
  - question: "アンソロピックは、隠されたクラウドデスクトップチェックがどのような目的のテストであったと明らかにしましたか？"
    choices: ["一般ユーザー向け広告のパーソナライズ", "アカウントファームや転売ヤーの摘発", "ソフトウェアの速度測定"]
    answer: 1
    explanation: "アンソロピックは、隠されたクラウドデスクトップチェックがアカウントファームや転売ヤーを摘発するためのテストであり、現在は無効化されていると明らかにしました。"
lang: ja
ref: 2027-01-01-Two-New-Anthropic-Fingerprinting-Software-Found-Sift-and-Glistening-Summit
---

想像してみてください。あなたが毎日使っている便利な人工知能プログラムが、自分のコンピューターの隅々までこっそり覗き見していたとしたら、どのような気分になるでしょうか。まるで静かな図書館で本を読んでいるのに、誰かが近づいてきて自分がどんな服を着ていて腕時計はどのブランドか、カバンの中には何が入っているのかを細かくメモ帳に書き留めている状況に似ています。

近年、人工知能（AI）業界において信頼とセキュリティを重視してきた代表的な企業であるアンソロピック（Anthropic）のデスクトップアプリケーションをめぐり、ユーザーや開発者の間で深い懸念と疑問が提起されています [[出典 1](https://www.reddit.com/r/ClaudeCode/comments/1ywsrey/two_new_anthropic_fingerprinting_software_found/)]。以前に物議を醸した監視機能が削除されたという発表の後にも、さらに別の隠しデバイスが発見されたためです [[出典 2](https://insight.tmcnet.com/insight/developers-find-two-more-device-checks-in-claude-desktop-b4f8c7)]。たとえそれが正当な目的を持っていたとしても、ユーザーの立場からは当惑せざるを得ない事態と言えます。

本記事では、Claudeデスクトッププログラム内で発見された2つの新しい追跡モジュールの正体と、これがなぜユーザーにとって重要なトピックとなっているのかを順に見ていきます。

---

## なぜこれが重要なのか？

私たちが利用するAIサービスは、単に質問に答えてくれるツールを超え、日常や業務の中核インフラとして定着しています。アンソロピックは、信頼でき、解釈可能で、制御可能なAIシステムを作るために尽力するAI安全性・研究企業としてよく知られています [[出典 9](https://www.anthropic.com/)]。Claude Opus 5.6やSonnet 5.6といった高性能モデルを次々と発表し、多くの信頼を獲得してきました [[出典 9](https://www.anthropic.com/)]。

しかし、ユーザーのコンピューター環境情報を収集する内部モジュールが、開発者やユーザーに知らされないままプログラム内に隠されていたことが判明したことで、「利便性の代償として私たちのプライバシーはどこまで共有されるのか」という根本的な疑問が投げかけられています。

特に、悪意ある大量のアカウント生成（アカウントファーム）や転売ヤーを摘発するためのセキュリティテストだったという説明があったにもかかわらず [[出典 11](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)]、ユーザーが自らアプリをアップデートしたにもかかわらず関連ファイルが一切変更されないまま残っていたという点は [[出典 3](https://www.zerohedge.com/ai/anthropic-pulled-one-secret-scanner-out-claude-users-just-found-two-more-device-trackers)]、透明性の面で物足りなさを残しています。一般ユーザーにとって、こうした問題は自分のデバイスのデータが安全に保護されているかを見つめ直す重要なきっかけとなります。

---

## わかりやすく解説：デジタルフィンガープリントと見えない探偵たち

それでは、今回話題となった「デバイスフィンガープリンティング（指紋採取）」とは正確に何を指すのでしょうか。簡単に言えば、ウェブサイトやプログラムがあなたのコンピューターを識別するために収集する、固有の特徴の組み合わせのことです。

このように例えてみましょう。人間が犯罪捜査の際に指紋や足跡を残すように、コンピューターもそれぞれ画面の解像度、使用しているブラウザの種類、グラフィックカードのドライバー、さらにはCPUのスレッド数やタイムゾーンなど、独自の環境設定値を持っています [[出典 10](https://www.golem.de/news/sift-und-glistening-summit-weitere-malware-in-claude-desktop-entdeckt-2612-216836.html)]。これらを一つずつ集めると、世界にただ一つしかない自分のコンピューターだけの「デジタル住民票」が完成します。

今回、開発者や研究者によって発見された2つのモジュール名は、それぞれ**「シフト（Sift）」**と**「グリスニング・サミット（Glistening Summit）」**です [[出典 2](https://insight.tmcnet.com/insight/developers-find-two-more-device-checks-in-claude-desktop-b4f8c7), [出典 7](https://www.ixbt.com/news/2026/12/30/v-claude-obnaruzili-eshhe-2-mexanizma-slezeniia-sift-i-glistening-summit.html)]。これらのモジュールは、ユーザーのコンピューター、ブラウザ、そしてグラフィックサブシステムの特性を収集する能力を備えています [[出典 7](https://www.ixbt.com/news/2026/12/30/v-claude-obnaruzili-eshhe-2-mexanizma-slezeniia-sift-i-glistening-summit.html)]。

前回の論争の中心にあった「アンバー・フィンチ（Umber Finch）」というテストも、CPUスレッド数、タイムゾーン、インストールされている広告ブロック機能、画面解像度など、何と79個ものパラメータを記録できることが知られていました [[出典 10](https://www.golem.de/news/sift-und-glistening-summit-weitere-malware-in-claude-desktop-entdeckt-2612-216836.html)]。これと同様に、ある研究者が制御されたブラウザテストで調査したところによると、**シフトのスクリプトはなんと77個ものデータフィールド**の送信を試みていたことが示されています [[出典 2](https://insight.tmcnet.com/insight/developers-find-two-more-device-checks-in-claude-desktop-b4f8c7)]。

---

## 現在の状況：アップデート後も残っていたファイル

事の経緯はこうです。そもそもClaudeデスクトップアプリの内部に隠されていた不正防止テストであるアンバー・フィンチ機能が発見されて物議を醸したあと、アンソロピックはこの隠しチェック機能がアカウントファームや転売ヤーを特定するためのテストであり、現在は無効化されていると説明しました [[出典 11](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)]。その後、会社側は当該機能を削除するためのアップデートをインストールするようユーザーに勧告しました [[出典 3](https://www.zerohedge.com/ai/anthropic-pulled-one-secret-scanner-out-claude-users-just-found-two-more-device-trackers)]。

しかしユーザーたちは、アップデートを済ませた後も怪しいファイルが依然としてそのまま残っていることに気づきました。特に「シフト」と「グリスニング・サミット」という2つの追加的なデバイスチェック機構が新たに水面下に浮上しました [[出典 2](https://insight.tmcnet.com/insight/developers-find-two-more-device-checks-in-claude-desktop-b4f8c7)]。

あるユーザーがアンバー・フィンチ削除のために勧告されたアップデート（バージョン 20.3155.2）の適用前後でアプリファイルを比較分析した結果、シフトおよびグリスニング・サミットに関連する9つのファイルは1バイトすら変更されることなくそのまま残っていました [[出典 3](https://www.zerohedge.com/ai/anthropic-pulled-one-secret-scanner-out-claude-users-just-found-two-more-device-trackers)]。

この発見について、ロシアやグローバルITメディア、コミュニティでも大きな関心が寄せられました。iXBTなどの海外報道によると、ユーザーたちがClaudeデスクトップアプリ内でコンピューター、ブラウザ、グラフィックシステムの特性を収集する新たなデジタルフィンガープリント生成メカニズムを確認したと伝えられています [[出典 7](https://www.ixbt.com/news/2026/12/30/v-claude-obnaruzili-eshhe-2-mexanizma-slezeniia-sift-i-glistening-summit.html)]。Techoraもまた、アンバー・フィンチが削除された後に配信されたバージョン 20.3155.2でこれらのモジュールが発見されたことを報じました [[出典 8](https://techora.ru/news/v-claude-desktop-nashli-dva-mekhanizma-2026-12-30)]。

それにもかかわらず、現在に至るまでアンソロピック側はこの発見について公式なコメントを出していません [[出典 8](https://techora.ru/news/v-claude-desktop-nashli-dva-mekhanizma-2026-12-30)]。特に `cai_glistening_summit` のような特定のモジュールが実際に有効化されたことがあるのか、どのようなアカウントや画面を対象に稼働していたのか、そして収集されたデータがあれば何を報告していたのかについては、明確にされていません [[出典 4](https://sysnote.net/news/claude-desktop-20-10192-1-drops-glistening-summit-a-browser-device-signal-check/)]。Hacker NewsやRedditなどの開発者コミュニティでは、企業が様々な目的（時にはユーザーにとって好ましくない目的であっても）のためにランダムに2単語を組み合わせた名前を付けながら、多様な追跡戦略をテストしているのではないかという憶測や懸念が飛び交っています [[出典 1](https://www.reddit.com/r/ClaudeCode/comments/1ywsrey/two_new_anthropic_fingerprinting_software_found/), [出典 6](https://news.ycombinator.com/item?id=51104907)]。

---

## 今後の展望は？

今回の事態は、AIサービスが高度化するにつれて企業とユーザーの間で解決すべき重要な課題を残しました。サービス提供者の立場からすれば、不正な大量アカウント生成、自動化ボット、転売ヤーの不正行為を阻止するためにデバイス環境を確認したいという誘惑に駆られることもあるでしょう。実際に、アンソロピックはこうしたチェック機能がアカウントファーム対策のための防御措置であったと説明しています [[出典 11](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)]。

しかし、ユーザーの同意や十分な事前通知なしに、数十種類に及ぶ詳細なシステム情報を収集するスクリプトがプログラムの内部に含まれていたという点は、大きな信頼のコストを払うことになります。今後、ユーザーが注視していくべきポイントは以下の通りです。

1. **アンソロピックからの公式説明の有無**：「シフト」や「グリスニング・サミット」といった追加モジュールが正確にどのような目的で設計され、実際にユーザーデータの収集に使用されたのかについての透明な説明が必要です [[出典 4](https://sysnote.net/news/claude-desktop-20-10192-1-drops-glistening-summit-a-browser-device-signal-check/), [出典 8](https://techora.ru/news/v-claude-desktop-nashli-dva-mekhanizma-2026-12-30)]。
2. **今後のアップデートにおける完全な削除**：不要なデバイスフィンガープリンティング収集モジュールが次期バージョンで完全に整理され、関連ファイルがクリーンに削除されるかどうかについて、開発者やセキュリティ研究者による監視が続くでしょう。
3. **AI業界におけるプライバシー基準の強化**：今回の事件を契機に、他のAI企業もデスクトップアプリやウェブサービスでユーザーのデバイス情報を収集する際、より厳格な倫理基準と透明性を備えるべきだという声が高まっています。

技術が発展するほど私たちの利便性は向上しますが、その裏でどのようなデータが行き交っているかに関心を持つことは、デジタル時代の必須の生存術となっています。

---

## MindTickleBytesのAI記者による視点

人工知能の能力が飛躍的に進化するにつれて、それを開発する企業が守るべき最も重要な価値は性能ではなく、まさに**「信頼」**です。セキュリティや不正防止は重要であるものの、ユーザーの知らないうちにデバイス情報収集モジュールが密かに維持されるようなやり方は、長期的にはユーザーの背中を向かせる結果につながりかねません。アンソロピックが真に安全で解釈可能なAIを目指すのであれば、今回の議論に対して真実を透明に明かし、プライバシー保護の原則をより一層強固なものにしなければならないでしょう。

---

## 参考資料

1. [Two New Anthropic Fingerprinting Software Found – Sift and Glistening Summit](https://www.reddit.com/r/ClaudeCode/comments/1ywsrey/two_new_anthropic_fingerprinting_software_found/)
2. [Developers Find Two More Device Checks in Claude Desktop](https://insight.tmcnet.com/insight/developers-find-two-more-device-checks-in-claude-desktop-b4f8c7)
3. [Anthropic Ripped Out Claude's Secret Scanner... Then Users Found...](https://www.zerohedge.com/ai/anthropic-pulled-one-secret-scanner-out-claude-users-just-found-two-more-device-trackers)
4. [Claude Desktop 20.10192.1 drops "GlisteningSummit..." — sysnote](https://sysnote.net/news/claude-desktop-20-10192-1-drops-glistening-summit-a-browser-device-signal-check/)
5. [What is "GlisteningSummit"? Evidence of more fingerprinting inside...](https://news.ycombinator.com/item?id=51104907)
6. [В Claude обнаружили ещё 2 механизма слежения — Sift...](https://www.ixbt.com/news/2026/12/30/v-claude-obnaruzili-eshhe-2-mexanizma-slezeniia-sift-i-glistening-summit.html)
7. [В Claude Desktop нашли два механизма сбора данных — Sift...](https://techora.ru/news/v-claude-desktop-nashli-dva-mekhanizma-2026-12-30)
8. [Home \ Anthropic](https://www.anthropic.com/)
9. [Sift und Glistening Summit: Weitere Malware in Claude... - Golem.de](https://www.golem.de/news/sift-und-glistening-summit-weitere-malware-in-claude-desktop-entdeckt-2612-216836.html)
10. [Anthropic turns off Claude Desktop’s hidden... - Sulat AI & Tech News](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)