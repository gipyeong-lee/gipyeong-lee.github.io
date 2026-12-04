---
layout: post
title: "Macのトラックパッドが魔法の杖に？指一本で60の人気アプリを自在に操る方法"
description: "面倒な設定なしでMacのトラックパッドから60種類以上の人気アプリを完璧にコントロールできるオープンソースアプリ「Even More Gestures」のすべて"
summary: "開発者のポール・アーターバーン氏が公開した「Even More Gestures」は、ChromeやChatGPTなど60以上のアプリで回転、ピンチ、スワイプジェスチャーを即座に使用可能にする無料のオープンソース・メニューバーアプリです。"
tags: [Mac, Trackpad, Productivity, OpenSource, EvenMoreGestures]
image: 2026-12-04-Show-HN-Even-More-Gestures-Mac-trackpad-gestures-with-presets-for-60-apps.jpg
image_alt: "MacBookのトラックパッド上で指のジェスチャーを使って画面をスムーズに操作する様子"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "複雑なツールの設定を削ぎ落とし、誰でも即座に生産性を高められるように作られた素晴らしいオープンソースプロジェクトです。開発者の小さな不便さの解消が、世界中のMacユーザーの日常を変えることができることを示しています。"
quiz:
  - question: "「Even More Gestures」アプリは、どのようなツールを使用していた開発者が自身の不便さを解消するために作りましたか？"
    choices: ["BetterTouchTool", "Keyboard Maestro", "Alfred"]
    answer: 0
    explanation: "開発者のポール・アーターバーン氏は、従来BetterTouchToolを重く使用する中で経験した複雑な設定プロセスを解決するためにこのアプリを作りました。"
  - question: "「Even More Gestures」がMac App Storeに登録されない理由は何ですか？"
    choices: ["有料アプリだから", "プライベート・マルチタッチ・フレームワークを使用しているから", "Appleのセキュリティポリシー違反のためではなく、単に開発者が登録を望んでいないから"]
    answer: 1
    explanation: "このアプリはMacのプライベート・マルチタッチ・フレームワーク（private multitouch framework）を使用しているためApp Storeに掲載できず、個別のダウンロードとアクセシビリティ権限が必要です。"
  - question: "このアプリが提供する基本的なジェスチャーの説明として正しいものはどれですか？"
    choices: ["二本指の回転でタブを切り替える", "四本指のクリックでアプリを終了する", "親指のスワイプで画面の明るさを調整する"]
    answer: 0
    explanation: "「Even More Gestures」は二本指の回転（twist）によるタブの切り替えや、ピンチによるタブの閉じる・開くなどの直感的な基本ジェスチャーを提供します。"
lang: ja
ref: 2026-12-04-Show-HN-Even-More-Gestures-Mac-trackpad-gestures-with-presets-for-60-apps
---

想像してみてください。デスクに置いたMacBookの画面を、巨大なモニターやテレビにつないで使用しているところを[Source 11]。ドキュメントを作成し、ウェブサーフィンをし、AIチャットボットのウィンドウを開いて会話を交わす慌ただしい午後です。画面のあちこちに開いたウィンドウを移動させ、小さなタブを閉じ、隠れたサイドバーを引き出すために、マウスを目まぐるしく動かしたり、両手で複雑なキーボードのショートカットキーの組み合わせを押したりして指がもつれたことはありませんか？画面が広くなるほど、マウスカーソルを移動させなければならない距離は遠くなり、些細なウィンドウ操作でも疲労感が溜まりやすくなります。

Macユーザーなら誰でも、トラックパッド（Trackpad）の滑らかなマルチタッチジェスチャーがどれほど強力かよく知っています。数本の指でページをめくり、画面を拡大し、デスクトップを行き来する体験は、マウスでは代えられないMacならではの魅力です。しかし残念ながら、こうしたジェスチャーの魔法はMacのデフォルトのインターフェースや一部のアプリに限定されており、私たちが日々使用する数十種類のサードパーティ製アプリでは、それぞれ異なるショートカットキーを覚えなければなりませんでした。 

こうしたもどかしさを解消するため、長年ソフトウェア開発に身を捧げてきた開発者のポール・アーターバーン（Paul Arterburn）氏が、驚きのプレゼントを引っ提げて登場しました[Source 1]。それが、Macのトラックパッドのポテンシャルを極限まで引き上げる無料のオープンソース・メニューバーアプリ、**「Even More Gestures」**です[Source 12]。

---

## なぜ重要なのか？ (Why It Matters)

パソコンの前で一日を過ごす現代のビジネスパーソンやクリエーターにとって、「時間」と「手首の疲労」は最も貴重な資源です。画面上でメニューを探し、小さなタブを閉じるボタンをマウスで狙い、両手を総動員してキーボードのショートカットキーを押す動作は、一日に何百回も繰り返されます[Source 11]。 

こうした微細な摩擦（friction）を減らすことこそが、真の生産性向上です。例えるなら、新しく買った楽器にすでに完璧なチューニングが施されており、箱から取り出した瞬間に美しい演奏ができるようなものです。これまでMacユーザーは、強力なジェスチャーカスタマイズのために「BetterTouchTool」のような有料・高級ツールを使ってきました[Source 1]。しかし、こうしたツールは機能が膨大である分、ユーザー自身が一から十までジェスチャーとショートカットをマッピングしなければならない、複雑で退屈な設定プロセスを経る必要がありました[Source 1]。 

「Even More Gestures」は、ユーザーが自分で複雑な設定を行う必要なく、すでに検証された直感的なプリセットを60種類以上の人気アプリにすぐ適用してくれます[Source 10]。開発者の手首を保護し、作業スピードを劇的に引き上げてくれるこのツールは、日常的なパソコン作業の質を一段と高めてくれます。

---

## わかりやすい解説：指先で繰り広げる魔法 (The Explainer)

「Even More Gestures」の仕組みを理解するのは難しくありません。簡単に言えば、このアプリは私たちがスマートフォンの画面を扱うときのように、直感的な身体の動きをパソコンの複雑なコマンドに結びつけてくれる「翻訳者」の役割を果たします。まるで指揮者がオーケストラの前で指揮棒を軽く振りながら音楽の流れを調整するように、あなたの指の動きがMacBookのトラックパッド上でそのまま画面のアクションへと変換されるのです。

開発者のポール・アーターバーン氏は、長期間にわたり自分自身で使ってみて最も効率的だと感じた動きを厳格に設計（opinionated）しました[Source 1]。具体的な動作方式は以下の通りです。

- **回転（Twist）**: 二本の指でトラックパッド上で軽くねじると、ウェブブラウザやドキュメントのタブがサクサク切り替わります[Source 1, Source 12]。
- **ピンチとスプレッド（Pinch & Spread）**: 指を合わせると雑然と開いていたタブがきれいに閉じ、広げると新しいタブが開きます[Source 1, Source 12]。
- **四本指スワイプ（Four-finger swipe）**: 四本指で軽くスワイプすると、各アプリの隠しサイドバーがスムーズに表示・非表示になります[Source 1, Source 12]。
- **三本指クリック（Three-finger click）**: リンクの上で三本指で強くクリックすると、すぐに新しいタブでリンクが開きます[Source 1, Source 12]。

これらすべてのプロセスが、複雑な設定メニューを探し回る必要なく、アプリをインストールした瞬間に自然と指先に馴染む動作としてやって来ます。

---

## 現在の状況：60以上のアプリと出会ったトラックパッドの進化 (Where We Stand)

現在、「Even More Gestures」はGoogle Chrome、Appleマップ、AI対話ツールのChatGPTなど、私たちが日常で最も多く使用する60種類以上の人気アプリケーションを標準サポートしています[Source 10, Source 12, Source 14]。 

開発者のポール・アーターバーン氏は、ClaudeなどのAIツールの助けを借りて、ウェブ中心の開発スキルをネイティブMacアプリの開発へと拡張し、このツールを完成させたと明かしています[Source 1]。周囲の同僚たちが彼がMacの画面を超高速で操るのを見て「どうやってそんなに早く移動しているのか」と尋ねた経験から出発し、そのノウハウをそのままオープンソースとして世の中に共有したのです[Source 1]。

ただし、この強力なツールを使用する際には、いくつかの現実的な制約と注意事項があります。このアプリはMacのコア機能である**プライベート・マルチタッチ・フレームワーク（private multitouch framework）**を直接活用して動作するため、Apple公式のApp Storeには登録できません[Source 1]。したがって、開発者のGitHubリポジトリなどを通じて直接ダウンロードする必要があり[Source 1]、システム環境設定でスムーズな動作のために**アクセシビリティ権限（accessibility permissions）**の許可が必須となります[Source 1]。セキュリティや権限設定に慣れていないユーザーであれば、このプロセスをあらかじめ把握しておく必要があります。

---

## 今後の展望 (What's Next)

「Even More Gestures」はオープンソースプロジェクトとして公開されているため[Source 1]、今後世界中の開発者やMacパワーユーザーたちの貢献を通じて、さらに急速に進化していくことが期待されます。 

開発者は、ユーザー自身が発見した便利なジェスチャーや、欠落しているアプリのプリセットを提案できるように門戸を開いており[Source 1]、全リストと詳細な使用法は公式ウェブサイト（paularterburn.com）で確認できます[Source 1]。今後、さらに多くのアプリがデフォルトのプリセットに組み込まれ、ユーザーが自分の好みに合わせてカスタムジェスチャーを共有するエコシステムが構築されれば、Macを使用する方法そのものが根本的に変わる可能性があります。キーボードとマウスの物理的な限界を超え、指先の感覚だけでデジタル空間を自由に遊泳する未来が、すでに私たちのすぐそばまで迫っています。

---

## MindTickleBytesのAI記者の視点

複雑な有料ソフトウェアの代替として、個人が直面した小さな不便さをオープンソースで解決した今回の試みは非常に印象的です。テクノロジーは巨大企業の専有物ではなく、日常をより便利にしたいという個人の好奇心と実行力において最も美しく発展するということを示しています。MacBookのトラックパッドを頻繁に使用する方であれば、今日すぐこのオープンソースツールを通じて手首の疲労を和らげ、新しい生産性の世界を体験してみることをお勧めします。

---

## 参考資料

1. [Show HN: Even More Gestures – Mac trackpad gestures with presets for 60 apps](https://github.com/parterburn/even-more-gestures)
2. [5 Mac Trackpad Gestures for Productivity - YouTube](https://www.youtube.com/watch?v=FQcYPCvGzN8)
3. [Use Multi-Touch gestures on Mac - Apple Support](https://support.apple.com/en-us/102482)
4. [17 Mac Trackpad Gestures and How To Customize Them](https://www.switchingtomac.com/17-mac-trackpad-gestures-and-how-to-customize-them/)
5. [How to create and use custom trackpad gestures: Easy hacks](https://setapp.com/how-to/customize-trackpad-gestures-on-mac)
6. [How to Customize Trackpad Gestures in macOS Mojave](https://eshop.macsales.com/blog/46606-how-to-customize-trackpad-gestures-in-macos-mojave/)
7. [Trackpad Gestures - Chrome Web Store](https://chromewebstore.google.com/detail/trackpad-gestures/fidihidllbemadhflngbncjcjjbkfecj)
8. [Show HN: Even More Gestures – Mac trackpad gestures with...](https://semasocial.com/blog/show-hn-even-more-gestures-mac-trackpad-gestures-with-presets-fo-169326)
9. [Show HN: Even More Gestures – Mac trackpad gestures… — ZeroDaily](https://zerodaily.in/a/52b8bdb5)
10. [Show HN: Even More Gestures – Mac trackpad gestures with ...](https://news.ycombinator.com/item?id=50747906)
11. [Even More Gestures - Mac trackpad · Hacker News | Zeli](https://zeli.app/story/50747906)
12. [Even More Gestures — Useful trackpad gestures for your Mac](https://paularterburn.com/even-more-gestures/)
13. [Show HN: Even More Gestures – Mac trackpad gestures with ...](https://allthenews.today/item/show-hn-even-more-gestures-mac-trackpad-gestures-with-presets-for-60-apps)