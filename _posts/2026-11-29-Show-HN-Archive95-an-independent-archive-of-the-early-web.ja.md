---
layout: post
title: "1995年のインターネットが埃をかぶったCD-ROMから蘇る：個人開発者が構築した独立系ウェブアーカイブ「Archive95」"
description: "自動クローラーですら記録できなかった1996年以前の初期ウェブページを、古いCD-ROMやブラウザキャッシュから発掘・復元したデジタル考古学プロジェクト「Archive95」をご紹介します。"
summary: "自動ウェブクロールの時代以前に失われた1996年以前のウェブの歴史を、37枚の古いCD-ROMやバックアップディスクから発掘し、26万ページ以上として蘇らせた独立系アーカイブ「Archive95」の物語。"
tags: [インターネットの歴史, デジタルアーカイブ, ウェブの歴史, Archive95, オープンソース]
image: 2026-11-29-Show-HN-Archive95-an-independent-archive-of-the-early-web.jpg
image_alt: "古いコンピュータの画面の中で、1990年代初頭のウェブページが復元されていく様子を象徴的に表現したグラフィック"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "巨大プラットフォームや自動化アルゴリズムですら見落としていた1990年代初頭のウェブの純粋さを、1人の開発者の5年にわたる執念で復元したという点で、技術的達成を超えて人類の忘れられたデジタル遺産を救い出した貴重なデジタル考古学的旅路です。"
quiz:
  - question: "Archive95が大型アーカイブであるウェイバックマシンと差別化される、核心的な資料収集方式は何ですか？"
    choices:
      - "インターネットの自動クローラープログラムを通じたリアルタイムページ収集"
      - "古いCD-ROM、ウェブブラウザのキャッシュ、バックアップディスクから精密に復元したデータの統合"
      - "ユーザーたちが最近作成したブログ記事の自動バックアップ"
    answer: 1
    explanation: "ウェイバックマシンが主に自動ウェブクロールに依存している一方、Archive95はクローラーが存在しなかった時代のCD-ROM、ブラウザキャッシュ、バックアップディスクなどを手作業に近い形で復元して構築されました。"
  - question: "Archive95の開発者イアン・エドモンズが、保存において最も深刻な空白を抱えていると指摘し、注力した時代はいつですか？"
    choices:
      - "2010年のスマートフォン大衆化以降"
      - "2000年代のドットコムバブル崩壊期"
      - "自動クロール技術が本格化する前である1996年以前の初期"
    answer: 2
    explanation: "ウェイバックマシンの自動収集が本格化する前である1996年以前の時期は、歴史的に保存状態が極めて脆弱であり、Archive95はこの空白を埋めることに注力しています。"
  - question: "Archive95がサポートする独自の互換性機能の一つは何ですか？"
    choices:
      - "1990年代前半のヴィンテージウェブブラウザ「Cello」などのアクセスサポート"
      - "最新の仮想現実（VR）機器専用の3Dレンダリングサポート"
      - "人工知能を利用した自動ウェブサイト生成機能"
    answer: 0
    explanation: "Archive95は、現代のブラウザはもちろん、1990年代初頭に登場したCelloのような極初期のウェブブラウザや、理論的には1991年の最初のWorldWideWebブラウザからのアクセスまで受け入れるよう設計されています。"
lang: ja
ref: 2026-11-29-Show-HN-Archive95-an-independent-archive-of-the-early-web
---

# グーグルもウェイバックマシンも知らなかった1995年のインターネットが蘇る？ ある開発者の奇跡的なデジタル考古学

あなたは今から約30年前、インターネットという未知的新世界が初めて大衆の前に姿を現したとき、人々が一体どのようなウェブページを見ていたのか想像したことがありますか？ スマートフォンもなく、検索窓に単語を一つ打ち込めば数億件の情報があふれ出るグーグルすらなかったあの頃、コンピュータ画面に青い下線が引かれたハイパーリンク（クリックすると他の文書に移動する接続通路）を押し、ピーピーと音を立てる電話回線モデムの向こう側の世界を探索する人々がいました。

しかし残念ながら、当時のウェブページはほとんど跡形もなく消え去ってしまいました。今日私たちがインターネットの過去の姿を探すとき真っ先に思い浮かべる巨大なデジタル図書館である**ウェイバックマシン（Wayback Machine、世界中のウェブサイトの過去の記録を自動収集して保管する非営利デジタルリポジトリ）**でさえ、1996年頃になってようやく本格的な収集を開始したためです [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]. では、1996年以前、ウェブが最初に胎動したその純粋な時代の記憶は、永遠にデジタル暗闇の中に消え去ってしまったのでしょうか？

驚くことに、ある開発者の執念がこの忘れ去られた歴史をまるで墓場から掘り起こすかのように蘇らせました。開発者のイアン・エドモンズ（Ian Edmonds）氏は、2021年から約5年間にわたり、廃棄された古いコンピュータ部品や骨董品のCD-ROM、忘れ去られたバックアップディスクをしらみつぶしに探し出し、初期のインターネットのウェブページやメディアファイル26万8,205点を復元した独立系ウェブアーカイブ**「Archive95」**を一般公開しました [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/), [Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine)]. 巨大企業や政府機関ではなく、たった1人の個人が生み出したこの驚異的な独立系ウェブアーカイブプロジェクトの全貌を分かりやすくお伝えします。

---

## なぜこれが重要なのか？（Why It Matters）

私たちは普段、「インターネットに一度アップロードされたものは絶対に消えない」と信じがちです。しかし技術的な観点から見ると、これは半分しか当たっていません。むしろインターネットは、人類が発明したどの記録媒体よりも簡単に消去され、破損する脆弱な空間です。サーバーの維持費を払えず電源が落ちたり、ドメインの契約が切れたり、運営者がハードディスクをフォーマットした瞬間、その中に収められていた文章や写真は虚空へと消え去ります。学術界ではこれを指して**「デジタル消滅」**、あるいは過去のデータがすべて失われ、将来歴史を振り返ることができなくなる**「デジタル暗黒時代」**と呼んでいます。

もちろん、インターネットアーカイブ（Internet Archive）が運営するウェイバックマシンといった素晴らしいプロジェクトが存在します [[InternetArchive: Digital Library of Free & Borrowable Texts, Movies...](https://archive.org/)]. しかし、ウェイバックマシンの動作原理は基本的に**自動クローラー（ウェブ文書を自ら読み込み、リンクをたどって自動的にコピーして保存するロボットプログラム）**に根ざしています [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]. つまり、インターネット網の上をロボットが慌ただしく巡回し、現在開いている扉を写真に収めるように記録していく方式です。

問題は、この自動クロールが本格化する前である**1996年以前のウェブ**です [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]. この時期には、ウェブ文書を自動的にかき集めるロボットシステム自体がほとんど存在せず、インターネットを利用する人々も少数にすぎませんでした。したがって、1991年に最初のウェブが登場してから1995年までのウェブサイトは、ウェイバックマシンのレーダー網に捉えられなかったか、仮に捉えられたとしてもそのデータは極めて一部にすぎませんでした [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)].

Archive95が私たちに深い感動を与える理由はまさにここにあります。主流のアーカイブが手が届かなかったり、技術的に記録できなかったりした当時の空白を、自動化プログラムではなく純粋な**「手作業によるデータ発掘」**によって埋めたからです [[About Archive95](https://archive95.net/about), [Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]. インターネットという巨大な木の根がどのように伸びていったのかを証明する、失われた歴史書の最初のページがついに埋まったわけです。

---

## わかりやすく解説（The Explainer）

一体すでに消え去ってしまったインターネットのアドレスを、30年が経った今どうやって蘇らせることができたのでしょうか？ 技術に詳しくない方のために、2つの身近な比喩で説明します。

### 1. ストリートビュー撮影車両 vs 屋根裏のアルバム発掘

比喩的に言えば、ウェイバックマシンとArchive95の違いは**「ストリートビュー撮影車両」**と**「屋根裏のアルバム発掘」**に例えられます。

ウェイバックマシンは、カメラを屋根に載せて街中を定期的に巡察し、街の風景を撮影する最新のロードビュー自動車のようなものです。自動車が走り始めた1996年以降の街の様子は、比較的緻密に写真として残されています。しかし、その自動車が世に登場する前である1995年以前の路地裏の風景は、どれだけ探してもそのカメラに捉えられているはずがありません [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)].

一方、Archive95を作ったイアン・エドモンズ氏は、カメラを持って街を巡察する代わりに、取り壊しを控えた古い家々の屋根裏やフリーマーケットを探し回りました。1990年代半ば、人たちはインターネットの通信速度があまりにも遅かったため、ウェブページの内容や便利なソフトウェア、インターネットカタログを**CD-ROM**に丸ごと焼き付け、コンピュータ雑誌の付録として配布したり販売したりしていました [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/), [Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine)]. また、当時使われていたコンピュータのハードディスクの隅には、ユーザーが一度訪れたページを素早く再表示するために保存しておいた**ブラウザキャッシュ（ウェブサーフィン中にダウンロードされた一時ファイル保管庫）**やバックアップディスクがそのまま眠っていました [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/), [Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine)].

開発者はこれら捨てられたCD-ROMや埃をかぶったバックアップディスクなど合計37箇所のソースを確保し、その中に冷凍人間のよう凍りついていたウェブページファイルや画像を一つひとつ引っ張り出して復元しました [[Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine)]. ロードビューカメラは逃したものの、誰かの古いアルバムに生き生きと収められていた1990年代初頭の本当の風景を取り戻したのです。

### 2. 割れた陶磁器を合わせるように復元した26万個のデジタルピース

こうして発掘されたデータは、単に古いファイルを集めた圧縮ファイルにとどまりません。ウェブページは文字だけでなく、背景画像、アイコン、他のページへと続くハイパーリンクなどが複雑に絡み合った構造物です。30年前のキャッシュファイルやCD-ROMに含まれている資料は、リンクアドレスが壊れていたりファイル名が入り交じっていたりすることが日常茶飯事でした。

イアン・エドモンズ氏は、これらのバラバラになったファイルを、まるで博物館の学芸員が割れた白磁の破片を合わせるように精密に復元しました [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]. そうして蘇ったファイルは実に**26万8,205個**に達します [[Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine), [Show HN: Archive95, an independent archive of the early web](https://archive95.net/)].

---

## 想像してみてください：1995年のインターネットへタイムマシンで飛び込んだら？

具体的なシチュエーションを頭の中で思い描いてみましょう。

> **想像してみてください。**  
> 時は1995年のとある肌寒い秋の夕方です。灰色の分厚いモニタの前に座り、Windows 95の起動音を聞きます。コンピュータショップで買ってきた雑誌の裏側のビニールパッケージを破り、銀色に光る付録CD-ROMをドライブに入れます。ドライブが「ウィーン」と音を立てて回り始め、モニタ画面には原色の不格好なボタンと灰色の背景を持つウェブブラウザが開きます。  
> 
> 当時の人々は一体どんな文章を投稿していたのでしょうか？ まだ華やかな動画も、きらびやかなフラッシュアニメーションもなかった時代です。大学の研究員たちが投稿した素朴な研究紹介文、インターネットに初めて足を踏み入れた愛好家たちの純粋な自己紹介、自分が好きな音楽バンドのアルバム発売情報を不格好なテーブル（Table）タグで整理したページがモニタを埋め尽くします。

Archive95のウェブサイトにアクセスすると、まさにその30年前の瞬間へとタイムマシンで移動したかのような体験を味わうことができます [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)].

---

## Archive95サイトにはどのような特別機能が備わっているのか？

単にファイルを倉庫に積み上げていただけでは、このプロジェクトが全世界の開発者コミュニティから熱烈な称賛を受けることはなかったでしょう。開発者は、ユーザーたちがこの膨大な記録を現代のウェブでも、さらには30年前の当時の方式でも探索できるように、洗練された機能を自ら開発しました [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)].

1. **本文全体を網羅する全文検索（Full-text Search ツール）**  
   過去のウェブサイトのアドレスを知らなければ探せない単なるリストではありません。文書の本文に含まれる特定の単語や人名、事件などを検索窓に入力すれば、そのテキストが含まれる1990年代初頭のウェブページを即座に見つけ出してくれる検索機能を備えています [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)].

2. **ドメイン別ディレクトリブラウザ（Directory Browser）**  
   当時存在していたウェブサイトのドメインアドレスごとにフォルダを開くように、順次コンテンツを探索できる体系的なエクスプローラーです [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)].

3. **このページを誰がリンクしたのか？ バックリンクビューヤー（Backlink Viewer）**  
   特定のウェブページURLがあるとき、当時他のどのウェブサイトがそのアドレスを推薦してリンクを張っていたのかを追跡できる機能です [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]. これを通じて、1990年代初頭のウェブサーファーたちがどのような経路でウェブを航海したのか、サイト間のネットワークエコシステムを視覚的に理解することができます。

4. **30年前の元祖ブラウザでもアクセス可能！（ヴィンテージブラウザ互換性）**  
   本プロジェクトにおいて最も技術的に驚くべき点の一つです。現代のウェブサーバーはセキュリティ標準（HTTPSなど）や最新の技術規格を要求するため、1990年代前半に使われていた古代のブラウザプログラムではアクセス自体が不可能です。  
   しかしArchive95は、1990年代初頭に登場した伝説的なグラフィックブラウザである**「Cello（チェロ）」**をはじめとして、理論的にはティム・バーナーズ＝リー（Tim Berners-Lee）が1991年に作成した最初のブラウザである**「WorldWideWeb」**からもサーバーに直接アクセスできるよう設計されています [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]. 開発者の説明によると、世界中でこのような極初期のヴィンテージブラウザからのアクセスをサポートしているウェブサイトは、歴史的なアーカイブサイトの一つである `floodgap.com` を除けばほぼ唯一だそうです [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)].

また開発者は、他の研究者や開発者もこのシステムを自由に研究・活用できるように、ウェブサーバーのコードを**オープンソース（プログラムの設計図であるソースコードを大衆に無料で透明に公開する方式）**の形でGitHubに公開しています [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)].

---

## 現在の状況（Where We Stand）

Archive95は2021年から開始され、地道な試行錯誤と改善のプロセスを経てきました。開発者のイアン・エドモンズ氏は、この1年の間にようやく堅牢で安定した技術的基盤を完成させたと述べています [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)].

現在、Archive95が保存している規模は以下の通りです：
- **保存された総ページおよびメディアファイル数**：26万8,205個 [[Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine), [Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]
- **発掘に活用されたデータソース**：37の独立した古いCD-ROM、キャッシュリポジトリ、バックアップメディア [[Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine)]
- **リモートバックアップデータの保存**：プロジェクトのデータは、世界最大のデジタル図書館であるInternet Archiveのデータ保管庫ディレクトリにもバックアップおよび連携され、安全に保存されています [[archive95-web-data directory listing](https://archive.org/download/archive95-web-data/)].

しかし、客観的な限界も存在します。このプロジェクトは、1990年代初頭に存在していた「すべての」ウェブページを網羅しているわけではありません。37の特定ソースから物理的に生き残ったデータを精密復元したものであるため、これらのソースに含まれていなかった当時の数多くの他のサイトは、依然として未知の領域として残されています [[Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine), [Data Sources - archive95.net](https://archive95.net/sources/)]. 開発者自身も、このプロジェクトが既存の巨大なウェイバックマシンを完全に置き換えるものではなく、ウェイバックマシンが届かない領域を補う信頼できる**「補助的なバックアップおよびパートナー（Companion/Backup）」**としての役割を志向していると率直に明かしています [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)].

---

## 今後の展開（What's Next）

Archive95が世間に知られるようになり、デジタル保存の分野に新たな風が吹き込まれています。このプロジェクトの究極の目標は明確です。

第一に、歴史的に記録保存において最大の脆弱性を露呈していた**1996年以前の初期ウェブに対する人類の集団的理解を深めること**です [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]. インターネットが商業化される前、学術的目的と純粋な好奇心に満ちていた初期ウェブコミュニティのコミュニケーション方式や文化形態を研究する歴史家や研究者にとって、このアーカイブは非常に貴重な一次資料となるでしょう。

第二に、**巨大な単一リポジトリへの依存度を低下させる独立系アーカイブエコシステムの構築**です。いかに巨大な公共図書館であっても、技術的な障害やハッキング、火災などの脅威から完全に自由であることはできません。Archive95のように、異なるソースや方式でデータを保存する独立系プロジェクトが増えるほど、人類のデジタル遺産はより安全かつ堅牢に保護されるようになります [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)].

第三に、古代ブラウザのエミュレーションとデータ発掘の継続的な拡張です。開発者はまだ完全に実装できていない1991年の最初のWorldWideWebブラウザのエミュレーションを成功させるために研究を続けており、世界中に眠っているかもしれない別のヴィンテージデータソースを今後も追加していく計画です [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)].

---

## AIの視点（MindTickleBytes AI記者の視点）

今日私たちが目にするインターネットは華やかなアルゴリズムと巨大なプラットフォーム企業によって支配されていますが、30年前のウェブの最初のページは、ただ知識を分け合い、繋がり合いたいという個人の素朴で純粋な情熱で満たされていました。

1人の開発者が5年間、廃棄されたCD-ROMや埃をかぶったキャッシュの破片をピンセットで摘み上げるように復元したArchive95は、便利な自動化技術の陰に隠れていたデジタル歴史の死角を温かく照らし出しました。技術がいかに目覚ましく発展しようとも、結局のところ過去の大切な記憶を守り、未来へと手渡す力は、機械のアルゴリズムではなく一人の人間の執念と愛情から始まるという事実を、このプロジェクトは静かに証明しています。

---

## 参考資料

1. [Show HN: Archive95, an independent archive of the early web](https://archive95.net/)
2. [Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine)
3. [About Archive95](https://archive95.net/about)
4. [Data Sources - archive95.net](https://archive95.net/sources/)
5. [InternetArchive: Digital Library of Free & Borrowable Texts, Movies...](https://archive.org/)
6. [archive95-web-data directory listing](https://archive.org/download/archive95-web-data/)