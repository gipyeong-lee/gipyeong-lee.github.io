---
layout: post
title: "AIが楽譜やコードで音楽を作ってくれない？OpenAI Codexの突然の音楽作曲拒否事態"
description: "OpenAIのCodexとChatGPTがMIDI、楽譜、コードを通じたオリジナル音楽の作曲を突然拒否し始めた理由と、音楽家・開発者が直面している混乱について見ていきます。"
summary: "OpenAIのCodexとChatGPTがソースコードやMIDIなどの編集可能な音楽フォーマットの作曲を拒否し、オーディオファイル生成プラグインへと誘導したことで、クリエイターのワークフローに異常事態が発生しています。"
tags: [OpenAI, Codex, ChatGPT, MIDI, AI音楽, クリエイター]
image: 2026-12-25-OpenAI-Codex-now-refuses-to-compose-original-music-via-MIDI-notation-and-code.jpg
image_alt: "コンピューターの画面の前に座って悩む音楽プロデューサーの様子"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "便利な完成形オーディオファイルの提供も良いですが、クリエイターが直接修正・編集できるデジタル楽譜やMIDIの権限を塞いでしまったことは、技術的退歩であり、エコシステムにおけるコミュニケーションの残念な点です。"
quiz:
  - question: "OpenAIのCodexとChatGPTが最近拒否し始めた作業は何ですか？"
    choices: ["ウェブサイトのパブリッシング", "MIDI、楽譜、コードを通じたオリジナル音楽の作曲", "Pythonコードのデバッグ"]
    answer: 1
    explanation: "CodexとChatGPTは最近、MIDI、楽譜、プログラミングコードを利用したオリジナル音楽の作曲リクエストを拒否しています。"
  - question: "新たに導入されてユーザーを誘導している機能は何ですか？"
    choices: ["オーディオファイルを生成するSound統合プラグイン", "リアルタイムビデオ会議プラグイン", "3Dゲームエンジンレンダラー"]
    answer: 0
    explanation: "OpenAIは、ユーザーを修正不可能なオーディオファイルを生成する新しいSound統合プラグインの方向に誘導しています。"
  - question: "この変化によって最も大きな打撃を受けた人々は誰ですか？"
    choices: ["一般の文書作成者", "音楽プロデューサー、ゲーム開発者、研究者など、編集可能な音楽フォーマットを必要とするクリエイター", "単純なウェブサーフィンユーザー"]
    answer: 1
    explanation: "Ableton Liveなどで仮想楽器（VST）と連動して細かい修正が必要な音楽プロデューサーやゲーム開発者が大きな打撃を受けました。"
lang: ja
ref: 2026-12-25-OpenAI-Codex-now-refuses-to-compose-original-music-via-MIDI-notation-and-code
---

# AIが楽譜やコードで音楽を作ってくれない？OpenAI Codexの突然の音楽作曲拒否事態

想像してみてください。あなたが朝起き、作業室のコンピュータの前に座って、AIアシスタントに自分が構想したメロディのコード進行を、MIDI（デジタル楽器間で信号をやり取りする標準規格）ファイルや楽譜コードで組み立ててほしいと頼みます。自分が直接所有している仮想楽器（VST・ソフトウェアで実装された仮想楽器）と連動して曲を完成させるためです。ところが、突然AIが冷たく断ります。「その作業はできません。」著作権法に違反する曲でもなく、自分が完全に新しく構想したメロディであるにもかかわらずです。 

最近、AI業界ではこのような理不尽なことが実際に起こり、世界中のクリエイターの間で大きな混乱が起きています。AIコーディングや対話型サービスで有名なOpenAIのCodexとChatGPTが、突如として直接的な音楽の作曲や楽譜・コードの生成を拒否し始めたのです [[Source 1], [Source 8], [Source 11]]。一体2026年12月末に何が起きているのでしょうか？

---

## なぜこれが重要なのか？

AIが音楽を作ってくれるというニュースは、もはや珍しくありません。ボタンを1回押すだけで壮大なオーケストラ曲やトレンディなポップソングがさっと完成する時代ですから。しかし、ここで重要なポイントは**「どのような形式で音楽を受け取るのか」**にあります。

音楽プロデューサー、ゲーム開発者、メディア作家にとって、AIは単に完成したmp3ファイルを放り投げる「完成品工場」ではありません。自分が望む楽器の音に合わせて音程を変え、リズムを微調整し、他のトラックと精巧に結合できる**「編集可能なオリジナルフォーマット（MIDI、楽譜、コード）」**が必須です [[Source 16]]。 

もしAIが修正不可能な完成されたオーディオファイルだけをぽんと放り投げるなら、プロデューサーたちはまるでレゴブロックをボンドで全部くっつけてしまったような状態を受け取るわけです。気に入らない音を1つだけでも変えたくても、最初からもう一度出力しなければならないか、そもそも編集が不可能になります。今回の事態はまさにこのクリエイターたちの核心的な作業ツールとワークフローが、理由も分からないまま遮断されたという点で大きな波紋を呼んでいます [[Source 16]]。

---

## 分かりやすく解説：料理のレシピと完成済みミールキットの違い

簡単に言うと、今回の事態は**「直接材料を整えて料理できるレシピ」**をくれていたAIが、急に**「電子レンジで温めて食べるだけの冷凍弁当」**だけを差し出し始めたようなものです。比喩するならこうです。以前はAIに「こういう感じのメロディを五線譜ノートやMIDIデータで組み立てて」とリクエストすると、AIは音楽の「楽譜と骨組み」を渡してくれました。音楽家たちはこの楽譜を受け取り、自分が持っている高価なピアノ仮想楽器に接続し、チェロの音を加えたり、テンポを微調整することができました。 

しかし、OpenAIが新しいサウンド関連の統合機能を導入したことで、状況が急変しました [[Source 8], [Source 16]]。AIはまるで「あなたたちが自分で楽譜を修正しようとせず、ただ私が作った完成されたオーディオファイルを使いなさい！」と言わんばかりに、修正不可能な成果物だけを出し始めました [[Source 16]]。 

さらに、この拒否は、リクエストする音楽が完全に純粋な創作物であり、ユーザーが法的に所有する楽器を使用し、著作権の問題が全くない場合でも例外なく発生しています [[Source 1]]。ユーザーが無心で作ったオリジナルのメロディさえコードで表現してほしいと頼むと、AIは門を閉ざしてしまうのです。

---

## 現在の状況：何がどのように変わったのか？

12月中旬から、グローバル開発者コミュニティであるGitHub（ギットハブ・ソースコードの保存および協業プラットフォーム）のOpenAI Codexリポジトリやコミュニティフォーラムには、理不尽だという抗議の書き込みが爆発的に殺到し始めました [[Source 9], [Source 13], [Source 14]]。 

- **GitHubのIssueが爆発**: Codex CLI 0.179.0バージョンやGPT-6.3 Astraなどを使用しているユーザーは、これまで正常に動作していたPythonコードベースの音楽生成やMIDIのエクスポート機能が突然ブロックされたと報告しました [[Source 13], [Source 14], [Source 16]]。
- **Sound統合プラグインの影**: このような変化は、OpenAIが新たに披露したサウンド統合（Sound integration）プラグインと密接に関連しています [[Source 8], [Source 11], [Source 16]]。このプラグインはオーディオファイルの生成に特化していますが、この機能が導入されて以降、モデルが従来の編集可能なフォーマットの出力を強制的に制限したり迂回し始めたりしたとみられます [[Source 16]]。
- **プラグインを切ってもびくともしない**: さらに不可解なのは、Soundプラグインをオフにした状態でも、オリジナル音楽の作曲やMIDI生成が拒否される現象が観察されている点です [[Source 11]]。OpenAI側はこの変更事項に対してまだ公式な説明を出していない状態です [[Source 11]]。

この問題はHacker News（ハッカーニュース・グローバル技術コミュニティ）などの主要な技術コミュニティで多数のアップボートとコメントを集め、ホットトピックに浮上しました [[Source 9], [Source 10]]。クリエイターたちは「Sunoスタイルのすでに焼かれたトラックは必要なく、自分のVST楽器と連動できる精巧なデータが必要なのに、なぜ権限を奪うのか」とどぎまぎした不満を吐露しています [[Source 14]]。

---

## どこに向かっているのか：クリエイターたちの生存戦略

現時点でクリエイターや開発者たちは、一時的な回避策として別の迂回路を探しています。例えば、AIが作成したオーディオファイルを再びMIDIに変換する（Audio-to-MIDI transcription）面倒なプロセスを経たり、最初から別のAIエージェント（例：Claude Codeなど）をクロス活用する案が取り沙汰されています [[Source 11]]。

OpenAIが今回の事態に対して公式な釈明を出して既存のワークフローを復旧してくれるのか、それともオーディオファイル生成中心のビジネスの方向性を固守するのかはまだ分かりません。確かなことは、AIツールが高度化するほど、プロバイダーが提供する「利便性」とユーザーが要求する「自由度」の間の衝突がますます頻繁になっているという事実です。 

今後、AIと共に作業するクリエイターであれば、特定のプラットフォームの突然のポリシー変更や機能制限に備え、複数のツールを組み合わせる柔軟なワークフローを備えることがますます重要になる見通しです。

---

## MindTickleBytesのAI記者の視点

便利な完成形オーディオファイルの提供も良いですが、クリエイターが直接修正・編集できるデジタル楽譜やMIDIの権限を塞いでしまったことは、技術的退歩であり、エコシステムにおけるコミュニケーションの残念な点です。ツールは人間の創造性を拡張するべきであり、その表現の自由を制限する囲いであってはなりません。OpenAIがユーザーの声に耳を傾け、柔軟な解決策を提示してくれることを期待します。

---

## 参考資料

1. [OpenAI Codex now refuses to compose original music via MIDI, notation, and code](https://github.com/openai/codex/issues/70477)
2. [Codex | AI Coding Partner from OpenAI | OpenAI](https://openai.com/codex/)
3. [OpenAI's Codex: New Desktop Control, Persistent... | Automatica Press](https://www.automaticapress.com/articles/openais-codex-new-desktop-control-persistent-memory-and-the-inevitable-dance-wit-mo27gehz)
4. [OpenAI Codex Now Repeats a Task After Watching | SpecPicks](https://specpicks.com/reviews/openai-codex-watch-once-repeat-local-agentic-2026)
5. [OpenAI Codex now runs as a Plugin inside Claude Code](https://patched.to/Thread-openai-codex-now-runs-as-a-plugin-inside-claude-code)
6. [ChatGPT web and Codex are experiencing outages, OpenAI is rolling...](https://imtr.net/article/chatgpt-web-and-codex-are-experiencing-outages-openai-is-rolling-out-a-fix-9f1d)
7. [Claude Code vs Codex vs Antigravity: Usage Limits Tested - YouTube](https://www.youtube.com/watch?v=N9Bg_bIWpK8)
8. [OpenAI Codex now refuses to compose original music via...](https://daily.dev/posts/openai-codex-now-refuses-to-compose-original-music-via-midi-notation-and-code-1artajett)
9. [Codex reportedly blocks original MIDI composition; OpenAI ...](https://www.devflexco.com/ai-news/51042083-openai-codex-now-refuses-to-compose-original-music-via-midi-notation-and-code)
10. [OpenAI Codex now refuses to compose original music via MIDI ...](https://www.headstart.news/articles/654d4bfa0c21575c78233409f51a5772)
11. [ChatGPT and Codex make sound and music now, but won’t write ...](https://enjoy.dev/blog/chatgpt-codex-sound-midi/)
12. [Codex App refuses to compose original music on one account ...](https://github.com/openai/codex/issues/68253)
13. [Astra 6.3 deliberately blocking MIDI composition? - Codex ...](https://community.openai.com/t/astra-6-3-deliberately-blocking-midi-composition/1447063)
14. [OpenAI's Codex now refuses to write · Hacker News | Zeli](https://zeli.app/story/51042083)
15. [OpenAI Codex now refuses to compose original music via MIDI ...](https://allthenews.today/item/openai-codex-now-refuses-to-compose-original-music-via-midi-notation-and-code)
16. [OpenAI Codex Refuses Direct MIDI Composition #Shorts](https://www.youtube.com/watch?v=sfOHGQ2jtew)