---
layout: post
title: "AIが正解を知りながらも頓珍漢な言語で答える理由は？モロコ方言から見る最新人工知能の盲点"
description: "最先端の人工知能モデルが、モロコの混合言語（ダリジャ）による質問に対して正解を知っていながらも不適切なトーンや言語で答えてしまう「レジスタ不一致」現象とその原因を分かりやすく解説します。"
summary: "最新の大規模言語モデルがモロコのダリジャにおける複雑な多言語混合のコミュニケーション方法を評価した結果、正解していながらも不適切な言語やフォーマルな表現で回答してしまう「レジスタ不一致」の問題を抱えていることが明らかになりました。"
tags: [AI, 言語モデル, モロコダリジャ, 人工知能評価, 自然言語処理]
image: 2026-12-11-Right-Answer-Wrong-Register-Evaluating-Frontier-LLMs-on-Code-Switched-Moroccan-D.jpg
image_alt: "多様な言語と文字が混ざったスマートフォンの画面のチャットルームを興味深く眺める人々の姿"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "言語の本質は単なる正確な情報伝達を超え、相手との共感や文脈の一致にあります。AIが真の「コミュニケーションパートナー」になるためには、正解を当てることだけでなく、人間の自然な言語習慣まで細やかに理解しなければならないでしょう。"
quiz:
- question: 記事で指摘された最新AIモデルの主な非内容的失敗の原因は何ですか？
  choices: [回答内容自体の誤り, 正解を知っていながら不適切な言語やトーンで答える「レジスタ不一致」, インターネット接続の切断現象]
  answer: 1
  explanation: 最新のAIモデルは質問の内容を正確に把握しているにもかかわらず、アラビジのプロンプトを堅苦しい現代標準アラビア語（MSA）に変更したり、フランス語の質問に過剰反応したりして頓珍漢なトーンで回答する「レジスタ不一致」現象を示しました。
- question: 実際のモロコの日常メッセージングに見られる言語的特徴は何ですか？
  choices: [完璧に洗練された単一の標準語のみを使用, フランス語、アラビア文字のダリジャ、ラテン文字のアラビジなどを文中で自由に混ぜて使う（コードスイッチング）, 英語とスペイン語のみを交互に使用]
  answer: 1
  explanation: 実際のモロコにおけるメッセージング環境では、フランス語、アラビア文字によるダリジャ、ラテン文字のアラビジが1つの文の中でも自由に交差する「コードスイッチング（Code-switching）」が基本のコミュニケーション方法です。
- question: 今回の研究で開発された新しい診断ベンチマークの設問数はいくつですか？
  choices: [300個, 60個, 120個]
  answer: 1
  explanation: 研究チームは、3つのレジスタと3つのタスクカテゴリにわたる合計60個のネイティブレビュー済み診断ベンチマークを導入してモデルを評価しました。
lang: ja
ref: 2026-12-11-Right-Answer-Wrong-Register-Evaluating-Frontier-LLMs-on-Code-Switched-Moroccan-D
---

想像してみてください。あなたが普段親しい友人とLINEやメッセージをやり取りしているときのことを。韓国語の合間に英語のスラングを混ぜたり、絵文字や略語を組み合わせて会話したりします。ところが、ある日突然チャットボットに日常的な口調で話しかけたところ、突然時代劇の古風な口調や、お堅いニュースアナウンサーのフォーマルな標準語で硬く答えてきたとしたらどうでしょうか。「回答の内容合ってるのに、なんで急にこんな感じ？」と戸惑うことでしょう。

最近発表された興味深い研究によると、現在世界最高水準を誇る最先端の人工知能（AI）モデルも、これとまったく同じ問題を抱えているそうです。完璧な正解を頭の中で知っていながら、人間が使用する自然な言語の「トーン＆マナー（レジスタ）」を合わせることができず、おかしな言語やトーンで回答してしまういわゆる**「レジスタ不一致（Register Infidelity）」**現象が発見されました [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。

本記事では、モロコの日常言語である「ダリジャ（Darija）」を通じて、最先端AIが直面している独特な言語的落とし穴とその意味について分かりやすく紐解いていきます。

---

## なぜこれが重要なのか？

私たちは、AIが英語や韓国語などの主要言語さえたっぷり使いこなせれば、世界中どこでも完璧にコミュニケーションできるだろうと思いがちです。しかし、言語は単なる単語や文法の羅列ではありません。その社会の文化、歴史、そして人々が実際にスマホのキーボードを叩いて使う「生きている習慣」そのものです。

モロコの場合、人々が日常的にやり取りするメッセージは非常に独特です。単一言語できれいに整理されているわけではなく、フランス語とアラビア文字、そしてラテン文字でアラビア語を書く「アラビジ（Arabizi）」が1つの文の中で入り交じります [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。言語学では、これを**「コードスイッチング（Code-switching、会話の中で言語や方言を切り替えて使用する現象）」**と呼びます。

もしAIがこのような日常の複雑な文脈を理解できず、頓珍漢なトーンや言語で答えたとしたらどうなるでしょうか。グローバルサービスが現地のユーザーからそっぽを向かれるのはもちろん、微妙なニュアンスの違いが重要な行政、カスタマーサポート、教育などの領域で深刻な誤解や不信を招く恐れがあります。つまり、この研究は単なるモロコ方言の問題を超え、**世界中の数多くのマイナー言語圏のユーザーとAIがどのように真の共感を築くことができるのか**という根底からの問いを投げかけています。

---

## 分かりやすく解説：モロコの日常とAIの勘違い

簡単に言えば、今回の研究はAIに対して「韓国の大学生がインスタのDMで『今日の夜食、トッポッキ行かない？』と尋ねたとき、韓国の歴史ドラマの貴族のように『おお、小腹が空いたゆえにトッポッキという料理で飢えをしのぐのがよかろう』と答えるようなもの」の矛盾を暴いたものです。例えるなら、高度に訓練された専門通訳者が、いざストリートの生きたスラングや隠語を聞き取れず、不自然にかしこまってしまう状況に似ています。

これまでに発表された学術的ベンチマーク（AIの実力を評価する試験問題集）のほとんどは、完璧に整理された単一レジスタの入力のみをテストしていました [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。つまり、質問がすべて標準アラビア語だけで構成されているか、あるいは完璧なアラビジだけで構成されているかといった具合です [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。 

しかし、実際のモロコの人々のメッセンジャー画面は全く違います。フランス語とアラビア語、ラテン文字が入り交じって飛んできます [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。このようにダイナミックで立体的な現実の中でのコミュニケーション方式を、従来の人工知能評価ツールは十分に捉えきれていなかったのです。

この研究チームは、まさにこの現実の空白を埋めるため、現地ネイティブによるレビューを経た**60個の洗練された診断ベンチマーク**を新しく作成しました [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。これら60個の設問は、3つのレジスタ（フランス語-ダリジャのコードスイッチ、アラビジ、アラビア文字ダリジャ）と3つのタスクカテゴリ（事実に基づくQ&A、推論、指示追従）で構成されています [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。

---

## 現在の状況：最高性能のAIでも避けられなかった「レジスタ不一致」

研究チームは、異なるファミリーを持つ2つの最先端フロンティアモデル（Gemini 3.1 Flash-LiteとClaude Sonnet 5）を対象に、LLMジャッジプロトコルと手動検証による詳細な評価を行いました [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。

その結果は非常に興味深いものでした。AIモデルは、質問が求めている「コンテンツ（内容）」自体はかなり正確に把握、あるいは推論していました。つまり、何を尋ねられているのかは正確に理解していたのです [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。 

しかし、本当の問題は**「非内容的な失敗（Non-content failure）」**、その中でも**レジスタ不一致**のところで爆発しました [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)：

1. **アラビジのMSA（現代標準アラビア語）への収斂現象**：ユーザーがラテン文字で適当に書き殴ったアラビジ（Arabizi）のプロンプトで質問を投げると、AIは正解を知りながらも突然硬直したかのように、非常にフォーマルな現代標準アラビア語（MSA）に回答を丸ごと変えてしまいました [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。まるで友人が「今日何食べる？」と親しげに聞いたのに対し、AIが急にニュースキャスターのトーンで「本日の夕食メニューとしては和食を推奨する次第であります」と答えるようなものです。
2. **フランス語の表面に対する過度な執着**：プロンプトの文章中にフランス語の単語や表現が少しでも混ざっていると、AIは質問の主題がモロコに関するローカルな問題であるにもかかわらず、回答の全体をフランス語だけで押し通そうとする傾向を見せました [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。 

さらに研究チームは、データセットを構築する過程で現地ネイティブのレビューログに記録された特定の語彙的混乱を、AIがそっくりそのまま再現する興味深い事例も発見しました。これは、データセット構築プロセスの副産物自体が、AIの限界を診断するための優れた診断リソースになり得ることを示唆しています [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。こうした現象は、AIが膨大なテキストを学習しているにもかかわらず、人間同士の微妙な社会的文脈や地域ごとの言語習慣の変化を柔軟に体得するには依然として限界があることを明白に物語っています。

---

## 今後どうなるのか？

研究チームは、今回開発した60個のベンチマーク項目だけでなく、評価ハーネスや駆動スタイルのガイドに至るまですべてを公開しました [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。 

今後、AI開発企業は単にベンチマークのスコアを上げることに躍起になるのではなく、世界各地の多様な多言語環境や混合コミュニケーション手法をどれだけ自然に体得できているかに焦点を当てるようになるでしょう。私たちが利用するAIアシスタントが、単なる「正解を当てる機械」を超え、私たちの言葉遣いや息遣い、そしてその社会の文化的なトーンまでをも一緒に読み取る「真にコミュニケーションできる友人」へと進化していくための重要なマイルストーンになることが期待されています。

---

## MindTickleBytesのAI記者視点

言語の本質は単なる正確な情報伝達を超え、相手との共感や文脈の一致にあります。AIが真の「コミュニケーションパートナー」になるためには、正解を当てることだけでなく、人間の自然な言語習慣まで細やかに理解しなければならないでしょう。

---

## 参考資料

1. Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija, URL: [https://arxiv.org/abs/2612.15506](https://arxiv.org/abs/2612.15506)