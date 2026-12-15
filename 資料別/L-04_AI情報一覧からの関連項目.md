# AI情報一覧からの関連項目
- 番号: L-04
- 種別: 資料（AI情報一覧の表）
- テーマ: 03

## この資料は何か

気になったAI・エンジニアリング関連の記事、投稿、OSSを集めた一覧表（全1,406件）から、ナレッジ管理、エージェントの記憶、スキル化、RAG、引き継ぎ、Obsidian、知識ベースに関係する項目を拾い、分類し直したもの。

- 拾い方: 題名と概要を、記憶・スキル・知識・Wiki・RAG・検索・引き継ぎ・履歴・Obsidian・コンテキスト・指示ファイル・ハーネスなどの語で機械的に絞り込み（約420件）、1件ずつ題名と概要を読んで関係の有無を判断した。語が偶然一致しただけの項目（人のスキル論、メモリ使用量、ログ設計、グラフ描画など）は外した。
- 要旨の欄: 元の一覧の「概要」欄の先頭部分を短く切り出したもの。元の一覧の概要は、投稿の表示部分や記事冒頭だけを確認して書かれた行が多く、効果や数値は検証されていない。
- 題名は元記事・投稿へのリンク。題名に含まれる日付以外の日付は載せていない。
- ツェッテルカステンを題名・概要に含む項目は一覧に無かった。

## 全体の結論

関係する項目は合計242件。分類別の件数は次のとおり。

| 分類 | 件数 |
| --- | --- |
| 記憶（エージェントの長期記憶・個人の文脈の保存） | 13 |
| スキル：仕組み・仕様・設計の考え方・作り方 | 37 |
| スキル・手順の評価、最適化、自己改善 | 12 |
| スキル：カタログ・管理・配布の道具 | 17 |
| スキル：個別用途の配布物と作成事例 | 60 |
| 知識ベース・Wiki・Obsidian・ノート | 25 |
| RAG・検索・知識グラフ・文書の取り込み | 24 |
| 引き継ぎ・履歴・セッション管理 | 10 |
| 指示ファイル（AGENTS.md・CLAUDE.md）・コンテキスト設計・ハーネス | 35 |
| 組織のナレッジ共有・文書化・失敗の資産化 | 9 |

件数の半分近くはスキル（Agent Skills）関連で、仕様や作り方の解説、評価・最適化の道具、配布カタログ、個別用途のスキルに分かれる。記憶そのものを扱う道具（claude-mem、Agentmemory、basic memory、OpenContext など）と、Obsidianを中心とする知識ベースの運用例がそれに続く。RAGは「ベクトル検索が要るか」「作った後の運用が重い」という見直しの記事が目立つ。

## 分類ごとの表

### 記憶（エージェントの長期記憶・個人の文脈の保存）（13件）

| 題名 | 情報源の種別 | 要旨 |
| --- | --- | --- |
| [ClickHouse Loom：エージェントの長期記憶とコード索引](<https://clickhouse.github.io/loom/use-cases/code-intelligence/>) | ドキュメント | ClickHouseの36問の試験では、正しいファイルの特定率が91.4%から96.4%に上昇。エージェント側のモデル費は21%減で、Loom自身のモデル呼び出し費用は集計対象外。 |
| [AIに文体を覚えさせるため、例文を1つずつ採点する案](<https://x.com/mattpocockuk/status/2124214098984370645>) | X投稿 | 短い例文への採点を蓄積し、エージェントに自分の文章の好みを伝える構想。 |
| [X投稿：変わり続ける「今の状態」を長期記憶から分ける](<https://x.com/addness__jin/status/2124066641046851932>) | X投稿 | CLAUDE.md、memory、Skillsの追加で応答が悪化したという利用者の経験を紹介。 日々変わる作業や進捗を長期記憶の外へ出す方法を提案。 |
| [X投稿：これAstra6.2に渡したらガチ神秘書が爆誕した](<https://x.com/UT_Codex/status/2122969251653017984>) | X投稿 | Codexが使うほどバカになるのは記憶の置き方のせい。 |
| [X投稿：これをbasic memoryを使ってさらに最強にしてます](<https://x.com/pkm_tk111/status/2071547696016683357>) | X投稿 | ミソはこれだけ増えててもカオスにならないこと |
| [X投稿：Codexの一文のプロンプトで自分自身を自動蒸留し、日常の繰り返し作業をすべて自動化](<https://x.com/yoyo__AI/status/2067498797308199210>) | X投稿 | パス：Codex設定を開く - パーソナライズ - メモリ - Chronicleを有効にする |
| [【完全無料】Claude Code に"永続メモリ"を付ける 『Obsidian Mind』のセットアップ全手順](<https://x.com/i/article/2057718609871507456>) | X記事 | 会話を始める度に毎回ゼロから説明し直しておしてませんか？この悩み一瞬で解決する方法を見つけました。時代は『Obsidian Mind』です。完全無料で、Codex CLI と Gemini CLI... |
| [【保存版】たった3分でCodex に "無限メモリー" を後付けする方法](<https://x.com/i/article/2055106317656973312>) | X記事 | Codexに“第２の脳”を追加して、話が切れても文脈を残せるようにする仕組みを知ってますか？その名もAgentmemory。それの導入手順、設定方法、ハマりどころまで全部まとめました。 |
| [AI Agents with Java](<https://www.oreilly.com/library/view/ai-agents-with/0642572245856>) | 書籍紹介 | Javaのエコシステムで、AIエージェントの設計、ツール、メモリ、協調動作を学ぶ書籍。公開されている書誌・目次を確認。 |
| [How we built Agent Builder’s memory \| Building memory into your agents](<https://langchain.com/blog/how-we-built-agent-builders-memory>) | 記事 | ファイルシステムを使い、Agent Builderに記憶を持たせる設計と実装上の工夫を説明する。 |
| [GitHub - 0xranx/OpenContext: A personal context store for AI agents and assistants—reuse your existing coding agent CLI (Codex/Claude/OpenCode) with built‑in Skills/tools and a desktop GUI to capture, search, and reuse project knowledge across agents and repos.](<https://github.com/0xranx/OpenContext>) | OSS／GitHub | 既存のコーディングエージェントCLIを使い、個人の文脈・スキル・ツールを再利用する保存基盤。 |
| [thedotmack/claude-mem](<https://github.com/thedotmack/claude-mem>) | OSS／GitHub | エージェントの作業履歴を圧縮・蓄積し、後のセッションで関連する文脈を参照できるようにする仕組み。 |
| [GitHub - RedPlanetHQ/core: Your Personal AI OS](<https://github.com/RedPlanetHQ/core>) | OSS／GitHub | AIツールが利用する記憶や文脈を管理する、個人向けのエージェント基盤。 |

### スキル：仕組み・仕様・設計の考え方・作り方（37件）

| 題名 | 情報源の種別 | 要旨 |
| --- | --- | --- |
| [Agent SkillsのAAIF移管](<https://aaif.io/news/agentic-ai-foundation-announces-four-new-projects>) | 公式告知 | Agentic AI FoundationがAnthropicからAgent Skillsの寄贈を受けた。命令、スクリプト、参照資料を必要時に読み込む形式を中立的なガバナンスの下で運営する。 |
| [Matt PocockのSkillsを聞き取りと作業分割から読む](<https://x.com/hyu001225/status/2124713988013621477>) | X投稿 | 登録済みのgrillingに関連する解説。着手前の質問と、1セッションで扱える単位への分割に着目している。 |
| [普段のSkill作りの様子（動画）](<https://note.com/mathbullet/n/n2058d3377788>) | 動画（有料記事） | 個人の目的に合わせてSkillを作る過程を、動画とテキストで紹介する記事。 公開用Skillは、自分用の手順から汎用部分を切り出していると説明。 |
| [Skill Engineering: How to Turn Everything You Do Twice Into a File](<https://x.com/i/article/2122667244475846656>) | X記事 | 繰り返す作業の手順をファイルに保存し、モデルに渡すスキルエンジニアリングを扱う。 記事では小型モデルに指示フォルダーを与えた比較例を挙げる。研究原典や数値の再検証は未実施。 |
| [How the Claude Code team thinks about verification](<https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/>) | ブログ記事 | Claude Codeチームが、AIによる変更を実行結果で検証する運用を紹介。 E2E・プロパティ・差分テストと、検証手順のverify Skill化を扱う。 |
| [X投稿：Codexにベテランエンジニアの開発ノウハウを](<https://x.com/codexneo4/status/2121160638730801208>) | X投稿 | 「agent-skills」が非エンジニア達で話題 |
| [Rethinking skills and prompts for GPT-6 Astra \| OpenAI Developers](<https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra>) | ブログ記事 | GPT-6 Astra を最大限に活用するために、スキルを再確認し、AGENTS.md、ならびにタスクプロンプトを見直してください。 スキルトリガーを具体的にし、関連する場面でガイダンスを読み込み、完了の定義を明確にしてください。 |
| [スキルを43個作っても越えられない、仕様駆動開発の4つの壁 - RAKUS Developers Blog](<https://tech-blog.rakus.co.jp/entry/20260903/sdd>) | ブログ記事 | 仕様駆動開発で残った、品質の再現性・レビュー肥大化・完了基準・工程の重さを整理。 スキル追加だけでなく、知見を再利用できる環境整備へ方針を変えた事例。 |
| [HooksとtextlintでAI文章を毎回チェックする](<https://x.com/shotovim/status/2092255410426364267>) | X投稿 | 文章の品質チェックをSkillの任意実行に任せず、Hooksで動かす案。 書き込み後にtextlintを実行し、一定のルールで指摘を返すと説明。 |
| [X投稿：ChatGPT、正式にスキル使えるようなっとるやん！！！！！](<https://x.com/hanjuku_yanen/status/2080576673934983545>) | X投稿 | これどれぐらい凄いかというと、仕事を頼むたび記憶喪失になってた天才バイトが、マニュアル全部読み込んで出勤してくるぐらい奇跡 |
| [X投稿：LLM Agent結局はSkillsもMCPも最小構成で回すことになってる。凝ったことしてもメンテしきれないんだよね。](<https://x.com/nrslib/status/2079923042873172308>) | X投稿 | LLM Agent結局はSkillsもMCPも最小構成で回すことになってる。凝ったことしてもメンテしきれないんだよね。 |
| [X投稿：AIで作ったskill、どこまで把握してますか？](<https://x.com/kawaseaoi_AI/status/2075003377768161720>) | X投稿 | 私はよく作って終わる。その後の保守点検までいかないことが多い。 |
| [AIエージェントにサボらせないSkillsの書き方 — 7つの設計手法＋サボり度測定Skill付き](<https://qiita.com/nogataka/items/2783f25816699e8318cc>) | ブログ記事 | 曖昧な正解や検証不足が、AIの詰めの甘い成果物につながる問題を扱う。 根拠と確認方法を持たせるSkill設計を、複数の手法で紹介する。 |
| [X投稿：本日、Excel向けCopilotにスキルを導入し、チームがすべてのワークブックにわたって専門知識をスケールする新たな方法を提供します。](<https://x.com/yugen_matuni/status/2070181541247095145>) | X投稿 | これはまたできる事がめちゃくちゃ広がるな... |
| [個人のプロンプト術をやめて、チームで回るAI駆動開発ループを作った話](<https://zenn.dev/explaza/articles/d0aeb08fcd1888>) | ブログ記事 | 個人の指示の工夫を、チーム共通のAI開発ループへ落とし込んだ事例。 ヒアリングや実装・検証を繰り返すSkillを、チーム全員で使う取り組み。 |
| [X投稿：ChatGPTの新しいメモ機能により、ChatGPTのパーソナルアカウントで軽量なスキルを作成・使用できます。SKILL.mdをメモとして作成し、それをチャットリクエ…](<https://x.com/_simonsmith/status/2066155958326214838>) | X投稿 | ChatGPTの新しいメモ機能により、ChatGPTのパーソナルアカウントで軽量なスキルを作成・使用できます。SKILL.mdをメモとして作成し、それをチャットリクエストに添付するだけです。 |
| [Codex の プラグイン と スキル の関係まとめ](<https://note.com/npaka/n/n8db0d21b3ad8>) | ブログ記事 | CodexのMarketplace、Plugin、Skill、MCPなどの関係を整理。 配布単位と、作業手順・接続設定といった構成要素を区別する。 |
| [Claude Code SkillsとSubAgentsの違い。初心者はどちらから作るべきか](<https://x.com/i/article/2061592391459708928>) | X記事 | Claude Codeを少し使うと、次に迷う言葉があります。 どちらもClaude Codeを強くしそうに見えます。 |
| [X投稿：技術書を1冊まるごとClaude Codeのスキルに変換するOSSが出ました。GitHubで2,700スター超え。名前は book-to-skill。](<https://x.com/so_ainsight/status/2061102910264811937>) | X投稿 | 章構成・主要概念・パターンを抽出してスキルを自動生成 |
| [AI-DLCをClaude Skill化して「エンジニアの役割越境」を実現した話 - Findy Tech Blog](<https://tech.findy.co.jp/entry/2026/05/29/070000>) | ブログ記事 | はじめに こんにちは！ファインディのTeam+開発部でエンジニアをしている澁谷（TENTEN11055）です。 普段はチームで Findy Context というプロダクトの開発に取り組んでいます。 要件・ストーリー・作業単位を整理するInception、… |
| [【保存版】「Skills」と「SubAgent」の使い分け](<https://x.com/i/article/2052902768680247296>) | X記事 | Claude CodeやCodexを使うなら、 SkillsとSubAgentを混ぜて考えない方がいいです。 |
| [virgiliojr94/book-to-skill](<https://github.com/virgiliojr94/book-to-skill>) | OSS／GitHub | 書籍や技術文書の知識を、必要なときに参照できるエージェント用スキルに変換するツール。 |
| [非エンジニア向け、ClaudeCodeで業務Skillsを作る方法｜すぅ \| AI駆動PM](<https://note.com/suh_sunaneko/n/n7b2108779bf6>) | 記事 | 非エンジニアが、自分の業務手順をClaude Code用のスキルとしてまとめる考え方と手順を説明する。 |
| [Codex Skills 入門](<https://note.com/npaka/n/nfaa42624abd7>) | ブログ記事 | Codex Skillsを、指示・スクリプト・リソースをまとめた手順の仕組みとして説明。 利用上のメリットと、アプリでのスキル作成例を紹介する。 |
| [PMはスキルエンジニアリングを極めるべし｜すぅ \| AI駆動PM](<https://note.com/suh_sunaneko/n/n01486a066e3e>) | ブログ記事 | AIモデルの進化が止まりません。 でも、PMはもうモデル競争を追いかけなくていいと思っています。どのモデルも十分優秀になった今、私たちが磨くべきは「自分の業務をスキル化する力=スキルエンジニアリング」だと思っているという話です。 私の本職はAI屋さんではな… |
| [X投稿：Skill 化以外のバリエーションもあります。](<https://x.com/kinopee_ai/status/2025036925892182448>) | X投稿 | パターン化できるものは不確実な生成AIに任せず、シェルスクリプト化。確実に、高速になる。 |
| [Skillはバッチではない — AI Skill運用で気づいた設計原則](<https://zenn.dev/commander/articles/2b34e211ef8877>) | ブログ記事 | Skillは書いた順に必ず実行されるバッチとは違う、という運用上の注意を整理。 作業リストやレビューで状態を外に出し、確認可能な構造にする。 |
| [Claude Code・Copilot・Codex・Gemini・Cursorが同じスキルを読める時代──Agent Skills標準の実装を徹底比較](<https://qiita.com/nogataka/items/7476eb9dfc8bca4e0bb8>) | ブログ記事 | Anthropicが「Agent Skills」というオープン標準を公開しました。 （Agent Skillsは、エージェントが発見して利用できる指示・スクリプト・リソースのフォルダです） |
| [Skill Graphs &gt; SKILL.md](<https://x.com/i/article/2023918991673061376>) | X記事 | 主な論点：skill graphs／the primitives。 |
| [Agent Skills Overview - Agent Skills](<https://agentskills.io/home>) | ドキュメント | AIエージェントへ専門知識やワークフローを追加する、Agent Skills形式の公式説明。 SKILL.mdと、必要に応じたスクリプト・参照資料・アセットでスキルを構成する。 |
| [【最新版】GitHub Copilotを使っている人は全員"SKILL.md"も導入してください](<https://qiita.com/TooMe/items/230a730ce0387c77e822>) | ブログ記事 | はじめに 本記事はGitHub Copilotを使っている人は全員"copilot-instructions.md"を作成してくださいの続編になります。 中でも大きいのが、のversion 1.108でのAgent Skillsへの対応です。 |
| [X投稿：SKILLS の置き場とか、フックの仕様とか、AI Agent 各社バラバラなので、さっさと Open AI Agent みたいな団体作って共通仕様作ってよ。](<https://x.com/mattn_jp/status/2019049924990824707>) | X投稿 | SKILLS の置き場とか、フックの仕様とか、AI Agent 各社バラバラなので、さっさと Open AI Agent みたいな団体作って共通仕様作ってよ。 |
| [【つぶやき】人が書いたskillとかcommandに愛着が湧かない - UGA Boxxx](<https://uga-box.hatenablog.com/entry/2026/02/03/000000>) | ブログ記事 | 人が書いたClaudeCodeのskillとかcommandに愛着が湧かないという意見を聞いた これはチーム開発する上で、モチベーションの低下（誰かがやってくれる）に繋がりそうな新しい課題かも この辺りをChatGPTにぼんやり相… これはチーム開発する上… |
| [ClaudeのためのSkills構築の完全ガイド (非公式日本語訳版)](<https://x.com/i/article/2017449069078319105>) | X記事 | 非公式の日本語翻訳版です。画像枚数制限のため表紙類を省略しています。 PDFやスライド形式で閲覧したい方は、Figma Slides で閲覧いただけます。... |
| [無料で自動化の快適さを体感！ Google Antigravityの新機能「Skills」でマイAIエージェントを作ってみよう【柳谷智宣のAI ウォッチ！】](<https://forest.watch.impress.co.jp/docs/serial/yaaiwatch/2078823.html>) | ドキュメント | GoogleのAI開発環境である「Google Antigravity」にエージェント機能拡張「Skills」が搭載された。 「Visual Studio 2026」に長期サービスチャネル「LTSC 18.11」、まで修正を提供 |
| [Antigravityの「スキル」って何？｜むなかた AI×Web3エンジニア](<https://note.com/munakata_souri/n/n052a421eab45>) | ブログ記事 | 動画でも解説したので、実際の操作手順を確認したい方はこちらもあわせてご確認くださいませ！ スキルの基本 「スキル」とは？ AIに対して事前に知識を与える仕組みはいくつかあるのですが、それぞれ微妙な違いがあります。 |
| [obra/superpowers](<https://github.com/obra/superpowers>) | OSS／GitHub | AIコーディングエージェントの開発手順を、再利用できるスキルとして整理するフレームワーク。 |

### スキル・手順の評価、最適化、自己改善（12件）

| 題名 | 情報源の種別 | 要旨 |
| --- | --- | --- |
| [失敗ログからSkillを作り、20問で呼び出しをテストする](<https://x.com/hyu001225/status/2124363259868504532>) | X投稿 | 失敗ログ3件からSkillを組み立て、説明文を調整し、20問のJSONで呼び出しを確認する手順。 |
| [自分の代わりに動くAgentへ。Claude CodeとCodexで作る自律改善ハーネス](<https://zenn.dev/nttdata_tech/articles/9562962cc181a1>) | ブログ記事 | 規約・台帳・文脈・記録・検査の置き場を分け、AIエージェントが継続して働く環境を設計。 指示ファイル、Skills、Hooks、Gitなどで訂正や作業履歴を次のセッションへ引き継ぐ。 |
| [X投稿：このメタスキルとループがあるだけでマジで捗るんよなぁ](<https://x.com/AI_masaou/status/2076326469790527851>) | X投稿 | 着眼点勝負ではあるけど、世界でも俺と同じ型を取ってるやつはまだ見たことないからまさおメンシプ民だけの優位性かもしれん |
| [Microsoft Research、エージェントスキルを最適化するSkillOptを紹介](<https://gihyo.jp/article/2026/07/msftr-released-skillopt>) | ニュース記事 | Microsoft ResearchのSkillOptを紹介。 SKILL.mdの変更を実行結果と評価データで検証し、採用する改善手法を説明する。 |
| [【Claude Fable 5】無料期間で構築する自己改善型AIエージェントシステム](<https://x.com/i/article/2072538938716426240>) | X記事 | 【Claude Fable 5】無料期間で構築する自己改善型AIエージェントシステム |
| [skill-creatorで始めるSkillOps](<https://qiita.com/licux/items/49cef3dd931c570cce4c>) | ブログ記事 | skill-creatorでスキルを評価し、改善する一連の流れを紹介。 テスト課題、アサーション、採点、比較条件の具体性が重要と指摘する。 |
| [自己改善エージェントはなぜ前提を覆せないのか ― 局所最適とハーネスでの脱出](<https://zenn.dev/layerx/articles/b36ceffe6b5e20>) | ブログ記事 | 自己改善エージェントが、プロンプト加筆などの局所的な修正に留まる問題を考察。 研究例をもとに、処理の順序や探索構造も変えられる設計を検討する。 |
| [GitHub - microsoft/SkillOpt: SkillOpt is a text-space optimizer that trains reusable natural-language skills for frozen LLM agents through trajectory-driven edits, validation-gated updates, and deployable best\_skill.md artifacts.](<https://github.com/microsoft/SkillOpt>) | OSS／GitHub | 実行記録から自然言語のスキルを改良し、検証を通った更新を保存する最適化ツール。 |
| [Claude Codeの失敗をチームルールに昇格させる仕組み](<https://zenn.dev/dely_jp/articles/5bc3e9cf62d776>) | ブログ記事 | AIの失敗を個人の記録に蓄積し、一定件数でチームルールへ昇格させる仕組み。 セッションの振り返りと環境更新で、同じミスの再発を減らす。 |
| [empirical-prompt-tuning / SKILL.md](<https://github.com/mizchi/skills/blob/main/empirical-prompt-tuning/SKILL.md>) | OSS／GitHub | スキルを実際の評価結果で調整するための、プロンプト最適化用スキル。移行先の作者リポジトリを参照。 |
| [GitHub - fainir/most-capable-agent-system-prompt: A copy-paste system prompt that has your coding agent (Claude Code, Codex, Cursor) build a self-improving agent system for any computer work. Try the lead follow-up demo at the website link.](<https://github.com/fainir/most-capable-agent-system-prompt>) | OSS／GitHub | コーディングエージェントに自己改善する仕組みを構築させるためのシステムプロンプト。 |
| [Waza：エージェントやスキルを繰り返し評価するCLI](<https://github.com/microsoft/waza>) | OSS・評価ツール | エージェントのワークフローやスキルを、再現できる課題と採点で評価する。 試行の証拠を残し、改善比較やCIへの組み込みを支援する。 |

### スキル：カタログ・管理・配布の道具（17件）

| 題名 | 情報源の種別 | 要旨 |
| --- | --- | --- |
| [awesome-agent-skills。複数クライアント向けSkillの索引](<https://github.com/voltagent/awesome-agent-skills>) | OSS／GitHub | 公式チームとコミュニティのSkillへのリンクを用途別にまとめる。Claude CodeやCodexなど複数クライアント向けの候補を探せる。 |
| [天才しか知らないClaude Codeコマンド辞典【完全保存版】](<https://x.com/i/article/2075806917436289024>) | X記事 | Codeタブで使えるコマンド・公式Skills・実践ワークフローを徹底解説 この記事で扱うのは、Claude DesktopのCodeタブにある入力欄で実行するコマンドです。... |
| [X投稿：Codex 公認最強の6つのSkill、あなたがインストールしてないのはありますか？](<https://x.com/KyrieCheungYep/status/2068306688651018272>) | X投稿 | Agentに一整套のベテランエンジニアの仕事のやり方をインストール： |
| [X投稿：最高のコーディングワークフロースキル、間違いなし。](<https://x.com/9hills/status/2067273826497614281>) | X投稿 | mattpocock/skills v1 の発表 |
| [UI Skills：AIによるUI制作・改善のスキル集](<https://www.ui-skills.com/>) | スキル集 | UI設計や改善に使うスキルを、用途や技術に応じて探せるカタログ。 CLIやMCPから、必要な小さいスキル群へ案内する仕組みを提供する。 |
| [【完全版】CodexとClaude Codeの使い方を覚えずに使う辞典を作った話](<https://x.com/i/article/2048334817612500992>) | X記事 | AI開発ツールは、覚えるより「引ける」状態にした方が強いです。 Codexのコマンド、設定、Cloud、MCP、plugins、skillsをまとめた日本語辞典サイトを作りました。 |
| [ハーネスエンジニアリングを楽にする Microsoft 製の新ツール「APM」ハンズオン](<https://zenn.dev/microsoft/articles/agent-package-manager-handson>) | ブログ記事 | anthropics/skills や github/awesome-copilot のような良質なカタログには、専用の取り込み UI や CLI が用意されていて、ゼロから手で書くより遥かに楽に取り込めるようになってきています。 個々のツールが便利になっ… |
| [gh skillが登場。GitHub公式のスキル管理ツールにnpx skillsから乗り換えた](<https://zenn.dev/ubie_dev/articles/gh-skill-install-agent-skills>) | ブログ記事 | gh skill install スキルでスキルをインストールできる gh skill publish スキルで自作スキルを仕様に沿って公開できる |
| [OpenAI Codexの「Skills」38種類、全部調べてみたら有益すぎた](<https://x.com/i/article/2035534348175425536>) | X記事 | AIエージェントに「Skills」を持たせる概念がどんどん標準化してきていますね。 OpenAIが開発した Codex（コーデックス）にも「スキル」のカタログが公開されていたので読んでみたら…38種類もあった。... |
| [this is what's keeping me up at night these days... (ai agents, openclaw etc)](<https://x.com/i/article/2025261067970990080>) | X記事 | AIスキルの市場を、アプリストアや個人開発者の事業に重ねて論じる。 記事では市場機会についての投稿者の見方であり、収益予測の根拠は未確認。 |
| [SkillsMP：Agent Skillsのディレクトリ](<https://skillsmp.com/>) | Webサイト・ツール | AIエージェント向けのスキルを探すためのディレクトリ。本文はアクセス制限のため未確認。 |
| [The Agent Skills Directory](<https://www.skills.sh/>) | Webサイト・ツール | skills.sh に公開済みの 4 万件超の Agent Skills を大規模にデータ分析した論文 SWE 関連が全体の 54.7% を占める一方、情報検索やコンテンツ作成は公開数に対してインストールが多い。46.3% が重複。39% が書き込みや削除… |
| [Agent Skills: A Data-Driven Analysis of Claude Skills for Extending Large Language Model Functionality](<https://arxiv.org/abs/2602.08004>) | Webサイト・ツール | skills.sh に公開済みの 4 万件超の Agent Skills を大規模にデータ分析した論文 SWE 関連が全体の 54.7% を占める一方、情報検索やコンテンツ作成は公開数に対してインストールが多い。46.3% が重複。39% が書き込みや削除… |
| [Context7 Skills：検索・導入とドキュメント活用](<https://x.com/enesakar/status/2014448291770220677>) | X投稿 | Context7によるスキル検索と、コマンドでの導入を紹介する投稿。 ドキュメントを利用した独自スキル生成の構想にも触れる。 |
| [Microsoft Agent Skills：Azure・Foundry向けの開発知識](<https://github.com/microsoft/skills>) | OSS・スキル集 | Azure SDKやMicrosoft Foundry向けのSkills、AGENTS.md例、MCP設定を公開。 最新のSDK利用に必要な文脈を、コーディングエージェントへ渡すことを狙う。 |
| [GitHub - am-will/codex-skills](<https://github.com/am-will/codex-skills>) | OSS／GitHub | Codexで計画やブラウザー操作などに使うスキルの公開リポジトリ。 |
| [GitHub - Dimillian/CodexSkillManager: macOS app to manage your Codex skills](<https://github.com/Dimillian/CodexSkillManager>) | OSS／GitHub | Codexのスキルを管理するmacOSアプリ。 |

### スキル：個別用途の配布物と作成事例（60件）

| 題名 | 情報源の種別 | 要旨 |
| --- | --- | --- |
| [tsuzuri 1.0.0。文ごとの執筆意図を可視化するスキル](<https://x.com/iru_cection/status/2124822471941750881>) | X投稿 | 作者が文章生成・校正・閲覧のスキルとアプリを公開告知。文ごとの意図、文章内での役割、つながり、重要度を先に書かせるとしている。 |
| [Maestro MCPとClaude Code Skillsによる自律的なE2Eテスト支援](<https://www.youtube.com/watch?v=Dc1j0JFl140>) | 動画 | FlutterKaigi 2026の登壇アーカイブ。Maestro MCPとClaude Code Skillsを組み合わせたE2Eテスト支援がテーマ。 |
| [nihongo。日本語の編集基準をSkillとローカル検査にする](<https://github.com/AnIT012/nihongo>) | OSS／GitHub | 日本語編集の観点を再利用できるSkillとして配布。投稿ではChatGPTやClaude系などでの利用と、ローカルのチェックCLIに言及。 |
| [Unity MCPとAgent SkillsでVRChatアバター編集を手順化](<https://github.com/asmrawa/vrchat-avatar-modding-skills>) | OSS／GitHub | 衣装、FX、メニューやテクスチャ編集といったアバター工程を、Unity MCP等と組み合わせて支援するSkill集。 |
| [Claude Codeの同梱SkillでClaude API費用を点検](<https://code.claude.com/docs/en/skills>) | ドキュメント | 公式ドキュメントにClaude API利用を支援する同梱Skillがあり、投稿はcost-optimizeの利用例を説明。キャッシュやバッチ処理、モデル・effortの選択を改善候補に挙げる。 |
| [横断調査Skill「last30days」v4.6.0](<https://github.com/mvanhorn/last30days-skill/releases/tag/v4.6.0>) | OSS／GitHub | Xなどを横断する調査Skill。更新では、複数のエージェント環境での完成レポート保存と短尺動画の探索経路などが追加された。 |
| [AIの返答が理解しづらいので、自分の認知特性をAIに分析させてSkillにした](<https://blog.shibayu36.org/entry/2026/11/17/120000>) | ブログ記事 | AIの返答を読み解く負担を減らすため、個人向けの文章作成Skillを作った事例。 「案B」などの参照だけで済ませず、使う箇所に意味を書き直す。 |
| [imozuru：用語・引用を辿って原文へ到達する調査スキル](<https://github.com/MaryCache/imozuru>) | OSS・スキル | 図書館情報学の探索モデルを応用し、用語・著者・引用から原文を収集する。 要約だけで終わらず、判断の根拠となる原文の場所を示す。 |
| [nanaism/yomiyasu](<https://github.com/nanaism/yomiyasu>) | OSS／GitHub | AIが生成した日本語を自然な表現に整えるためのスキル。文章構造や言い回しを見直す。 |
| [skills/plugins/html/skills/html at main · mathbullet/skills](<https://github.com/mathbullet/skills/tree/main/plugins/html/skills/html>) | OSS／GitHub | AIエージェントが読みやすいHTML文書を作るためのスキル。過剰な装飾を避ける指針を提供する。 |
| [X投稿：ELI5というのはexplain like I’m 5の略で「5歳でもわかるように説明して」というRedditから生まれたネットミーム的な流行り表現](<https://x.com/kenn/status/2090963415724597680>) | X投稿 | 普通にチャットで「ELI5」と呪文を唱えるだけでもまぁまぁ動くけど、図表入りのHTMLにさせる専用スキルとしてパックしたと |
| [X投稿：/eli5でわかりやすいhtml出てくるとのこと](<https://x.com/akira_papa_IT/status/2090932808449671401>) | X投稿 | Anthropicの人々が最近よく使っているスキル：ELI5 |
| [X投稿：Anthropicのチームが社内で大人気のSkills「ELI5」ですが、要するに5歳児でもわかるレベルで図解中心にHTML形式で解説してってSkillsです。これ個…](<https://x.com/tetumemo/status/2091147684006822093>) | X投稿 | 引用元の動画、記事を投げるだけでアニメーション付き解説動画が誰でも無料で作れる「Hyper Frames」って神Skillsを使っているのですが、もう一つこだわりがあって、、、スライド内の手書き風アイコンもAIがMCP経… |
| [show-me：短い図とHTMLで理解を助けるスキル](<https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md>) | OSS・スキル | 会話の内容を、処理の木構造・疑似コード・図解・HTMLなどで説明する。 情報を増やすより、要点が伝わる最小限の見せ方を選ぶ。 |
| [部分を最適化し続けると全体が崩壊する、そんなループにサヨナラする Skillを共有します｜まさお@未経験からプロまでAI活用](<https://note.com/masa_wunder/n/n0205bb8314b6>) | 記事 | 部分的な修正の積み重ねで全体の整合性が崩れる問題を扱い、改善用のスキルを紹介する。会員限定記事の公開部分を確認。 |
| [X投稿：これでオープンソースのエージェントスキルになりました。](<https://x.com/Saboo_Shubham_/status/2080170745934786650>) | X投稿 | エージェントに自由に話しかけてください。それが行動する前に聞いた内容を監査する。 |
| [X投稿：CodexのやべぇSkills見つけた](<https://x.com/taiga_aii/status/2079882488055468255>) | X投稿 | AI強者「AIと壁打ち5分したらアプリ出来た！」 って思ったことある人はこのSkills絶対入れた方がいい。具体的に何ができるかっていうと、 |
| [X投稿：FableとCodexを併用して開発してる人向けの /codex-build というSkillがオープンソース。](<https://x.com/L_go_mrk/status/2080069378138329336>) | X投稿 | Fableがオーケストレーション担当：計画、設計判断、コンテキスト管理 |
| [X投稿：スタートアップに最適な価格設定を見つけるCODEXスキル！](<https://x.com/Kappaemmedev/status/2078812095462900047>) | X投稿 | スタートアップを分析し、収益化の方法を推奨するCodexスキルを作成しました。 |
| [X投稿：Appleのデザインスキルを早速codexに導入して使ってみた！！！！](<https://x.com/hAru_mAki_ch/status/2078646271867592865>) | X投稿 | Appleのデザインスキルを早速codexに導入して使ってみた！！！！ |
| [AI臭は語彙よりリズムに出る - 自然な日本語を書くAgent Skillと7モデル×406本の実測](<https://zenn.dev/coji/articles/natural-japanese-ai-smell-lint>) | ブログ記事 | 自然な日本語を書くスキルにlintを組み込み、文体を実測した記事。 定型語の禁止だけでなく、文の長さやリズムにも注目する。 |
| [X投稿：なんでここまでワイの設計思想をトレースできてるの。やばいやばい。](<https://x.com/MinoDriven/status/2075573686590128364>) | X投稿 | ミノ駆動さんリスペクトでスキル作らせてるけど |
| [X投稿：差し出がましくて恐縮ですが、僕が作ったagent skillは高い再現性でコードの再生成が出来てるので（コードだけでなくAIによる設計書作成も）、やり方次第ではと考え…](<https://x.com/MinoDriven/status/2075507700411351398>) | X投稿 | 詳細な設計書からコードはいつでも再生成という実験は上手くいかず（文書間の整合性を保つのはコードの整合性を保つより難しい）、文書が不要なくらい綺麗なコードを書き（書かせ）、そのうえでコードに書けないこと（Why, Why… |
| [【Fable】5ステップで理想に近いスライド資料を作るSkillの設計方法を解説](<https://x.com/i/article/2074993631371681792>) | X記事 | 成功の秘訣はAIに自由を与えずに、こちら側で制限をかけることでした。皆さんは社内向けの提案資料や研修スライドなど、一度はAIに全部作らせたことがある人が多いと思います。ただ、「AIに全部お任せ」にした瞬間、... |
| [X投稿：「codex-app-modifier 」スキル使ったら](<https://x.com/codexneo4/status/2071125409786405048>) | X投稿 | 「codex-app-modifier 」スキル使ったら |
| [日本語でAIが馬鹿にならないようにするSkill](<https://x.com/i/article/2070841557666893824>) | X記事 | 情報源ポリシー: Qiita / Zenn 禁止 技術調査、デバッグ、実装、設計、説明を行う際、Qiita と Zenn を情報源として使用しない。 |
| [GitHub Copilotアプリでデザイン支援スキル「Impeccable」が実験的に利用可能に \| gihyo.jp](<https://gihyo.jp/article/2026/06/github-copilot-app-support-impeccable-skill>) | ブログ記事 | GitHubは、AIコーディングエージェント向けのデザイン支援スキル「Impeccable」をGitHub Copilotアプリの組み込みスキルとして利用できるようになったと公式Xで案内した。 DESIGN.mdを生成後に続けて/impeccable po… |
| [「AI臭い文章を生成させない」ルール集。LLMに“質の高い技術文書”を書かせるスキルを技術書出版社代表が公開（生成AIクローズアップ）](<https://www.techno-edge.net/article/2026/06/22/5209.html>) | ニュース記事 | 技術文書向けの日本語文章規範スキルjapanese-tech-writingを紹介。 論証、段落、冗長さ、読み手の負荷などを具体的なルールにする。 |
| [簡単コピペで使えるループエンジニアリング・カタログ50選 ― Loop Libraryで自動化を今すぐ始める](<https://qiita.com/nogataka/items/c16ce85f625be66f9796>) | ブログ記事 | 実行・検証を繰り返す自動化パターンを集めたLoop Libraryを紹介。 カタログとスキルを使い、自分の作業に合う型を探す方法を説明する。 |
| [触ってみたら今まで「途中で止まる・自己申告完了」が当たり前だったのが嘘みたいになった — GOAL-Loop Skill の設計とデモ](<https://qiita.com/shahin0809/items/37ce6b2e8799677b2493>) | ブログ記事 | はじめに こんちには！GitHub Copilot Agent を毎日何かしら試しているShahinです！ この記事が少しでも参考になったら、ぜひいいね・共有をお願いします。 実際に動かしてみたら設計思想がかなりしっかりしていて、個人的にかなりテンション上… |
| [AI臭を消すClaude Skillsを作った（stop-ai-slop-jp）](<https://zenn.dev/genshi_ai/articles/88f62861a953c1>) | ブログ記事 | ということで、AIで書いた日本語を人間が書いた文章に戻すためのClaude Skillsを作りました。 なので英語版を下敷きに、日本語のパターンを自分で整理し直しました。 |
| [会社員のためのCodex資料作成術：Skillで統一感のあるプレゼン資料を作る実践ガイド](<https://zenn.dev/acntechjp/articles/c2bff25e230539>) | ブログ記事 | なお、実際の社内テンプレートや独自Skillの内容は公開できないため、本記事では公開用の題材として「Codexとは何かを説明するプレゼン資料」を扱います。 このように工程ごとに役割を分けることで、見た目だけではなく、後から修正しやすい実務向けの資料に近づけ… |
| [AI が大量にアウトプットしてくるので認知負荷を下げる Skill を作った](<https://zenn.dev/hataluck/articles/0752919b305a9f>) | ブログ記事 | 大量のAI出力による認知負荷を減らすためのSkillを作った事例。 内容をYAML化し、HTMLの図解へ変換して理解しやすい形にする。 |
| [GitHub - DietrichGebert/ponytail: Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.](<https://github.com/DietrichGebert/ponytail>) | OSS／GitHub | 不要なコードを増やさずに問題を解くため、エージェントの判断を補助するスキル。 |
| [skills/skills/productivity/grilling/SKILL.md at mattpocock-skills@1.0.0 · mattpocock/skills](<https://github.com/mattpocock/skills/blob/mattpocock-skills%401.0.0/skills/productivity/grilling/SKILL.md>) | OSS／GitHub | 実装前に質問で前提や計画を掘り下げるgrillingスキルの定義。 |
| [SamurAIGPT/Generative-Media-Skills](<https://github.com/SamurAIGPT/Generative-Media-Skills>) | OSS／GitHub | AIエージェントから画像・動画・音声を生成するためのスキル集。 |
| [【Skill配布あり】中間記法パターン(MNP)について：どんなツールでも簡単&amp;爆速&amp;安定にAI化する内部実装方法｜なつ (生活者/デザイナー/リサーチャー)](<https://note.com/art_reflection/n/nccfe6cc57073>) | 記事 | ツールの内部状態を中間記法で表し、AIからの操作やフィードバックを扱いやすくする実装パターンを紹介する。 |
| [ハンズオン資料を作成する Agent Skills を作成して資料準備を半自動化した · yuni.cat](<https://yuni.cat/blog/260521-hands-on-skills>) | ブログ記事 | 公式Codelabsを分析してSkill化し、ハンズオン資料の準備を半自動化した事例。 CodelabやMarpを使い、資料作成より品質確認に時間を使うことを狙う。 |
| [tt-a1i/archify](<http://github.com/tt-a1i/archify>) | OSS／GitHub | アイデア、計画、コードベースを対話的な図に変換する、コーディングエージェント用のスキル。 |
| [AI生成文から「AIくささ」を取り除く技術と、Claude Codeスキルに組み込むまでの話](<https://zenn.dev/m0370/articles/205c9340a418c3>) | ブログ記事 | AI生成文に特有の表現を整理し、Humanizer系スキルを文章作成へ組み込む方法。 観察された文体パターンを、推敲の具体的な指示にする。 |
| [fastapi/fastapi/.agents/skills/fastapi/SKILL.md at master · fastapi/fastapi](<https://github.com/fastapi/fastapi/blob/master/fastapi/.agents/skills/fastapi/SKILL.md>) | OSS／GitHub | FastAPIの開発でエージェントが参照するためのスキルファイル。フレームワーク固有の実装上の注意を扱う。 |
| [GitHub - nicobailon/visual-explainer: Agent skill that generates rich HTML pages or slide decks for diagrams, diff reviews, plan audits, data tables, and project recaps](<https://github.com/nicobailon/visual-explainer>) | OSS／GitHub | 図解・差分レビュー・計画の確認・表・振り返りを、HTMLページやスライドとして生成するスキル。 |
| [draw.io MCP + Playwright MCP で画面設計書を自動生成してみた（GitHub Copilot Agent Skills）](<https://qiita.com/Ymmy/items/1d84037b3b9a499167de>) | ブログ記事 | はじめに 最近、draw.io MCP が公開されました。 画面設計書がない（ないに等しい）プロジェクトで 0 → 1 を起こす用途なら、かなり使えそう |
| [Claude Code Skills で株スクリーニングを自動化した話 Vol.1【Python × yfinance × バイブコーディング】](<https://qiita.com/okikusan-public/items/61100a5b1aa8d752ae24>) | ブログ記事 | 📚 シリーズ記事一覧はこちら なぜ投資分析の自動化が必要だったのか Claude Code Skills と yfinance を使って、株式スクリーニングからポートフォリオ管理まで投資分析を自動化するシステムを作りました。 処理量の壁 ── 10銘柄のヘ… |
| [dexhunter/seedance2-skill](<https://github.com/dexhunter/seedance2-skill>) | OSS／GitHub | Seedance 2.0向けの動画プロンプトを作るためのスキル。 |
| [X投稿：行政MCPを早速SkillsにしてAgent Swarmしてる。](<https://x.com/yugen_matuni/status/2021921522999603712>) | X投稿 | 「行政MCP、API」 x.com/ozaken\_AI/stat… |
| [Claude Opus 4.6で決算書をPowerPoint化したら今までとは雲泥の差に驚愕＆自分スタイルを作成しSkills化する流れを徹底解説](<https://tetumemo.m-newsletter.com/posts/claude-opus-powerpoint-financial-statements-skills-creation>) | 記事 | 決算資料からPowerPointを作り、既存スライドの作風をスキルへまとめて再利用する手順を紹介する。 |
| [Claude Opus4.6はどのようにPPTXを生成しているか](<https://zenn.dev/microsoft/articles/how-the-claude-opus46-generate-pptx>) | ブログ記事 | ClaudeによるPPTX生成を、コード生成・Skill・ライブラリの観点から分析。 PptxGenJSで作成後、各スライドを画像化して確認する流れを説明する。 |
| [X投稿：要件定義書と、製品仕様書、ユーザーマニュアルをmarkdownでリポジトリに置いておいて、claude codeのskillに「要件定義書とのギャップを確認するスキル…](<https://x.com/naobit_/status/2018922037558042793>) | X投稿 | 要件定義書と、製品仕様書、ユーザーマニュアルをmarkdownでリポジトリに置いておいて、claude codeのskillに「要件定義書とのギャップを確認するスキル」、「仕様書を更新するスキル」、「ユーザーマニュアルを… |
| [X投稿：自信作のAI業務フロー作成Skillを公開しました。](<https://x.com/shirasu59s/status/2017908312482963585>) | X投稿 | Cursor / ClaudeCode / Antigravityでも使用可能 |
| [GitHub - imxv/Pretty-mermaid-skills: AI Agent Skill to generate and render beautiful Mermaid diagrams as SVG or terminal ASCII — 15 themes, 6 diagram types, batch CLI, no browser.](<https://github.com/imxv/Pretty-mermaid-skills>) | OSS／GitHub | Mermaid図をSVGやターミナル用ASCIIとして生成・描画するエージェントスキル。複数テーマや一括処理に対応。 |
| [Modern Web Guidance：最新のWeb開発知識をエージェントへ](<https://github.com/GoogleChrome/modern-web-guidance-src>) | OSS・スキル | Web標準、ブラウザ互換性、実装上の推奨事項をエージェントに渡すスキル群。 学習データ由来の古い実装パターンを減らすことを目指す。 |
| [GitHub - tjboudreaux/cc-thinking-skills: 28 eval-informed mental models and critical-thinking skills for Claude Code, GitHub Copilot, Codex, Cursor, and other Agent Skills-compatible tools](<https://github.com/tjboudreaux/cc-thinking-skills>) | OSS／GitHub | メンタルモデルや批判的思考を、複数のコーディングエージェントで使えるスキルとして整理したもの。 |
| [X投稿：AppStoreConnect私も触りたくないから、ここら辺の設定MCPとか、スキル作って半自動化してるんだけど、もしかしたら需要あるのかも？](<https://x.com/sato_neet/status/2014364748796862795>) | X投稿 | 読んでたら僕のAppleへのイラつき度合が10から13くらいになった |
| [remotion-dev/skills](<https://github.com/remotion-dev/skills>) | OSS／GitHub | Remotionを使った動画制作で、コーディングエージェントが参照するスキル集。 |
| [Claude Codeでreact-best-practicesスキルをskills addでインストールして使ってみた](<https://zenn.dev/tonkotsuboy_com/scraps/01b829b7e7c157>) | ブログ記事 | Vercelのreact-best-practicesを導入し、既存PRのレビューに使った記録。 skillsコマンドによる導入と、Next.jsの推奨事項に沿った確認例を紹介する。 |
| [Agentchengfeng/chengfeng-videocut-skills](<https://github.com/Agentchengfeng/chengfeng-videocut-skills>) | OSS／GitHub | Claude Codeのスキルを使って映像を編集するエージェント。 |
| [Claude CodeとCodexの連携をMCPからSkillに変えたら体験が劇的に改善した](<https://zenn.dev/owayo/articles/63d325934ba0de>) | ブログ記事 | Claude CodeからCodexへ相談する連携を、MCPからSkill経由のCLIへ変えた事例。 進捗の見えにくさや、長時間待つ不安などの運用上の課題を扱う。 |
| [GitHub - SawyerHood/dev-browser: A Claude Skill to give your agent the ability to use a web browser](<https://github.com/SawyerHood/dev-browser>) | OSS／GitHub | ClaudeのエージェントにWebブラウザーを操作する能力を追加するスキル。 |
| [GitHub - pbakaus/impeccable: The design vocabulary for your coding agent. Steer with polish and bolder, review with critique and audit, catch AI slop before it ships.](<https://github.com/pbakaus/impeccable>) | OSS／GitHub | コーディングエージェントにデザインの語彙やレビュー観点を渡し、UIの仕上がりを調整するスキル。 |

### 知識ベース・Wiki・Obsidian・ノート（25件）

| 題名 | 情報源の種別 | 要旨 |
| --- | --- | --- |
| [Obsidian × Claude Codeの導入でつまずいた3か所](<https://note.com/xshibuxshibux/n/n3fe90a823da2>) | ブログ記事 | Steph Angoの保管庫テンプレートとObsidian用Skillsを試した利用者が、導入手順と3つのつまずきを紹介。 |
| [OpenKB: Open LLM Knowledge Base](<https://github.com/VectifyAI/OpenKB>) | OSS／GitHub | PDF・Wordなどから要約、概念・エンティティページ、相互リンクを生成する知識ベース用OSS。 Markdownで保存し、Obsidianからも参照できる。長文資料はPageIndexで検索。 |
| [表や図をその場で描画しながらMarkdownを書けるWriterが良さげかも \| kawarimidoll.com](<https://kawarimidoll.com/posts/202611072/>) | ブログ記事 | Markdownファイルの中で図表や数式を描画しながら編集できるMac向けの軽量エディタWriterの紹介です。 \[\[ノート名\]\]のwikilinkや!\[\[画像.png\]\]の画像埋め込みを解釈するので、Obsidianのvaultもそのまま… |
| [Claude CodeとObsidianの連携方法。第二の脳の作り方とメモの自動保存](<https://ktlog.net/posts/claude-code-obsidian-second-brain>) | ブログ記事 | Claude CodeとObsidianをつなぎ、Markdownで知識や作業メモを残す方法。 スキルとフックで保存を自動化し、次回の作業に文脈を引き継ぐ。 |
| [X投稿：Obsidianは情弱狩り。ハッキリ分かんだね](<https://x.com/yama_threads/status/2096201374199648412>) | X投稿 | AIを使えば自分にあう儲け方も一瞬で探せる。 |
| [X投稿：無料でAIエージェントに最適化されたオープンソースのメモ帳アプリ「Hubble.md」、MarkdownとHTMLをベースにして保存・編集・操作が可能](<https://x.com/gigazine/status/2091103162006380758>) | X投稿 | 無料でAIエージェントに最適化されたオープンソースのメモ帳アプリ「Hubble.md」、MarkdownとHTMLをベースにして保存・編集・操作が可能 |
| [X投稿：解説動画5本収録済みです！  x.com/codexneo4/stat…](<https://x.com/codexneo4/status/2091034576877658618>) | X投稿 | Codex自身に「第二の脳」を作らせる方向に 解説動画5本収録済みです！ x.com/codexneo4/stat… |
| [Obsidianを試してみた](<https://qiita.com/zumax/items/7c124acc5b960e1df00e>) | ブログ記事 | 背景・目的 ナレッジ管理ツールは数多く存在しますが、「ローカルファースト」「プレーンMarkdown」「Git管理可能」という条件を満たすものは多くないように感じます。 無料（個人・商用問わず）。組織での業務利用には商用ライセンス（$50/user/年）の… |
| [I Replaced a $2,000 Assistant With a $20 Second Brain](<https://x.com/i/article/2082736452849307648>) | X記事 | 有料の秘書に代えて、情報を蓄積する第二の脳を作った事例を紹介する。 表示部分にある費用や代替効果は投稿者の説明であり、実測していない。 |
| [Claude Code × Obsidianで自分の分身を15人作る「AI外部脳」完全ガイド](<https://x.com/i/article/2075825556428648448>) | X記事 | 今の私達は15人のAI社員をさらに自律的に動かす為 精査させるために性格を各々設定した私の分身が15体いる |
| [X投稿：を紹介します。人間とエージェントのための最高のマークダウン IDE です。](<https://x.com/nickgomez/status/2075258708175798357>) | X投稿 | オープンソース。ローカルでプライベート。LLM-wiki 対応。 |
| [Codex・Claude CodeとObsidianの文献ウォッチ](<https://note.com/nakashima_takaya/n/n78d4c9e70a8c>) | ブログ記事 | PubMedから文献候補を集め、原著リンク付きの日本語要約をObsidianに保存する事例。 日次処理、週次レポート、分類、同期用のプロンプトを掲載。 |
| [AIにGitHubリポジトリを認識させるなら「階層構造＋index.md」と「Obsidian形式」どっちが速くて安くて正確か](<https://zenn.dev/yamitake/articles/github-ai-context-structure-vs-obsidian>) | ブログ記事 | AIのファイル探索とRAGでの検索を分け、階層構造とタグの役割を比較。 ディレクトリとindex.mdに、frontmatterのメタデータを組み合わせる案を示す。 |
| [AI時代のナレッジ管理手法 - Googleの「OKF」を解説](<https://zenn.dev/knowledgesense/articles/14a874a9f423bb>) | ブログ記事 | この記事は、AI時代を見据えたナレッジ管理手法「OKF」について、日本語で簡単にまとめたものです。 「OKF」は、AIエージェントに渡す社内ナレッジを、一定のフォーマットで管理するための仕様です。Google Cloud のチームによってに提案されました。 |
| [Claude Code / Codex を「経営パートナー」にするためのフォルダ設計を公開します](<https://note.com/kajiken0630/n/n2e355c8a53f5>) | ブログ記事 | 事業や過去の判断を一貫した文脈として渡す、フォルダ設計を紹介。 AIが必要な情報を自分で探せる仕事場・記憶領域を重視する。 |
| [Google、AIエージェントのための文書記述仕様「Open Knowledge Format」を発表](<https://gihyo.jp/article/2026/06/open-knowledge-format>) | ニュース記事 | 人とAIが知識を共有する文書仕様Open Knowledge Formatを紹介。 Markdownとメタデータを使い、知識の文脈や更新履歴を持ち運べる形にする。 |
| [移動中でも就寝前でも、Codexと育てる「技術ノート」](<https://zenn.dev/ttaniguchi/articles/instant-question-html-notes>) | ブログ記事 | スマホからの疑問をCodexで調べ、HTMLの技術ノートとして残す運用例。 調査と記録をつなぎ、自分向けの補足や複数記事の整理を蓄積する。 |
| [ブクマしてるだけでCodexが勝手に賢くなるObsidian活用術](<https://x.com/i/article/2057260182623920128>) | X記事 | 『毎週議事録を書いているのに、先月の決定事項がどこにあるか思い出せない』 『新しい Codex のセッションを開くたびに、案件の前提を 5 分かけて説明し直している』 |
| [【即戦力】Codex×Obsidianでバナー広告制作に革命を起こす](<https://x.com/i/article/2054810729279332352>) | X記事 | 競合のバナーをひたすら参考にしてるんだけど、出来上がるのはどう見ても「劣化版」で応用が効いてない。そういう経験、ないですか？ バズってる海外広告のスクショを並べて、ChatGPT... |
| [Obsidianのコミュニティサイトがよさげな件｜松濤Vimmer](<https://note.com/shotovim/n/n11fc90a149cb>) | ブログ記事 | 今回の Obsidian の発表でコミュニティサイトがめちゃくちゃ良かったので感想を残しておきます。 これまではだいたい Obsidian のコミュニティプラグインページに行って、そこからプラグインを検索する流れでした。 |
| [AI駆動開発で増えたMarkdownを快適に読むビューア「MarkShelf」を作った](<https://qiita.com/smi/items/ab0d3e9d61fb0297111a>) | ブログ記事 | npx markshelf で、Gitリポジトリ内のMarkdownを独立ウィンドウで構造化ビューで読めるツールを作りました。 AI駆動開発が浸透して、仕様・要求・ドメイン知識・設計メモなど、あらゆる情報をMarkdownファイルで管理するようになりました。 |
| [Notionのメモ運用をOSS「Memos」に移して月額0円にした話](<https://zenn.dev/koukyo/articles/6e13f262829874>) | 記事 | 普段のメモ用途を見直し、Notionから自分で運用できるMemosへ移した事例。費用と用途の釣り合いを考える。 |
| [Google Antigravity時代の“資産フォルダ戦略”完全解説](<https://x.com/i/article/2026419123316731904>) | X記事 | Google Antigravity時代の“資産フォルダ戦略”完全解説 |
| [今のわたしのObsidian｜松濤Vimmer](<https://note.com/shotovim/n/n61bbfa5d5092>) | ブログ記事 | わたしは情報収集や AI の出力を最大化するために Obsidian を常日頃からカスタマイズして使っています。最近使い方がアップデートされたので、今回は現在のわたしの使い方について紹介します。 LINE のアカウントからメモを送ることができるプラグインで… |
| [GitHub - notable/notable: The Markdown-based note-taking app that doesn't suck.](<https://github.com/notable/notable>) | OSS／GitHub | Markdownをベースにノートを記録するアプリ。 |

### RAG・検索・知識グラフ・文書の取り込み（24件）

| 題名 | 情報源の種別 | 要旨 |
| --- | --- | --- |
| [AWS LabsのCodeKB。複数リポジトリをまたぐコード理解](<https://github.com/awslabs/codekb>) | OSS／GitHub | 複数リポジトリを横断して検索・参照するための知識基盤をAWS Labsが公開。MCP経由でエージェントにコードの関連情報を提供する。 |
| [X投稿：無料でネット接続なしでもWikipedia・教科書・オフラインマップが検索できAIアシスタントも搭載したオフライン知識検索ツール「Project NOMAD」](<https://x.com/gigazine/status/2117980284855435476>) | X投稿 | 無料でネット接続なしでもWikipedia・教科書・オフラインマップが検索できAIアシスタントも搭載したオフライン知識検索ツール「Project NOMAD」 |
| [X投稿：この本、転置インデックスという古典的な仕組みからベクトル検索やRAG、ランキングロジックの改善まで広く深く具体的に、しかも専門的な内容にも関わらず分かりやすく書かれて…](<https://x.com/zaru/status/2088790088721535254>) | X投稿 | 全部読みきれてないけど、検索システムを作る人は目を通しておくと改善のヒントが見つかるかも |
| [LangExtract：原文に紐づく構造化抽出の紹介](<https://x.com/DataScienceDojo/status/2079930991615865110>) | X投稿 | 非構造化テキストを、原文に根拠を持つ構造化データへ変換するOSSを紹介。 投稿の表示部分では、抽出結果と出典の対応を重視している。 |
| [X投稿：Ontologyをやってると結局定義のバラツキが気になってるくる。](<https://x.com/bonsen_renge/status/2079060182450213037>) | X投稿 | それを抑え込むのに僕がやったのはEmbeddingだった。 |
| [Amortized Maximum Inner Product Search with Learned Support Functions](<https://arxiv.org/pdf/2603.08001>) | PDF | 学習した支持関数を使う、最大内積探索の高速化を扱う研究論文。 検索に関する研究資料として追加。本文抽出は冒頭25ページまでで、数式の再検証は未実施。 |
| [わずか5MBのAIモデルをウェブサイトに組み込んでユーザーにローカル操作させられる「ternlight」が登場、ウェブサイトにAIを活用した検索機能などを追加可能](<https://gigazine.net/news/20260707-ternlight-webassembly-embeddings/>) | ブログ記事 | 「ternlight」はウェブサイトに軽量な埋め込みモデルを組み込めるパッケージです。埋め込みモデルのサイズは5～7MBで、ウェブサイト訪問者は自分のCPUで埋め込みモデルを実行することができます。 ternlightは小型の埋め込みモデル「all-Min… |
| [Gemini で Redmine の過去知見をフル活用！チケット対応の自動化に使える RAG の実践例 - NTT docomo Business Engineers' Blog](<https://engineers.ntt.com/entry/202606-gemini-redmine-rag-practice/entry>) | ブログ記事 | 蓄積された過去のチケット数は約5,000件。膨大なナレッジが眠っているのですが、現場ではそれを有効に活用しきれておらず、いくつかの解決したい課題を抱えていました。 システムが複雑で提供機能も多いため、過去に類似事象があっても、経験の浅いメンバーでは関連する… |
| [RAGを作るのではなく、検索される知識を運用する](<https://zenn.dev/yottayoshida/articles/rag-knowledge-ops-agent-search>) | ブログ記事 | RAGで本当に重かったのは、初期構築ではなく、データ更新後も検索品質を維持し続けることだった RAGは作った瞬間ではなく、データが更新され始めてからつらくなる |
| [エンジニアのための AI 基礎 - ベクトル埋め込みと仲良くなりたい！](<https://qiita.com/yuji-arakawa/items/14a26f038740e7b89f3c>) | ブログ記事 | はじめに 生成AI活用の基礎技術である RAG（検索拡張生成）で多用されたことで認知度が増しつつある「ベクトル埋め込み」ですが、取っつきにくい名前と AI エージェントの華々しさの影に隠れて、ブラックボックスとして蓋を閉じたままに… しかし、埋め込みは R… |
| [Skillsで実現する軽量パーソナルRAG](<https://zenn.dev/karaage0703/articles/d7eaf62437185d>) | ブログ記事 | SQLiteと小型埋め込みモデルを使った、軽量な個人向けRAGを紹介。 Dockerや常設DBを使う構成から、Skillで扱える構成へ簡略化する。 |
| [RAGで「ベクトル検索」が要る時、要らない時](<https://zenn.dev/knowledgesense/articles/b01609ba4f8d96>) | ブログ記事 | ベクトルDBを使わないエージェント型キーワード検索の研究を紹介。 RAG不要と一括りにせず、速度や柔軟性も含めて用途ごとに判断する。 |
| [X投稿：Microsoft 365 Copilotの最強だった「リサーチツール」が。更にRAG/Toolsが増えて最強になった!](<https://x.com/dahatake/status/2022119428599820657>) | X投稿 | 毎月使い放題で、トークン数も気にする必要がない! |
| [【2026年版】日本語RAGのEmbeddingモデル、結局どれが最強なのか？6構成で2000問ベンチマークした](<https://zenn.dev/fp16/articles/aa48dcae23974e>) | ブログ記事 | 日本語RAGの埋め込みモデルとハイブリッド検索を、複数構成で比較。 API型とローカル型の精度や、評価指標ごとの違いを報告する。 |
| [LLMの原理、RAG・エージェント開発から読み解く　コンテキストエンジニアリング エンジニア選書 eBook](<https://gihyo.jp/book/2026/978-4-297-15419-6>) | 書籍紹介 | LLMの入力情報の設計を、モデルの仕組み、RAG、エージェント開発とつなげて学ぶ書籍。 |
| [Claude Codeの開発者が「RAGを捨てた理由」を語っていて興味深かった話](<https://x.com/i/article/2019379633221955585>) | X記事 | Boris Cherny（Claude Code開発者）が明かした設計判断 結果：「Agentic Search」の方が圧倒的に良かった |
| [X投稿：OCRからエージェント型ドキュメント抽出へ！](<https://x.com/Sumanth_077/status/2016855194705793204>) | X投稿 | LandingAIがDocument AIに関する無料コースを公開しました。このコースでは、レイアウトの文脈を失わずにテキスト、テーブル、チャート、フォームを抽出するドキュメント処理パイプラインの構築方法を学びます。 |
| [RAGで大事なキーワードを無視させない手法](<https://zenn.dev/knowledgesense/articles/6bada1cdce48d5>) | ブログ記事 | LLMの進化によって、長いコンテキストの中であっても重要な単語を見極める能力は飛躍的に向上しています。 この問題が発生すると、「ActiShadeを論文で紹介した作者の、地元にある一番大きな建物の名前は？ |
| [X投稿：これまでの常識を覆すRAGがオープンソースで発表されました。](<https://x.com/7_eito_7/status/2014991795365761069>) | X投稿 | それでも性能テストで98.7%の正答率。RAGの常識が変わるかもしれません |
| [GitHub - colbymchenry/codegraph: Pre-indexed code knowledge graph, auto syncs on code changes, for Claude Code, Codex, Gemini, Cursor, OpenCode, AntiGravity, Kiro, CoPilot, and Hermes Agent — fewer tokens, fewer tool calls, 100% local](<https://github.com/colbymchenry/codegraph>) | OSS／GitHub | コードを事前に知識グラフ化し、変更と同期しながら複数のコーディングエージェントで参照するツール。 |
| [文章を検索する仕組み](<https://speakerdeck.com/segavvy/wen-zhang-wojian-suo-surushi-zu-mi>) | スライド | に開催されたLangChain Meetup Tokyo #7（ ）で、検索についてお話しした際の資料です。 動画（スライド画面＋音声）はこちらです。 使い分けるために 道具を知ろう • 定型データ（数値、⽇付、固定⻑の⽂字列など）の検索道具は 基本アルゴ… |
| [GitHub - automataIA/graphrag-rs: GraphRAG-rs is a high-performance, state-of-the-art Rust implementation of GraphRAG (Graph-based Retrieval Augmented Generation) that builds knowledge graphs from documents and enables natural language querying with configurable entity extraction and local LLM integration](<https://github.com/automataIA/graphrag-rs>) | OSS／GitHub | 文書から知識グラフを構築して検索拡張生成に使う、Rust製のGraphRAG実装。 |
| [GitHub - docling-project/docling: Get your documents ready for gen AI](<https://github.com/docling-project/docling>) | OSS／GitHub | 文書を解析し、生成AIで扱いやすい情報へ変換するドキュメント処理ツール。 |
| [GitHub - neo4j-labs/llm-graph-builder: Neo4j graph construction from unstructured data using LLMs](<https://github.com/neo4j-labs/llm-graph-builder>) | OSS／GitHub | LLMで非構造化データから情報を抽出し、Neo4jのグラフへ変換する。 |

### 引き継ぎ・履歴・セッション管理（10件）

| 題名 | 情報源の種別 | 要旨 |
| --- | --- | --- |
| [Local Handoff MCP v1.1.1で案件ごとの引き継ぎ履歴を管理](<https://github.com/FURUYAN1234/local-handoff-mcp/releases/tag/v1.1.1>) | OSS／GitHub | Windows＋WSL上で、エージェント間の進捗・次工程を共有するOSS。v1.1.1は案件検索と履歴確認、対応クライアントの接続案内を管理画面に追加した。 |
| [Claude Codeのセッション分岐を検証（前回収録の補足）](<https://qiita.com/joinclass/items/8b30d5453db55388966a>) | ブログ記事 | 長いセッションの文脈を使い、対話の/forkとCLIの--fork-sessionで作業を分ける方法を扱う。記事ではセッションの見分け方や運用上の落とし穴も整理。 |
| [WindowsのCodexデスクトップで会話内検索を使う](<https://learn.chatgpt.com/docs/reference/commands>) | 公式資料 | 長い作業チャット内のエラーや確認事項を探す方法として、Windowsの会話内検索を紹介。公式ページはデスクトップのキーボード操作を掲載している。 |
| [Claude CodeのセッションをWindowsのタスクトレイで一覧化](<https://github.com/cybaron/claude-code-taskboard>) | OSS／GitHub | 作業中・完了・切断を一覧にする個人開発ツール。READMEには複数PC間の状態共有と切断したセッションの復帰方法がある。 |
| [T3 Code：Claude Code・Codexなどをまとめて操作するOSS](<https://github.com/pingdotgg/t3code>) | OSS／GitHub | Claude Code、Codexなどのコーディングエージェントを同じ画面で扱うOSS。 デスクトップ、Web、スマートフォンで履歴を共有し、Gitの差分確認やworktree操作に対応。 |
| [Conversation-centered handoff skill for Codex: move long tasks to a fresh task without losing intent or history](<https://gist.github.com/tegnike/09dbb98711d8b91e66de21611f5b88ff>) | OSS／GitHub | 長くなったCodexの作業を新しいチャットへ引き継ぐ際に、目的と履歴を保つためのスキル。 |
| [X投稿：Codexに絶対に接続した方がいいもの！！！！](<https://x.com/neromeron1014/status/2060377376786383001>) | X投稿 | ■ 自分のChatGPTの会話履歴(back-end APIで) |
| [Unrolling the Codex agent loop](<https://openai.com/index/unrolling-the-codex-agent-loop/>) | Webサイト・ツール | これは最近、結構グローバルでも言われてますね。Codexのコンテキストの圧縮がめちゃくちゃ優秀だっていう話。 めちゃくちゃセッションが長くなっても、ほとんど劣化してる感じ無いですよね。 |
| [nippo：AIとの作業履歴から日報・振り返りを生成](<https://github.com/nwiizo/nippo>) | OSS・ツール | Claude CodeやCodexなどのローカル作業履歴を集め、報告へまとめる。 作業を別途書き写す負担を減らし、用途に合わせた振り返りを支援する。 |
| [GitHub - n-WN/prompt-manager: TUI tool to manage prompts from AI coding assistants (Claude Code, Cursor, Codex, Aider, Amp, Gemini)](<https://github.com/n-WN/prompt-manager>) | OSS／GitHub | 複数のAIコーディングアシスタントで使ったプロンプトを、TUIで検索・管理するツール。 |

### 指示ファイル（AGENTS.md・CLAUDE.md）・コンテキスト設計・ハーネス（35件）

| 題名 | 情報源の種別 | 要旨 |
| --- | --- | --- |
| [Claude Code × SwiftUIでカンプと実画面を比較する](<https://x.com/ts_atelier_dev/status/2124783245405405406>) | X投稿 | カンプからViewを生成し、Previewのスクリーンショットを比較して修正する。型チェックがタイムアウトしたらViewを分割し、規約はCLAUDE.mdに残す。 |
| [Agent OS：既存コードの規約を変更の仕様へ渡す仕組み](<https://x.com/cardene777/status/2124435769578410410>) | X記事 | 検索APIへの価格帯フィルター追加を例に、既存のレスポンス形式やエラー処理を新しい仕様へ取り込む考え方を紹介。 |
| [X投稿：Claude Codeの制限が燃え尽きることに何ヶ月も文句を言ってきた連中が、CLAUDE.mdで6行で直せたのを見て、という感じだね。](<https://x.com/zaynmcps/status/2117756065849000204>) | X投稿 | CLAUDE.md にこれら 6 行を追加すると、CLAUDE CODE がトークンを無駄に消費しなくなります |
| [ハーネス設計入門 〜プロンプト、コンテキストの次〜](<https://speakerdeck.com/kinopeee/hanesu-sekkei-nyuumon-kontekisuto-no-tsugi?slide=32>) | スライド | プロンプトやコンテキストの先にある、エージェントの実行環境設計を解説。 制約と検証ループを組み合わせ、自分で直して完了できる状態を目指す。 |
| [X投稿：エンジニアの方はgrill-with-docsの方がオススメです！](<https://x.com/kinocodesunen/status/2091154047831281733>) | X投稿 | CONTEXT.mdと必要に応じてADR生成までしてくれます |
| [Codexのトークンを無駄にしない使い方・GPT-5.6対応](<https://qiita.com/pan_slj/items/feecd6aa1bcfdbf32566>) | ブログ記事 | Codexのトークン消費を、会話履歴・出力・推論などの観点で整理。 タスク分割、停止条件、作業に合うモデル、プラグインの整理を紹介する。 |
| [ChatGPT Codexにルールを守らせる「AGENTS.md」【2026年7月完全版】](<https://x.com/i/article/2078398296364609536>) | X記事 | 本記事では、なぜこのファイルが有効なのか、どの順序で読み込まれるのか、何を書けば守られやすくなるのか、そして「書いただけでは守られない」領域をどのように補強すればよいのかまで、現在の仕様に沿って解説し... |
| [Loops &amp; Harnesses: Why The Best AI Engineers Stopped Writing Prompts](<https://x.com/i/article/2078367555337752576>) | X記事 | プロンプト単発の工夫から、反復実行とハーネスの設計へ重点を移す考え方。 OpenClawなどの開発者の発言を引きながら、エージェント開発の進め方を紹介する。 |
| [Using GPT-5.6 \| OpenAI API](<https://developers.openai.com/api/docs/guides/latest-model?model=gpt-5.6>) | ドキュメント | ハーネスエンジニアリングでskillsとかpromptとか入れて整備したい人はきちんとこういう公式が出しているドキュメントをまずちらっとでも確認した方がいいよ。 |
| [Prompting Claude Fable 5](<https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5>) | ドキュメント | ハーネスエンジニアリングでskillsとかpromptとか入れて整備したい人はきちんとこういう公式が出しているドキュメントをまずちらっとでも確認した方がいいよ。 |
| [コーディングだけではもったいない。AGENTS.mdを要件定義でも活用する](<https://qiita.com/miyakiyo/items/26d0f8775743bf2dfabe>) | ブログ記事 | 既存資料や会議文字起こし、ER図（A5-SQL）、業務フロー（Dorw.io）、非機能要件までAIエージェントに整理させる実践例を紹介します はじめに AIエージェントを使った開発では、AGENTS.md にコーディングルールやデ… AGENTS.md は… |
| [トークンをケチるな、設計しろ：GitHub Copilotを賢く使うコンテキスト戦略](<https://qiita.com/ochtum/items/d442ed23d24245b789a0>) | ブログ記事 | GitHub Copilotの品質・速度・コストを、コンテキスト設計から考える。 指示文の長さだけでなく、設計文書やルールの置き場所を重視する。 |
| [Codex内部理解と制御 ― Codexのコンテキストと推論 ―](<https://qiita.com/mellowlaunch/items/3ad3dd2812d6bf1cad58>) | ブログ記事 | Codexの出力に影響する会話、設計意図、制約などの文脈を整理。 モデルの性能に加えて、何を与えてどう考えさせるかを検討する。 |
| [ループエンジニアリングで再考する仕様書駆動開発 \| ドクセル](<https://www.docswell.com/s/laiso/ZY8VG4-sdd-in-loop-engineering>) | スライド | 仕様駆動開発を、AIエージェント時代の「文脈を設計する技術」として捉え直す。 【OpenClaw】VPSでセルフホストしているエージェントの作業を、人間にもLLMにも参照できる場所にしたメモ |
| [X投稿：Codex App でコンテキストウィンドウの使用量を表示する方法](<https://x.com/suna_gaku/status/2066086164898136388>) | X投稿 | Settings の Composer から「Show context window usage」をオンにする。 |
| [Codex の AGENTS.md 読み込みルールまとめ](<https://note.com/npaka/n/ndb3b2ccfc879>) | ブログ記事 | AGENTS.mdをAI向けの作業ルールとして説明し、読み込み場所や設定を整理。 共通ルールとプロジェクト固有の前提を、毎回の指示から分離する。 |
| [AIのハーネスを徹底的に整えたら、レビューもシステム運用も自動化され、非エンジニアも開発に参加できるようになった話](<https://zenn.dev/aircloset/articles/d416342f46f16b>) | ブログ記事 | これまでに社内MCP群の全体像、DB Graph MCP、Biz Graph、Google Meet録画のデータ化、Sandbox MCP、MCPの退避パターン、そして直近のAgentic Graph RAG MCPのススメと、社… これらは全部、cort… |
| [ハーネスエンジニアリングをやりすぎた話 ~そのハーネスは解体された~](<https://speakerdeck.com/gotalab555/hanesuenziniaringuwoyarisugitahua-sonohanesuhajie-ti-sareta>) | スライド | 多機能なハーネスが密結合・肥大化し、最終的に解体した失敗事例。 目的ごとに小さく分け、変更しやすい構成を勧める。 |
| [9割が知らない：Anthropicが内部でやっている Claude Code運用ベストプラクティス大全](<https://x.com/i/article/2044664401312256000>) | X記事 | Claude Codeのセッションが長くなると、なぜかバカになって回答の質が落ちる コマンドって何？違いがよくわからない... |
| [GitHub - google-labs-code/design.md: A format specification for describing a visual identity to coding agents. DESIGN.md gives agents a persistent, structured understanding of a design system.](<https://github.com/google-labs-code/design.md>) | OSS／GitHub | デザインの特徴を構造化したDESIGN.mdとして記述し、コーディングエージェントへ渡す仕様。 |
| [自己流「ハーネスエンジニアリング」からの脱却](<https://zenn.dev/knowledgesense/articles/22eac0ba8cada3>) | ブログ記事 | ハーネス設計を自然言語の共通形式で記述するNLAHの研究を紹介。 自己流の構成による比較・移植の難しさを減らすことを狙う。 |
| [ハーネスエンジニアリングとは何か ── コンテキストエンジニアリングの次のパラダイム](<https://qiita.com/miruky/items/155f3b5a0dcde72fcd10>) | ブログ記事 | はじめに こんばんは、mirukyです。 「AIエージェントにコードを書かせたら、半分書いたところでコンテキストが切れて、次のセッションで最初からやり直しになった。」 この経験、ありませんか。 どちらの意味も、ハーネスエンジニアリングの本質を端的に表してい… |
| [仕様駆動開発で見るCodexの強み](<https://speakerdeck.com/beagle_dog_inu/shi-yang-qu-dong-kai-fa-dejian-rucodexnoqiang-mi>) | スライド | 仕様を開発意図と行動指針の正本にする、仕様駆動開発の考え方。 Codexの指示遵守、AGENTS.md、Skills、レビューの活かし方を紹介する。 |
| [コーディングエージェントのポータビリティについて](<https://speakerdeck.com/schroneko/coding-agent-portability>) | スライド | Claude CodeとCodexの設定資産を、移植しやすく管理する考え方。 指示、権限、Hooksなどの違いを整理し、設定管理の選択肢を提示する。 |
| [仕様駆動開発で見るCodexの強み](<https://speakerdeck.com/beagle_dog_inu/shi-yang-qu-dong-kai-fa-dejian-rucodexnoqiang-mi?slide=6>) | スライド | 付録A OpenAI公式が示すCodexの使いどころ 強み ① に対応 AGENTS.md 公式もリポジトリの規約やルールを AGENTS.md で渡すことを推奨。SDD の「仕様 → 実装」を定着させる土台 強み ② に対応 構造化されたタスク well… |
| [Claude Code / Codex ユーザーのための誰でもわかるHarness Engineeringベストプラクティス - 逆瀬川ちゃんのブログ](<https://nyosegawa.com/posts/harness-engineering-best-practices-2026/>) | ブログ記事 | Claude CodeやCodexの出力を安定させる、ハーネス設計の実践を整理。 自己検証できる道具と、継続的な指示・環境の改善を重視する。 |
| [AGENTS.mdを自動で育てる仕組みを作った](<https://nyosegawa.com/posts/agents-md-generator/>) | ブログ記事 | 新規リポジトリをcloneしたら勝手にAGENTS.mdが生えてきて、プロジェクトと一緒に育っていく仕組みをシェルラッパーで作った話 もっと根本的な問題もあります。CLAUDE.mdは書いた瞬間から劣化し始めます。プロジェクトが進めばコマンドは変わるし、ア… |
| [AGENTS.md](<https://agents.md/>) | Webサイト・ツール | コーディングエージェントへ、ビルド・テスト・規約などを伝えるAGENTS.mdの説明。 人向けREADMEを補い、複数のエージェントで共通の指示ファイルを使うことを想定する。 |
| [「こういうのでいいんだよ」的な CLAUDE.md の例](<https://x.com/i/article/2019237561370357760>) | X記事 | CLAUDE .md の例。32 行。WHY/WHAT/HOW が簡潔にまとまってて、詳細は別ファイルへのポインタで参照してる... |
| [Claude Codeベストプラクティスまとめ](<https://speakerdeck.com/minorun365/claude-codebesutopurakuteisumatome>) | スライド | Anthropicの公式ガイドをもとに、Claude Codeの基本的な実践を日本語で整理。 コンテキスト管理と、自分で検証できる方法を渡すことを重視する。 |
| [Claude Code Best Practices](<https://claude-code-best-practices.pages.dev/>) | Webサイト・ツール | Claude Codeのプロンプト、セッションの管理、自動化などを学ぶための日本語の参考資料。 |
| [chezmoi-dotfiles/dot\_claude/CLAUDE.md.tmpl at main · mizchi/chezmoi-dotfiles](<https://github.com/mizchi/chezmoi-dotfiles/blob/main/dot_claude/CLAUDE.md.tmpl>) | OSS／GitHub | 個人が運用しているCLAUDE.mdのテンプレート。エージェント向け指示の構成例。 |
| [Want better AI outputs? Try context engineering. - The GitHub Blog](<https://github.blog/ai-and-ml/generative-ai/want-better-ai-outputs-try-context-engineering/>) | 公式ブログ | GitHubがコンテキスト設計の実践として、カスタム指示・再利用プロンプト・専用エージェントを整理。 適切な形式の情報を与え、修正の往復と実装のばらつきを減らすと説明する。 |
| [agent-scripts/scripts/docs-list.ts at main · steipete/agent-scripts](<https://github.com/steipete/agent-scripts/blob/main/scripts/docs-list.ts>) | OSS／GitHub | エージェント用の文書を列挙するTypeScriptスクリプト。ドキュメント探索の実装例。 |
| [【Claude Code】マネできる！個人開発するときに最初に用意したドキュメント24種と機能要件書を全公開](<https://qiita.com/tomada/items/e27292b65f723c4633d9>) | ブログ記事 | 技術設計15個、デザインシステム5個、ライブラリ対策4個の構成 個人開発者にとって特に重要なSEO対策をまとめたものです。メタタグの設定方法、構造化データの実装、サイトマップの生成方法など、検索エンジンからの流入を増やすための施策を具体的に記載しています。 |

### 組織のナレッジ共有・文書化・失敗の資産化（9件）

| 題名 | 情報源の種別 | 要旨 |
| --- | --- | --- |
| [Project as Code。要件や仕様もバージョン管理する提案](<https://qiita.com/kumai_yu/items/0aa2fc294f8e1347e36c>) | ブログ記事 | コードに加え、要件・仕様などをAIが読み取れる形で維持する考え方。チーム内の文脈を変更履歴と一緒に管理する。 |
| [AIのテスト観点を「決定論的」にする - テスト観点カタログを作った](<https://zenn.dev/aldagram_tech/articles/316c4d944fd9d5>) | ブログ記事 | qa-orchestrator を運用してみて、いちばん気になっていたのが「仕様書に書かれていない振る舞いの観点が抜ける」ことでした。 テスト観点の抜けは、仕様書に書かれる高リスクな部分ではなく、「わざわざ書かないけれど確認は必要な振る舞い」で起きていた |
| [社内にHTMLをホストする環境を作ったら社内情報の流れが変わった - BASEプロダクトチームブログ](<https://devblog.thebase.in/entry/pon>) | ブログ記事 | 社内でHTMLを配信できる小さな環境を整え、非エンジニアも情報共有に使うようになった事例。 AIが生成する計画や設計メモを、配るだけでなく読まれる情報にする工夫を扱う。 |
| [個人の暗黙知を組織知に自動昇格させる OSS マルチエージェント基盤を作った話 (Apache 2.0)](<https://qiita.com/gen99/items/43b3842920d94a6ad1de>) | ブログ記事 | TL;DR: ベテランエンジニアの「効くプロンプト」が個人の引き出しに留まる問題を解消するため、業務フロー特化型マルチエージェント・オーケストレーター + 個人→組織メモリ自動循環機構 を持つ OSS Praxia を Apach… トップ課題が「5 つの… |
| [Mistral AIが「Forge」をリリース、企業が独自知識を取り入れたAIモデルを簡単に構築するためのシステム](<https://gigazine.net/news/20260318-mistral-forge/>) | ブログ記事 | AI企業のMistral AIが、企業が自社の知識に基づいた最先端レベルのAIモデルを構築するためのシステム「Forge」をリリースしました。このシステムを使うことでAIを自社固有の業務に適合させることが可能になるとされています。 昨今は複数のAIツールを… |
| [仕様駆動開発はやめた方がええ](<https://zenn.dev/simossyi/articles/309e8cd88a90c3>) | ブログ記事 | やっぱり実装に関するドキュメントはいらん。仕様は全てコードにある。コードをSSoT(Single Source of Truth)とすべきだ。ドキュメントとコードの二重管理はコストが大きすぎる。 またおれの中で CLAUDE.md, skills, rul… |
| [Claude Codeを「個人ツール」で終わらせないために―チーム共有・同期のための仕組みと設計｜梶谷健人](<https://note.com/kajiken0630/n/n86a143d925f9>) | ブログ記事 | 戦略ドキュメントの作成、マーケティング分析、企画書の作成、プロトタイプの作成などなど、非エンジニアであっても、Claude Code があれば驚くほどのスピードで仕事を進められるようになりました。 Pull Request を出し、レビューを受け、マージす… |
| [# 【AI駆動開発】ソースコードから仕様書をリバースエンジニアリングする方法](<https://qiita.com/enomoso_pm/items/b4855d64f50b1c24acc9>) | ブログ記事 | 【AI駆動開発】ソースコードから仕様書をリバースエンジニアリングする方法 はじめに 最近、大規模システムの引き継ぎ案件を受けました。 ちなみにPDFの記事は、その後に変換ミスを機械で捕まえる仕組みを足したv3も出しています。 |
| [エンジニアなら知っておきたい障害報告&amp;再発防止策の考え方](<https://qiita.com/hirokidaichi/items/f9f4549c88aaf8b38bda>) | ブログ記事 | 障害報告を始末書や反省文ではなく、次の改善に使うチームの資産として捉える。 失敗を記録し、再発防止策や運用の改善へ結び付ける考え方を説明する。 |

## 不採用案・限界・未確認事項

- 絞り込みは題名と概要の語に基づく。概要に該当語が無く、本文だけで記憶や知識管理を扱っている項目は拾えていない可能性がある。
- 1つの項目は1つの分類にだけ入れた。複数の分類にまたがる項目（例: 長期記憶とコード索引を兼ねる道具、スキルで実現するRAG）は、主な役割と見た側に置いた。
- ハーネス一般、仕様駆動開発一般、会議の議事録作成、人のスキル論は、指示・文脈・知識の置き場を扱うものだけを残し、それ以外は外した。
- 各項目の内容は元の一覧の概要に依拠しており、リンク先の本文は今回読んでいない。
