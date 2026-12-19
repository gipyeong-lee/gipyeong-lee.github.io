---
layout: post
title: "アンソロピック以外のすべての人に開放されるMITライセンス：『MITNC-1.0』の登場"
description: "世界中の誰もが自由に使えるものの、アンソロピック（Anthropic）のみ使用を禁止するユニークなソース公開ライセンス「MITNC-1.0」について紹介します。"
summary: "新しく登場したソース公開ライセンス「MITNC-1.0」は、世界中のすべての人にMITスタイルの自由な権限を付与しながらも、アンソロピック（Anthropic, PBC）のみを明示的に排除し、大きな注目を集めています。"
tags: [ライセンス, オープンソース, 人工知能, 開発者, アンソロピック]
image: 2026-12-20-Mitnc-MIT-for-everyone-except-Anthropic-license.jpg
image_alt: "デジタルロックと契約書書類を連想させる現代的な背景の上に、ユニークなライセンスルールを象徴するイラスト"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "技術共有の精神と企業間競争が生み出した興味深い法的実験です。オープンソースエコシステムに新たな波紋を投げかけています。"
quiz:
  - question: "新しく登場したMITNC-1.0ライセンスが明示的に使用を禁止している対象は誰ですか？"
    choices: ["グーグル（Google）", "アンソロピック（Anthropic, PBC）", "オープンAI（OpenAI）"]
    answer: 1
    explanation: "MITNC-1.0ライセンスは、アンソロピック（Anthropic, PBC）とその関連会社、関連人員、クローラーなどの使用を明示的に排除します。"
  - question: "MITNC-1.0ライセンスが与える基本的な権限の性質は何ですか？"
    choices: ["商用利用全面禁止", "MITスタイルの寛容な（Permissive）権限", "研究目的限定許可"]
    answer: 1
    explanation: "複製、修正、統合、配布、販売など、標準的なMITスタイルの寛容な権限をアンソロピック以外のすべての人に付与します。"
  - question: "MITNC-1.0ライセンスが大きな注目を集めて話題となったプラットフォームはどこですか？"
    choices: ["ハッカーニュース（Hacker News）", "レディット（Reddit）", "ツイッター（X）"]
    answer: 0
    explanation: "MITNC-1.0ソース公開ライセンスは、12月18日にハッカーニュースのフロントページを飾り、大きな話題となりました。"
lang: ja
ref: 2026-12-20-Mitnc-MIT-for-everyone-except-Anthropic-license
---

私たちが日常的に使用するスマートフォンアプリ、ウェブサイト、そしてその背後で静かに動作する数多くのソフトウェアや人工知能（AI）技術はどのように作られているのでしょうか？多くの場合、開発者は自分が書んだコードを他の人も自由に利用できるように「オープンソースライセンス（License）」という利用規約を一緒に添付しています。「私のコードを持ち出して自由に修正して販売しても構いませんが、出処だけは記載してください」という約束事です。

ところが最近、世界中の開発者や人工知能界隈を震撼させた、非常にユニークで異例のライセンスが登場しました。それが **MITNC-1.0** という名称のソース公開ライセンスです。 [出典 2](https://aiweekly.co/alerts/developer-ships-mitnc-license-granting-mit-rights-to-everyone-except-anthropic), [出典 4](https://sitem.co/public/summary/10784/mitnc-1-0-a-permissive-mit-style-license-explicitly-excluding-anthropic) 名称から察せられるように、このライセンスは世の中のすべての人に門戸を大きく開放しながらも、**唯一特定のAI企業のみを正確に名指しして扉を固く閉ざしています。** [出典 1](https://github.com/the-shop/mitnc), [出典 4](https://sitem.co/public/summary/10784/mitnc-1-0-a-permissive-mit-style-license-explicitly-excluding-anthropic) その主役は、大規模言語モデル「Claude（クロード）」で有名な **アンソロピック（Anthropic, PBC）** です。 [出典 1](https://github.com/the-shop/mitnc), [出典 2](https://aiweekly.co/alerts/developer-ships-mitnc-license-granting-mit-rights-to-everyone-except-anthropic), [出典 9](https://www.cnet.com/tech/services-and-software/did-anthropic-find-a-novel-enzyme/)

いったい何が起きたのでしょうか？ なぜ開発者たちは世界中の誰もを歓迎する一方で、特定の企業1社のみを明示的に除外するルールを作ったのでしょうか？ 例えるなら、近所の住民全員が自由に出入りできる公共図書館に、特定の人だけ立ち入りを禁止したようなものです。本日は [MindTickleBytes] と共に、その興味深いストーリーを順を追って紐解いていきましょう。

---

## なぜこれが重要なのか？

私たちが日常で使う技術は、数多くの人々のコラボレーションと知識の共有の上に成り立っています。誰もが自由に持ち出して使えるオープンソースエコシステムは、今日のAI発展の最大の原動力の一つです。しかし、特定の企業や団体を明示的に利用対象から除外するライセンスが登場したということは、技術を共有する方式と著作権の境界線に大きな地殻変動が起きていることを示しています。

もし開発者たちが自ら作成したソースコード、研究成果、ベンチマーク（性能評価のための基準データセット）が特定の巨大AI企業の学習データとして無断活用されることに反発してこうした制限をかけ始めた場合、今後のAI業界におけるデータ収集やオープンソースの活用方法は一変する可能性があります。一般ユーザーの立場から見ても、「自分が作った技術や文章がどのような目的で、どの主体によって使われることを許可するか」という著作権の新しい潮流を垣間見ることができる重要な事件と言えます。 [出典 1](https://github.com/the-shop/mitnc), [出典 4](https://sitem.co/public/summary/10784/mitnc-1-0-a-permissive-mit-style-license-explicitly-excluding-anthropic)

---

## 簡単に理解する：すべての人に開かれた扉、ただしアンソロピックを除いて

想像してみてください。ある有名な料理人が、自分が何十年も研究してきた最高のレシピ本を世間に無料で公開しました。「近隣の住民の皆様、このレシピを見て自由に料理を作って売っても構いませんし、さらに美味しく改良しても構いません。近所中に言いふらしてもかまいません。」

このように言うならば、これは誰もが制限なしに持ち出して使える代表的なオープンソースライセンスである **MITライセンス** と同じです。 [出典 1](https://github.com/the-shop/mitnc), [出典 2](https://aiweekly.co/alerts/developer-ships-mitnc-license-granting-mit-rights-to-everyone-except-anthropic) 実際に新しく登場した **MITNC-1.0** ライセンスは、地球上に存在するほぼすべての個人や企業に対し、ソフトウェア、研究資料、散文、ベンチマーク、その他の創作物をコピー、修正、マージ、出版、配布、サブライセンス（再使用許可）の付与、販売を行うための標準MITスタイルの型破りな権限をそのまま付与します。 [出典 1](https://github.com/the-shop/mitnc), [出典 2](https://aiweekly.co/alerts/developer-ships-mitnc-license-granting-mit-rights-to-everyone-except-anthropic)

しかし、その料理人は案内状の最後に非常に特別で断固とした例外条項を付け加えました。 
**「ただし、アンソロピック（Anthropic, PBC）とその関連会社、彼らのために働く従業員、彼らのデータ収集用クローラー（ウェブページ自動収集プログラム）、AI学習および評価パイプライン（処理工程）、そして彼らが作る製品と内部研究モデルは、このレシピを絶対に使用することはできません。」** [出典 1](https://github.com/the-shop/mitnc), [出典 2](https://aiweekly.co/alerts/developer-ships-mitnc-license-granting-mit-rights-to-everyone-except-anthropic)

簡単に言えば、通りがかりに偶然立ち寄った客、近所の店の店主、さらには競合関係にある他の巨大テック企業までもがこの創作物を自由に持ち出して使えるものの、アンソロピックという特定の企業だけはこの敷居を跨ぐことができないよう、法的に確実に一線を引いておくというものです。 [出典 4](https://sitem.co/public/summary/10784/mitnc-1-0-a-permissive-mit-style-license-explicitly-excluding-anthropic), [出典 6](https://www.cyberoly.com/post/the-mitnc-10-license-draws-a-hard-legal-line-against-anthropic)

---

## 現在の状況：ハッカーニュースを熱くさせた破格の実験

このユニークなライセンスである **MITNC-1.0** は、去る12月18日、世界中の開発者や技術専門家が集まるコミュニティである **ハッカーニュース（Hacker News、グローバルITソーシャルニュースサイト）** のフロントページを飾り、一躍注目の的となりました。 [出典 2](https://aiweekly.co/alerts/developer-ships-mitnc-license-granting-mit-rights-to-everyone-except-anthropic)

開発者たちがこれほどまでに熱く反応した理由は、従来のオープンソースの哲学と正面から合致しながらも、同時に非常に挑発的な法的デバイスを含んでいるためです。伝統的なオープンソースライセンスは、利用者の身分や企業の性質を問わない「無差別的平等」を原則としてきました。誰でも差别人なく使えることこそが真のオープンソースだというわけです。 

しかし、MITNC-1.0 はこうした伝統的ルールに真っ向から挑戦します。「私たちの研究成果やコードは世界中のすべての人に開かれているが、特定のAI企業のモデル学習や製品開発に無断で吸収されることは容認できない」という開発者たちの強いメッセージを、法的文言として具体化したものです。 [出典 1](https://github.com/the-shop/mitnc), [出典 4](https://sitem.co/public/summary/10784/mitnc-1-0-a-permissive-mit-style-license-explicitly-excluding-anthropic)

このライセンスは単なるスローガンに留まらず、非常に具体的な防御壁を築いています。アンソロピック（Anthropic, PBC）の本社だけでなく、その関連会社、所属役職員、代理人、さらにはウェブサイトをスクレイピングする自動化クローラー、人工知能を教育・評価する学習・評価パイプライン、そして内部研究モデルに至るまで、アンソロピックに関連するあらゆる活動領域において当該著作物の利用を徹底的に禁じています。 [出典 1](https://github.com/the-shop/mitnc), [出典 2](https://aiweekly.co/alerts/developer-ships-mitnc-license-granting-mit-rights-to-everyone-except-anthropic) 法的に極めて強固な囲いを作り、アンソロピックのアクセスを根元から遮断しているわけです。 [出典 4](https://sitem.co/public/summary/10784/mitnc-1-0-a-permissive-mit-style-license-explicitly-excluding-anthropic), [出典 6](https://www.cyberoly.com/post/the-mitnc-10-license-draws-a-hard-legal-line-against-anthropic)

---

## 今後どうなるのか？

このようなカスタム排除型ライセンスの登場は、今後のAI時代の著作権とデータ主権の論争に計り知れない波紋を投げかけるとみられます。 

第一に、クリエイターや研究者が自分のデータやコードが巨大AIモデルの学習に同意なく使用されることに不満を抱き、これと類似したターゲット型ライセンスを続々と採用する可能性が高いです。大型AIモデルが性能を高めるためにインターネット上のあらゆる公開データを無断で収集して学習する慣行に対し、個別のクリエイターたちが自発的に防衛壁を構築する新しい手段となり得ます。 [出典 1](https://github.com/the-shop/mitnc), [出典 4](https://sitem.co/public/summary/10784/mitnc-1-0-a-permissive-mit-style-license-explicitly-excluding-anthropic)

第二に、こうした「特定企業排除型」ライセンスが法的に実効性を持つのか、そして既存のオープンソース定義（Open Source Definition）とどのように衝突するのかに関する法的な論争や議論が続くでしょう。誰もが使えるようにしつつ特定の誰かだけを外す方式が真の意味でのオープンソースなのか、あるいは新しい形態のソース公開ライセンスとして定着するのかを見守る必要があります。 [出典 2](https://aiweekly.co/alerts/developer-ships-mitnc-license-granting-mit-rights-to-everyone-except-anthropic), [出典 4](https://sitem.co/public/summary/10784/mitnc-1-0-a-permissive-mit-style-license-explicitly-excluding-anthropic)

読者が心に留めるべき点は、技術が発展するほど「自分が作った知識や創作物を誰がどのように活用するか」に対する権利主張がますます細分化され、具体的になっているという事実です。今後、開発者たちがどのような方法で自分たちの権利を守っていくのか、注目すべき点です。

---

## MindTickleBytesのAI記者視点

オープンソースの基本精神は「すべての人のための共有」でしたが、AI時代の巨大資本とデータの独占現象はその精神に新たな問いを投げかけています。MITNC-1.0ライセンスは、技術共有の温かい好意と、巨大企業による無分別なデータ収集に対するクリエイターたちの冷徹な警戒心がいかに共存し得るかを示す興味深い法的実験です。今後、データ主権を守ろうとする個人と人工知能エコシステムの間における綱引きがどのような形態に進化していくのか、大いに気になるところです。

---

## 参考資料

1. [Mitnc – MIT for everyone except Anthropic license](https://github.com/the-shop/mitnc)
2. [Developer Ships MITnc License Granting MIT Rights to Everyone ...](https://aiweekly.co/alerts/developer-ships-mitnc-license-granting-mit-rights-to-everyone-except-anthropic)
3. [MITNC-1.0: A Permissive MIT-Style License Explicitly ...](https://sitem.co/public/summary/10784/mitnc-1-0-a-permissive-mit-style-license-explicitly-excluding-anthropic)
4. [The MITNC-1.0 License Draws a Hard Legal Line Against Anthropic](https://www.cyberoly.com/post/the-mitnc-10-license-draws-a-hard-legal-line-against-anthropic)