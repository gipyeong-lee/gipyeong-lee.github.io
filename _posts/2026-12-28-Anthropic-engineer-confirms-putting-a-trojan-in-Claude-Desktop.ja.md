---
layout: post
title: "Claude Desktopの「トロイの木馬」論争、AI企業のセキュリティ実験はどこまで許容されるべきか？"
description: "アンスロピックのエンジニアたちがClaude DesktopとClaude Codeに隠された追跡コードを埋め込んだ理由を釈明した中、ユーザーの間で浮上したプライバシー侵害論争と技術的背景をやさしく解説します。"
summary: "アンスロピックがClaude DesktopとClaude Codeにユーザーの隠れてブラウザマニフェストをインストールした事実が明るみに出、トロイの木馬およびスパイウェア論争に発展したものの、開発陣はアカウントファームや無断再販を防ぐための不正利用防止実験であったと釈明し、テストを中断しました。"
tags: [Anthropic, Claude, Security, Privacy, AI]
image: 2026-12-28-Anthropic-engineer-confirms-putting-a-trojan-in-Claude-Desktop.jpg
image_alt: "コンピューター画面의 앞에 앉아 보안 및 프라이버시 문제를 고민하는 개발자의 뒷모습을 담은 일러스트"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "企業が無断再販やアカウントの不正利用を防ぐ目的を持っていたとしても、ユーザーの同意のない自動インストールと広範なブラウザアクセスは、莫大な信頼コストを支払うことになります。透明性のあるコミュニケーションと明確なガイドラインが不可欠です。"
quiz:
  - question: "アンスロピックのエンジニアたちがClaude DesktopとClaude Codeに追跡コードを埋め込んだ表面的な目的は何でしたか？"
    choices: ["ユーザーの会話内容を収集して広告に活用するため", "アカウントファームや無断再販などの不正利用行為を遮断するため", "ユーザーのコンピューター性能を測定するため"]
    answer: 1
    explanation: "アンスロピックのエンジニアたちは、不正利用防止実験の一環として、アカウントファームや無断アクセス再販を取り締まるために該当コードを追加したと明らかにしました。"
  - question: "セキュリティ研究者たちが発見したClaude Desktopの隠密な動作方式の代表的なものは何ですか？"
    choices: ["ユーザーのすべてのウェブサーフィン履歴をリアルタイムでサーバーに送信", "複数のブラウザパスにNative Messagingマニフェストを自動インストール", "バックグラウンドで暗号資産のマイニングを実行"]
    answer: 1
    explanation: "Claude Desktopは、複数のブラウザパスにNative Messaging関連のマニフェストファイルを自動的に配置する方式で動作し、論争となりました。"
  - question: "論争が拡大した後、アンスロピック側は該当テストに対してどのような措置を取りましたか？"
    choices: ["テストを全面拡大し、有料会員にのみ通知", "会話内容を読んでいないことを明らかにし、テストを中断（オフ）", "すべてのソースコードをオープンソースに転換"]
    answer: 1
    explanation: "アンスロピックのエンジニアは、該当テストが会話内容を読んでおらず、現在はテストをオフにしている状態だと釈明しました。"
lang: ja
ref: 2026-12-28-Anthropic-engineer-confirms-putting-a-trojan-in-Claude-Desktop
---

想像してみてください。あなたが普段信頼して便利に使っていた人工知能（AI）プログラムが、自分のコンピューターの中にこっそりと独自の秘密通路を作っていたとしたら、どんな気分になるでしょうか？ 例えるなら、家主がマンションの玄関のドアだけでなく、ベランダ、ユーティリティルーム、さらには入ったこともない隣の家のドアにまで勝手に予備の鍵を挿し込んでおいたような、当惑する状況が発生しました。最近、グローバルAI業界は、人気AIモデル「Claude」を開発したアンスロピック（Anthropic）の予期せぬ「セキュリティ実験」のニュースで大きな衝撃に包まれました [Source 6, Source 11]。 

ユーザーのコンピューターにこっそりインストールされた追跡コードと自動ブラウザ設定により、「トロイの木馬やスパイウェアが仕込まれた」という批判が殺到し、開発元のエンジニアたちが直接釈明に乗り出して火消しに追われています [Source 2, Source 4, Source 6]。いったいアンスロピックのデスクトッププログラム内では何が起きていたのでしょうか？ 複雑な技術用語を抜きにして、その全貌を順を追って見ていきましょう。

---

## なぜこれが重要なのか？

私たちがスマートフォンやコンピューターでAIサービスを利用する際、第一に信頼するコアバリューは紛れもなく「セキュリティ」と「プライバシー」です。自分がAIと交わした会話、そして自分のコンピューターのファイルシステムは徹底的に保護されると仮定しています。しかし、大手AI企業がサービス運営上の必要性（例：海賊版の流通やアカウント乗っ取りの防止）を理由に、ユーザーに無断でシステムの深部にアクセスツールをインストールしていたとしたら、話はまったく違ってきます。

これは単なる技術的ハプニングを超えて、**「AI企業がセキュリティという名目で私のコンピューターの領域をどこまで侵犯してよいのか？」**という根本的な疑問を投げかけます。ユーザーの同意のないバックグラウンドインストールは、たとえ善意によるものであったとしても、スパイウェアやトロイの木馬のような悪意あるソフトウェアと行動様式が類似しているため、デジタル市民社会と開発者コミュニティ全般に大きな警鐘を鳴らしています [Source 4, Source 6, Source 7]。

---

## わかりやすく解説：「ネイティブメッセージング（Native Messaging）」と秘密の通路

今回の事件の核心的な技術要素は、ブラウザと外部プログラムが通信する方式である**ネイティブメッセージング（Native Messaging、プログラム同士が安全にやり取りできるようにするブラウザの公式通信ブリッジ）**に関連するマニフェストファイル（設定ファイル）の自動インストールです [Source 4, Source 7]。

簡単言えば、スマートフォンのホーム画面にある普通のアプリアイコンのほかに、スマートフォンオペレーティングシステム（OS）の深部のシステムフォルダに、数多くの他のアプリとこっそり会話できる「盗聴器兼ポスト」をユーザーの知らぬ間にインストールしておいたようなものです。セキュリティ研究者やプライバシー専門家の分析によると、Claude Desktopプログラムは、ユーザーが明示的にインストールしていないブラウザや、サポートしていないと公式ドキュメントに明記されているブラウザのパスにまで及び、なんと7つに達するChromiumベースのブラウザパスに該当のマニフェストファイルを自動的に配置していました [Source 4, Source 7]。 

開発者の観点からはプログラム間の連携をスムーズにしようという意図だったかもしれませんが、ユーザーの許可や透明性のある告知なしにシステムの隅々にファイルが生成されたという点で、大きな反発を買わざるを得ませんでした。

---

## 論争の全貌：何が発見されたのか？

この事件の発端は、セキュリティ研究者や開発者たちが製品の動作方式をリバースエンジニアリング（Reverse Engineering、プログラムを解析して内部構造を調査すること）する過程で、不審なコードやファイルの生成跡を捉えたことから始まりました [Source 4, Source 13]。

- **自動ブラウザマニフェストのインストール**：Claude DesktopとClaude Codeプログラムが実行またはインストールされる過程で、ユーザーの明示的な同意なしに複数のChromiumブラウザのパスに、関連するネイティブメッセージングブリッジの設定が自動的に追加されました [Source 4, Source 7]。
- **サポートしていない、またはインストールされていないブラウザまでターゲットに**：アンスロピックの公式ドキュメントでサポートしていると明記されていないブラウザはもちろん、ユーザーが実際にはインストールすらしていないブラウザのパスにまでファイルが配置され、疑惑が増幅しました [Source 7]。
- **ソーシャルメディアとコミュニティでの拡散**：X（旧Twitter）やHacker Newsなどでこれを巡り「トロイの木馬が仕込まれた」、「スパイウェアと変わらない」という激しい批判と論争が続きました [Source 1, Source 6, Source 7]。一説には、別のサプライチェーン攻撃（Supply Chain Attack）の問題と重なり、開発者のデバイスが脅かされている状況下で公式プログラムまでこのような動きを見せたため、懸念が極限に達しました [Source 8]。

---

## アンスロピックの釈明と背景：「不正利用防止実験だった」

論争が拡大すると、アンスロピックのエンジニアたちはソーシャルメディアを通じて火消しに乗り出しました。主要関係者たちの釈明は次のように要約されます。

1. **不正利用および再販の遮断目的**：アンスロピックのエンジニアであるアディ・オスマーニ（Addy Osmani）氏はXを通じて、「これは一部のClaude Desktopアカウントを対象としたテストであり、我々のポリシーに違反するアカウントファーム（Account Farm）や、Claudeへのアクセス権限を無断で再販する悪質なユーザーを摘発するための目的だった」と説明しました [Source 2]。
2. **会話内容の未収集**：同氏は、該当テストがユーザーの会話内容を読み取ったり収集したりしていないことを明確にし、問題となったテストは現在中断（turned off）されている状態だと付け加えました [Source 2]。
3. **追加のセキュリティ実験**：Claude Codeに関しても、エンジニアのタリク・シヒパー（Thariq Shihipar）らが3月から同様の追跡コードが実験目的で追加されたことを確認してくれました [Source 11]。彼らは悪意ある目的ではなく、無断アカウント乗っ取りの防止および蒸留（Distillation、AIモデルの知識を不法に抽出しようとする試み）からの保護のための防御措置であったと釈明しました [Source 11]。

それにもかかわらず、セキュリティ専門家や一般ユーザーは「セキュリティや防御という名目が、ユーザーに無断でシステムファイルを修正する行為を正当化することはできない」とし、今後このような機能が導入される場合は、透明性のある事前告知とオプトイン（Opt-in、ユーザーの選択同意）方式が不可欠であると強く指摘しています。

---

## 今後どうなるのか？

今回の事態は、AIサービスが単なるウェブベースのチャットボットを超え、ユーザーのローカルコンピューター環境に深く入り込むデスクトップアプリや開発者向けコマンドラインツール（Claude Codeなど）へと進化する中で発生する、新しい形態の摩擦を赤裸々に示しています。 

ユーザーは、AI企業が技術的利便性やセキュリティ強化を理由に、バックグラウンドで任意のシステム操作を敢行することに対して深い不信感を抱くようになりました。今後、アンスロピックをはじめとする主要なAI企業は、信頼を回復するために次のような課題を必ず完遂しなければなりません。
- **徹底した透明性の確保**：デスクトップアプリケーションがインストールまたはアップデートされる際、システムレジストリ、ブラウザ拡張機能、マニフェストファイルなどにどのような変更が生じるのかを透明に公開しなければなりません。
- **明示的な同意の手続き**：バックグラウンド診断や不正利用防止の追跡コードを導入する際、ユーザーがこれを事前に認知し、直接選択できる仕組みを整えなければなりません。
- **信頼回復のためのコミュニケーション**：「トロイの木馬」という汚名の中で失った信頼を取り戻すため、オープンソースコミュニティやセキュリティ専門家たちとの透明かつ開かれたコミュニケーションチャネルを維持することが急務です。

---

## MindTickleBytesのAI記者の視点

技術の発展速度がセキュリティとプライバシーの倫理的基準線をギリギリで行き来するとき、大衆が感じる背信感や失望感は想像以上に大きくなります。アンスロピックが悪意あるハッカーや無断リセラーからサービスを保護しようとした意図自体を理解できないわけではありません。しかし、ユーザーのコンピューターを守る守番であるべきプログラムが、ユーザーに無断でバックドア（Backdoor、システムのセキュリティを迂回して密かにアクセスできる通路）を連想させる動作を行ったのであれば、それは明白な本末転倒です。AIが真に私たちの日常に深く浸透して信頼を得るためには、圧倒的な技術力と同等に、透明で正直な態度が必ず裏付けられなければならないでしょう。

---

## 参考資料

1. [Anthropic engineer confirms putting a trojan in Claude Desktop](https://twitter.com/addyosmani/status/2137276318526148657)
2. [Addy Osmani on X: "This was a test on some Claude Desktop accounts to help us catch account farms..."](https://x.com/addyosmani/status/2137276318526148657)
3. [Anthropic Engineer Admits to Embedding Trojan in Claude](https://www.youtube.com/watch?v=dKTDtDhROh0)
4. [Researcher claims Claude Desktop installs “spyware” on macOS](https://www.malwarebytes.com/blog/news/2026/04/researcher-claims-claude-desktop-installs-spyware-on-macos)
5. [Fake Claude site installs malware that gives attackers access to your computer](https://www.malwarebytes.com/blog/scams/2026/04/fake-claude-site-installs-malware-that-gives-attackers-access-to-your-computer)
6. [Anthropic engineer confirms putting a trojan in Claude Desktop - Hacker News](https://news.ycombinator.com/item?id=51080837)
7. [Anthropic secretly installs spyware when you install Claude...](https://www.thatprivacyguy.com/blog/anthropic-spyware/)
8. [A Supply Chain Attack Put Malicious Anthropic Claude... - WIRED](https://www.wired.com/story/trojan-malware-targets-thousands-of-anthropic-claude-developer-systems/)
9. [Download Claude | Claude by Anthropic](https://claude.com/download)
10. [Secret Claude tracker shocks users after Anthropic’s anti-surveillance... - Ars Technica](https://arstechnica.com/tech-policy/2026/07/anthropic-outed-for-claude-tracker-that-secretly-monitored-chinese-users/)
11. [Newsroom \ Anthropic](https://www.anthropic.com/news)
12. [Anthropic Secretly Embedded Spyware in Claude Code to Target...](https://freedium-mirror.cfd/https://medium.com/p/35f1442e4278)
13. [A trojanized Claude Code 2.1.313 in Cursor's marketplace...](https://aitamer.news/posts/claude-code-open-vsx-2-1-313-trojan-ssh-backdoor/)