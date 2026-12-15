# GBrain導入計画の整理と導入実施

- 番号: A-2
- 種別: セッション（Codex）
- テーマ: 01

## 依頼と狙い

利用者は、公開されている知識基盤ツール GBrain（garrytan/gbrain）を Codex Desktop に接続し、過去の設計理由・障害調査・判断を Codex が検索できるようにしたいと考えた。最初の依頼は「下記に記述されている手順を参考にGBrainを導入してください。まずは導入前に計画を整理してください。まだ作業は始めないでください。」であり、別のAIとの対話で得た導入案（5段階構成）を貼り付けて渡している。

狙いは「Codexが過去知識を忘れない」状態を作ること。最初から全自動化はせず、検索・要約・判断記録から始めるという前提が、貼り付けられた案の時点で置かれていた。

## 経過

### 1. 利用者が貼り付けた導入案（計画の出発点）

構成イメージ:

```text
Codex Desktop
 ├─ AGENTS.md
 ├─ skills/
 ├─ project docs
 ├─ roadmap
 ├─ blueprint
 └─ MCP Client
        ↓
     GBrain MCP Server
        ↓
   PostgreSQL + pgvector
        ↓
 knowledge graph / memory / episodic logs / decision history
```

「全部自動化」より、検索・要約・decision 記録から始めた方が安定する、という前置きが付いていた。段階は次の5つ。

| 段階 | 名前 | 中身 |
|---|---|---|
| Phase 1 | 軽量Brain化（最重要・必須） | Codex が読む知識置き場を1か所に統一し、Markdown で蓄積する |
| Phase 2 | GBrain用DB | Docker で PostgreSQL + pgvector（`pgvector/pgvector:pg16`）を立てる。目的は embedding 検索、relation 検索、memory indexing。この段階ではグラフの完全運用は不要で、Markdown の索引化・embedding 化・意味検索だけ |
| Phase 3 | GBrain MCP Server 導入 | Codex → MCP → GBrain の構成にし、「brain search」「decision lookup」「related incident」「similar architecture」を Codex から呼べるようにする |
| Phase 4 | ingestion 自動化 | commit message、PR、roadmap 更新、障害ログ、会議メモ、戦略の結果、バックテスト結果を自動取り込み。例: git commit → hook → decision 抽出 → GBrain へ保存 |
| Phase 5 | knowledge graph 化 | プロジェクトと技術・不具合・スキル・判断・障害を関係（uses / related_bug / related_skill / decision / incident）で結び、「過去の似た問題」「関連スキル」「設計意図」「影響範囲」を横断検索する |

Phase 1 の推奨フォルダ構成（プロジェクト名は役割名に置き換えた）:

```text
brain/
 ├─ projects/
 │   ├─ <表計算操作ツールのプロジェクト>/
 │   ├─ <取引モデルの研究プロジェクト>/
 │   └─ <株式分析のプロジェクト>/
 ├─ decisions/
 ├─ incidents/
 ├─ skills/
 ├─ architecture/
 ├─ experiments/
 ├─ prompts/
 └─ glossary/
```

ここに蓄積するものとして挙げられたのは、phase ごとの質問、設計理由、障害調査、COM 関連の問題、取引の検証、戦略比較、相場局面の分析、Codex の使い方のコツ。既存の `docs/decisions`、`blueprint`、`roadmaps`、`AGENTS.md`、`skills` を brain 配下へ論理リンクすると強い、とされた。

Phase 3 の利用イメージ: 利用者が「以前の多重起動問題を参考に修正して」と頼むと、Codex が `gbrain.search("...")` を呼び、過去の障害と修正履歴を取得してから実装修正する。これで「記憶喪失」が減る、という説明。

「最初にやるべき」4点:

1. brain リポジトリを作る（Git 管理）。
2. プロジェクトごとに知識を整理する。プロジェクトフォルダの例:
   ```text
   brain/projects/<プロジェクト>/
    ├─ architecture.md
    ├─ decisions.md
    ├─ incidents.md
    ├─ ui-policy.md
    ├─ known-issues.md
    └─ roadmap.md
   ```
3. Codex の AGENTS.md に利用規則を足す:
   ```md
   # Brain Usage Rules

   Before implementation:
   - Search brain knowledge
   - Search related incidents
   - Search related decisions

   After implementation:
   - Record important decisions
   - Record discovered bugs
   - Record architecture changes
   ```
4. MCP 経由で gbrain search、semantic memory、related decisions を Codex から呼ぶ。

「一番重要な部分」として、技術よりも「何を知識として残すか」が重要だと述べられていた。

- 価値が高いもの: なぜその設計にしたか／なぜその戦略を捨てたか／どの相場局面で失敗したか／COM 問題の再現条件／Codex への有効なプロンプト／UI 崩れの回避パターン／スキルの有効性
- 入れると劣化するもの: 単なるログ全文／ノイズ会話／一時調査

現実的な順番:

```text
AGENTS.md強化 → brain markdown repo → semantic search → MCP検索
 → decision memory → incident memory → knowledge graph → 自動知識更新
```

いきなり autonomous ingestion、full graph、self-evolving memory まで行くと運用が重い。複数の仕事が並行しているので、まず「Codexが過去知識を忘れない」段階に集中する、という結びだった。

### 2. 最初の回答（公式手順を確認したうえでの計画）

Codex は作業に入らず、GBrain の公式リポジトリ（README、INSTALL_FOR_AGENTS.md、docs/INSTALL.md）を確認した。貼り付けられた案との違いとして次を指摘した。

- 現行の導入は `bun install -g github:garrytan/gbrain`。
- 初期DBは `gbrain init` による PGLite が既定。Postgres/pgvector は大規模運用・共有運用向けに後から移行する位置づけ。
- MCP は `gbrain serve`（stdio）または `gbrain serve --http` で公開する。

提示された計画（Windows 前提の第1案）:

1. 事前確認: `bun`／`git`／`gbrain`／Docker の有無、Codex Desktop の MCP 設定場所、保存先（ツール本体はワークスペース配下かグローバル Bun install、brain リポジトリはワークスペース配下）。
2. Phase 1 Markdown Brain Repo 作成: 上記8フォルダ構成。既存の決定記録・設計図・ロードマップ・AGENTS.md・スキルを論理的に接続。最初は「検索・要約・decision 記録」に限定。
3. Phase 2 GBrain CLI 導入: `bun install -g ...` → `gbrain --version` → `gbrain init` → `gbrain doctor --json`。init 後に検索モードの確認が必須で、`conservative`／`balanced`／`tokenmax` から利用者が選ぶ。
4. Phase 3 APIキー方針: 既定の embedding／reranker は ZeroEntropy。OpenAI／Voyage／Anthropic も可。決めること: embedding を ZeroEntropy にするか、OpenAI を代替に使うか、Anthropic の query expansion を使うか。キーは環境変数か GBrain の設定ファイルに保存。
5. Phase 4 Brain Repo Import: まず `gbrain import <brain> --no-embed` で構造確認、その後 `gbrain embed --stale`、`gbrain search "<語>"`。
6. Phase 5 MCP 接続: ローカルは stdio（`gbrain serve`）。HTTP/OAuth が必要なクライアントや共有運用なら `gbrain serve --http`。Codex 側の MCP 設定に追加。
7. Phase 6 AGENTS.md 運用ルール追加（上記の Brain Usage Rules）。
8. Phase 7 Postgres/pgvector は後段。移行の目安: Markdown が1000ファイル超、複数マシン運用、常時 HTTP MCP、チーム共有。
9. Phase 8 自動化は最初は入れない。安定後に `gbrain sync --watch`、`gbrain embed --stale`、`gbrain dream`、commit／PR／incident の取り込みを検討。自動取り込みはノイズ混入の恐れがあるので decision／incident／architecture から。

作業開始前に決めたいこと: brain リポジトリの場所／初期DB（PGLite か最初から Postgres）／embedding 提供元（ZeroEntropy・OpenAI・なし）／検索モード／MCP 方式（stdio か HTTP）。

おすすめは「PGLite + Markdown brain repo + stdio MCP + 手動 decision 記録」。

### 3. WSL2/Ubuntu と Docker Desktop 導入済み前提での再整理

利用者は「WSL2/UBUNTU…Docker Desktopの導入までは完了する予定です。それ以降の導入計画を再度整理して」と依頼。作業はまだ禁止。回答は10項目。

1. 前提確認: Ubuntu 側の `git`／`curl`／`bun`、Docker Desktop から WSL2 Ubuntu が使えるか、保存場所（`~/workspace/brain`、`~/workspace/gbrain`）。
2. Brain Repo 作成（`~/workspace/brain` に8フォルダ）。初期は search／summary／decision 記録に限定。
3. GBrain CLI 導入（Bun 経由、PGLite で開始、Postgres は後段）。
4. APIキー／embedding 方針: ZeroEntropy（公式寄り）／OpenAI（既存運用と合わせやすい）／なし（構造確認だけ）。まず `--no-embed` で取り込みを確認し、その後に提供元を決める。
5. Markdown Import（取り込む価値がある知識だけ。雑ログや一時調査は入れない）。
6. MCP Server 起動（まず stdio）。
7. Codex Desktop MCP 設定。想定した形（WSL 経由で呼ぶ）:
   ```json
   {
     "mcpServers": {
       "gbrain": {
         "command": "wsl",
         "args": ["-d", "Ubuntu", "--", "bash", "-lc", "gbrain serve"]
       }
     }
   }
   ```
   実際の設定ファイルの場所は Codex 側の現設定を確認してから合わせる、とした。
8. AGENTS.md 強化。
9. Postgres/pgvector 化は必須にしない。移行のきっかけ: Markdown が増えた／検索性能が必要／複数プロジェクト横断が増えた／HTTP MCP を常用したい。
10. 運用段階。最初に運用する対象: decisions、incidents、architecture、project roadmaps、Codex tips、戦略・バックテストの要約。後から追加: commit message、PR summary、roadmap 更新、experiment logs、meeting notes。

推奨順序:

```text
Bun導入 → GBrain CLI導入 → brain markdown repo作成 → gbrain init
 → Markdown import確認 → embedding設定 → semantic search確認
 → MCP server起動 → Codex Desktop接続 → AGENTS.md運用ルール追加
 → Postgres/pgvector移行検討 → 自動ingestion
```

結論: Postgres やグラフ運用にいきなり入らず、Ubuntu 上で「GBrain + Markdown brain repo + MCP 接続」までを最初のゴールにする。

### 4. 追加で必要なものの確認

利用者の問い: 「それ以外に何か環境に導入しなきゃいけないフレームワークだったり、アプリがあれば、先に教えてください。」

| 区分 | もの | 理由 |
|---|---|---|
| 必須に近い | Bun | 公式インストールが Bun 前提。Node.js/npm ではない |
| 必須に近い | Git | brain リポジトリの管理。GBrain は Markdown リポジトリを知識の正とする設計 |
| 必須に近い | curl／unzip／ca-certificates | Bun や各種 CLI の導入・検証 |
| 必須に近い | APIキー | 意味検索を使うなら必要。候補は ZeroEntropy／OpenAI／Voyage。構造確認だけなら embedding なしで後回し可 |
| あると便利 | jq | `gbrain doctor --json` や `gbrain sources list --json` の確認 |
| あると便利 | ripgrep | brain 内 Markdown の高速検索 |
| あると便利 | VS Code + WSL 拡張 | Markdown や AGENTS.md の編集。必須ではない |
| 後回し | PostgreSQL／pgvector | Docker があれば後から立てられる。個人利用はまず PGLite で十分 |
| 後回し | Supabase | 共有・大規模・複数マシン向け |
| 後回し | ngrok／Cloudflare Tunnel／Railway／Fly.io | HTTP MCP を外部公開する場合だけ |
| 後回し | Twilio／Google Calendar／Gmail webhook 系 | 音声・メール・予定の取り込み用。自動取り込み段階まで不要 |

最小セット: WSL2 Ubuntu、Docker Desktop、Git、curl、Bun、jq、ripgrep、APIキー（ZeroEntropy か OpenAI）。最小で始めるなら追加は Bun + Git + APIキー程度。

### 5. 前提ツールの導入（導入作業だけ許可）

利用者: 「導入作業だけ認めます。それ以外の作業はしないでください。」

- Ubuntu が WSL2 で動いていることを確認。確認コマンドは引用符が崩れて一度やり直した。
- `git` と `curl` は既にあり、`jq`、`unzip`、Ubuntu 側の `ripgrep`、`bun` が不足していた。
- `apt` がタイムアウトした。原因は sudo のパスワード待ち。Codex 側からは入力できないため、WSL の root ユーザー経由でパッケージを導入し、待機していた apt を片付けた。
- Bun は通常ユーザー側に導入。
- 途中で利用者が、Ubuntu のユーザー名とパスワードは環境変数に設定してあるので必要なら使ってよい、と伝えた。今回は root 経由で済んだためパスワードは使っていない。
- Bun が非対話シェルの PATH に乗らなかったため、標準の PATH 上（`/usr/local/bin`）に `bun` と `bunx` のリンクを作った。Codex から WSL 経由で呼ぶときに詰まりやすい点への手当て。

導入結果:

```text
新規導入: ca-certificates / unzip / jq / ripgrep / bun
既存:     git / curl
確認:     git 2.53.0, curl 8.18.0, unzip 6.00, jq 1.8.1,
          ripgrep 15.1.0, bun 1.3.14, bunx 1.3.14, gbrain 未導入
```

GBrain 本体、brain リポジトリ、設定変更、MCP 設定には触れていない。

### 6. 残り作業の計画（14項目）

利用者: 「残りの作業の作業計画を立ててください。まだ作業はしないでください。」

1. 導入前の最終確認（`bun`／`git`／`rg`／`jq`、`gbrain` 未導入の確認、Docker が WSL2 から使えるか。初期は PGLite なので Docker/Postgres は必須にしない）。
2. GBrain CLI 導入（`bun install -g github:garrytan/gbrain`、`gbrain --version`）。
3. 初期化（`gbrain init --pglite`。APIキー未確定なら `gbrain init --pglite --no-embedding`）。
4. ヘルスチェック（`gbrain doctor`、`gbrain doctor --json | jq .`）。DB、設定、検索モード、embedding 設定を確認。
5. Brain Repo 作成（`~/workspace/brain`、8フォルダ、Git 初期化、最初は README と運用方針だけ）。
6. 取り込み（`gbrain import ~/workspace/brain --no-embed`、提供元が決まれば `gbrain embed --stale`）。
7. 検索テスト（`gbrain search "decision"` など。embedding なしならキーワード中心、有効化後に意味検索を再確認）。
8. MCP Server 起動確認（stdio。HTTP は後回し）。
9. Codex Desktop MCP 設定（WSL 経由。設定後にツールが見えるか確認）。
10. AGENTS.md ルール追加。書く場所の候補は brain リポジトリ直下／各プロジェクト直下／Codex 共通の AGENTS.md。
11. 初期コンテンツ投入（少量だけ）。候補:
    ```text
    decisions/brain-adoption.md
    architecture/gbrain-codex-desktop.md
    incidents/<既知の障害>.md
    prompts/codex-brain-usage.md
    glossary/<用語>.md
    ```
    過去ログを全部入れない。decision／incident／architecture から。
12. 運用確認（brain search／decision lookup／related incident lookup／architecture lookup）。期待する流れは「実装前に検索 → 関連の決定・障害を読む → 作業後に重要な判断だけ記録」。
13. Postgres/pgvector 移行検討（初期は実施しない。Markdown 増加、意味検索の常用、複数端末共有、常時 MCP が条件）。
14. 自動化は最後（`gbrain sync --watch`、`gbrain embed --stale`、commit／PR 要約の取り込み、incident テンプレート生成、dream cycle）。

先に決めること: 場所は `~/workspace/brain`、初期DBは PGLite、embedding はキー未確定なら no-embedding で開始、MCP は stdio、Postgres は使わない。最初の作業単位は「CLI 導入 → PGLite 初期化 → brain repo 作成 → import/search 確認」までとし、MCP 接続と AGENTS.md 変更は分けると切り分けやすい、という提案。

### 7. 実行

利用者: 「作業を実行してください。」

1. Ubuntu 側の状態と APIキーの有無を確認。APIキー確認コマンドは PowerShell 側で展開されて崩れ、引用を直して再確認。キーは無かった。
2. PGLite + `--no-embedding` で初期化。検索モードは公式の案内どおり `conservative`。init 時に推奨スキルパック（9個）が表示されたが、「明示確認なしに入れない」との表示に従い導入しなかった。
3. doctor は接続・スキーマとも通過。警告は「APIキー未設定で embedding なし」「PGLite なので一部の pgvector 検査不可」で想定内。
4. `~/workspace/brain` を作成。README、AGENTS.md、初期の decision／architecture／prompt／glossary を最小限追加。空フォルダが Git に残らないため `.gitkeep` を置き、初期ブランチを `main` にした。
5. ここで利用者が「Embedding APIが必要な場合、Ollamaが入っているので利用してください。自由に操作してください。」と指示。ローカル embedding に切り替えた（詳細は「うまくいかなかったこと・注意」）。
6. brain リポジトリを初期コミットし、GBrain に取り込み。`gbrain import` の表示は chunk 作成までなので、念のため `gbrain embed --stale` を明示実行して検索を確認。
7. `gbrain search` と hybrid の `gbrain query` が期待どおり返った。
8. MCP server の stdio 起動を確認。Codex の設定ファイル（`~/.codex/config.toml`）に既存の MCP 設定があったので、そこへ `gbrain` を追記。空だったグローバルの AGENTS.md（`~/.codex/AGENTS.md`）に brain 利用ルールを記入。
9. brain リポジトリを GBrain の source として登録したところ、既定で isolated になり通常検索と扱いが分かれた。混乱を避けるため source 登録を外し、運用は `gbrain import ~/workspace/brain` に統一した。
10. MCP 設定の追記、ツールの発見、doctor の要点を最終確認。

### 8. 資料化

利用者は、作業の最初から最後までと使い方を1ファイルにまとめてダウンロードフォルダへ置くよう依頼。Codex は「GBrain導入記録と使い方.md」を作成した（導入の流れ、最終構成、使い方、よく使うコマンド、トラブルシュート）。

### 9. 再起動後の扱い

利用者: 「パソコンを再起動した後とか、何か特別な操作は必要ですか?」

回答: 特別な手動起動はほぼ不要。

1. Codex Desktop を起動し直す（MCP 設定の読み込み。起動中なら新規セッションかアプリ再起動）。
2. WSL Ubuntu は、Codex が `wsl -d Ubuntu ...` で `gbrain serve` を呼ぶときに自動で起きる。
3. Ubuntu 側の Ollama は systemd サービスとして自動起動する。検索や embedding が失敗したら `ollama list` と `gbrain providers test --model ollama:nomic-embed-text` で確認。

動かなかったときだけ: `sudo systemctl start ollama`、`gbrain doctor`、`gbrain stats`。Codex 連携が見えなければ Codex Desktop を完全終了して再起動。

### 10. 再起動後の有効確認

利用者: 「PC再起動しました。有効になっているか確認して」

確認の順は Codex 側 MCP 設定 → WSL Ubuntu → Ubuntu 側 Ollama → GBrain の DB と検索。

- WSL Ubuntu は起動済み、GBrain と Ollama のモデルも見えた。Ollama の embedding テストは成功。
- `gbrain` をターミナルから直接叩くと PGLite のロック待ちで止まった。調べると、Codex の MCP server として起動した `gbrain serve` が PGLite を掴んでいた。これは MCP 設定が有効であることの裏付けと判断。
- Codex のセッションに GBrain の MCP ツールが公開されていることを確認し、MCP 経由で「Codex memory layer」を検索。導入判断の決定記録と用語集の項目が返った。

### 11. 使い続け方と蓄積の確認場所

利用者: 「あとはこのままコーデックスデスクトップを使い続ければいいだけですか?」

回答: そのとおり。Codex Desktop を起動すれば MCP は自動起動し、必要時に Codex が検索できる。重要な知識を残したいときだけ次を行う。

```bash
cd ~/workspace/brain
# Markdownを追加・編集
git add .
git commit -m 'Add brain note'
gbrain import ~/workspace/brain
```

利用者: 「実際に、そのナレッジだったり知識が蓄積している様子はどこで確認できますか?」

回答: 確認場所は2つ。

1. Markdown の実体（知識の本体）。WSL 内の `~/workspace/brain` で、Windows のエクスプローラーから WSL の共有パス経由でそのまま開ける。
2. GBrain に取り込まれた索引。Ubuntu で `gbrain stats`（件数）、`gbrain search "<語>"`（検索）。Codex に「GBrainで『…』を検索して」と頼んでもよい。

## 内容の詳細

### 最終構成

```text
Codex Desktop（手元PC・Windows）
  └ MCP（stdio）: wsl -d Ubuntu 経由で gbrain serve を起動
        ↓
  GBrain 0.41.26.0（WSL2 Ubuntu）
    ├ DB: PGLite
    ├ embedding: ollama:nomic-embed-text / 768次元（Ubuntu 側の Ollama）
    └ 検索モード: conservative
        ↑ gbrain import
  知識置き場: ~/workspace/brain（Git 管理の Markdown）
```

### 知識置き場のフォルダ構成（実際に作ったもの）

```text
brain/
  decisions/      導入判断などの決定記録
  incidents/      障害記録
  architecture/   構成の説明
  prompts/        Codex 向けの使い方
  glossary/       用語
  projects/       プロジェクト別
  skills/
  experiments/
  README / AGENTS.md
```

初期の取り込みは 6 ページ・6 チャンク、embedding の網羅率 100%。

### 確認結果

```text
Pages: 6 / Chunks: 6 / Embedded: 6
Embedding provider: ollama:nomic-embed-text
Schema width: 768d
Search mode: conservative
MCP serve: 起動確認済み
```

検索テスト: 「Codex memory layer」で決定記録と用語集、「Codex Desktop 向けの最初の GBrain 構成は何か」という問いで構成ノートが返った。

### 設定の考え方

- 知識の正は Markdown リポジトリ。GBrain の DB は索引であり、作り直せる。
- 初期DBは PGLite。Postgres/pgvector は規模・共有・常時稼働が必要になってから。
- embedding は外部APIキーを使わず、ローカルの Ollama で賄う。
- MCP は stdio。HTTP は必要になるまで使わない。
- 取り込みは手動（`gbrain import`）。source 登録や監視同期は使わない。
- 入れるのは決定・障害・構成から。ログ全文や一時調査は入れない。

## 決めたこと

- 初期構成は PGLite + Markdown brain repo + stdio MCP + 手動記録。
- embedding は Ubuntu 側 Ollama の `nomic-embed-text`（768次元）。
- 検索モードは `conservative`。
- 推奨スキルパックは利用者の明示確認が無いので入れない。
- brain リポジトリは source 登録せず、`gbrain import` で取り込む運用に統一。
- グローバルの AGENTS.md に brain 利用ルール（実装前に検索、実装後に重要な決定・不具合・構成変更を記録）を書く。
- Postgres/pgvector 移行と自動取り込みは後日。

## うまくいかなかったこと・注意

- sudo のパスワード待ちで `apt` がタイムアウトした。root ユーザー経由で導入して回避。
- Bun が非対話シェルの PATH に乗らない。標準 PATH 上にリンクを作って回避。
- PowerShell から WSL へ渡すコマンドの引用が何度か崩れた（変数が PowerShell 側で展開される）。引用を直して再実行。
- Windows 側の Ollama は動いていたが、ループバックにだけ待ち受けていたため WSL から届かなかった。GBrain は WSL 内で動くので、Ubuntu 側に Ollama を別途導入した。Linux 用インストーラが `zstd` を要求したので先に導入。Windows 側にも `nomic-embed-text` を追加済みだが、使うのは Ubuntu 側。
- `--no-embedding` で初期化した後に embedding を有効にしようとしたが、`reinit-pglite` でも `init --force --pglite --embedding-model ...` でも設定に `embedding_disabled: true` が残った。ソースを読むと、既存の無効化設定が明示フラグより先に優先される実装だった。設定ファイルから無効化の印を外し、Ollama の embedding 設定を明示して、スキーマ幅が 768 次元に揃ったことを確認した。取り込み前の空のDBだったのでデータ損失は無い。
- source 登録は既定で isolated になり、通常検索と分かれる。登録を外して回避。
- Codex が MCP として `gbrain serve` を起動している間は、ターミナルからの `gbrain stats` などが「PGLite のロック待ちでタイムアウト」になる。異常ではなく、Codex 側で GBrain が動いている状態。件数を見たいときは Codex を閉じるか、MCP が使っていないときに実行する。
- MCP 設定の追記は、Codex Desktop の再起動か新規セッションまで反映されない。

## 残課題

- Postgres/pgvector への移行（条件が出たら）。
- 取り込みの自動化（sync の監視、commit／PR 要約、dream cycle）。
- 推奨スキルパックを入れるかどうかの判断。
- 検索モードを `balanced`／`tokenmax` に上げるかどうか。
- 既存の決定記録・設計図・ロードマップを brain に接続する作業（計画にあるが、このセッションでは初期ノート数件のみ）。

## 生成物

- WSL Ubuntu 上の GBrain 一式（CLI、PGLite のDB、設定）。
- Ubuntu 側の Ollama と embedding モデル。
- 知識置き場 `~/workspace/brain`（Git リポジトリ、初期ノート6件）。
- Codex の設定ファイルへの `gbrain` MCP 追記。
- グローバル AGENTS.md の brain 利用ルール。
- ダウンロードフォルダの「GBrain導入記録と使い方.md」。
