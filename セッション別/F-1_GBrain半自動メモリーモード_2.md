# GBrain半自動メモリーモード（2/2: 内容の詳細と結論）
- 番号: F-1
- 種別: セッション（Codex）
- テーマ: 01・02

前半（依頼と狙い、経過）は `F-1_GBrain半自動メモリーモード_1.md`。文中の「セッション1〜7」は前半の表の呼び名。

---

## 内容の詳細

### 1. 指示文を作る前のGBrainの中身（6ファイル）

| ファイル | 中身 |
|---|---|
| `README.md` | brain repo全体の方針。CodexとGBrain用の個人ナレッジベースで、永続知識の正本。入れるもの: 設計判断、放棄した戦略の理由、再現条件つきのバグ、incident summary、backtest結果、Codex prompt pattern、skill利用メモ。入れないもの: raw chat log、一時メモ、全文のコマンド出力、重複ドキュメント |
| `AGENTS.md` | 実装前に brain knowledge・related incidents・related decisions・architecture notes を検索。実装後に重要な決定、バグと再現条件、architecture変更を記録。Markdownを durable source of truth として扱う |
| `decisions/<日付>-gbrain-adoption.md` | GBrainをCodex Memory Layerとして採用する決定。理由は、取引・表計算管理ツール・Codexのオーケストレーション・skillsなど長期領域の文脈がセッション間で失われやすいこと。初期運用は Markdown-first、実装前検索、実装後記録、incidentの再現条件とfixの記録、自動ingestionは無効 |
| `architecture/gbrain-codex-desktop.md` | 初期アーキテクチャ（下の図）。後回しにしたもの: Docker Postgres、pgvector、HTTP MCP with OAuth、自動ingestion、knowledge graph curation |
| `glossary/gbrain.md` | GBrain＝CodexがMCP経由で使う memory and retrieval layer。Markdown repoが真実の保存先で、GBrainはそれをindexして検索・synthesis・graph traversal・将来の自動化に使う |
| `prompts/codex-brain-usage.md` | 変更前にbrainで関連 decision / incident / architecture / project guidance を検索し、要約してから実装。完了後、永続的な decision / incident / architecture note / prompt pattern が生じたらMarkdownを追加 |

```text
Codex Desktop
  -> MCP client
  -> GBrain MCP server in WSL2 Ubuntu
  -> local PGLite database
  -> Markdown brain repo
```

- 初期スコープ: WSL2 Ubuntu 上の GBrain CLI、PGLite（`~/.gbrain/brain.pglite`）、Markdown repo（`~/workspace/brain`）、Codex Desktop連携は stdio MCP 優先。
- 空のフォルダ: `projects/`、`incidents/`、`experiments/`、`skills/`（`.gitkeep` のみ）。

### 2. 「積極的に更新する仕組み」の提案（セッション2）

推奨は半自動モード。エージェントが作業後に「記録すべきか」を判定し、必要なら短いMarkdownを追加する。

記録対象と置き場:

| 対象 | 置き場 |
|---|---|
| 重要な設計判断 | `decisions/` |
| バグ、詰まり、再現条件、修正 | `incidents/` |
| 構成変更、統合方法、データフロー | `architecture/` |
| 実験、比較、検証結果 | `experiments/` |
| 使えたプロンプトや運用パターン | `prompts/` |
| プロジェクト別の恒久メモ | `projects/` |

仕組みの5点:

1. `AGENTS.md` を強める（「作業完了時、durableな学びがあれば必ずbrainに追記する」と実行規則として書く）。
2. テンプレートを作る（`templates/decision.md`、`templates/incident.md`、`templates/architecture.md`）。
3. メモ作成用の小さなCLIを作る。例の形は `brain-note decision "GBrain update policy"`（日付つきMarkdownを作る）。
4. 作業終了時チェックリストに入れる（記録すべきdecisionはあるか／incidentはあったか／architecture変更はあったか）。
5. 必要なら定期レビューの自動化（最近の作業ディレクトリやgit diffを見て「残すべき知識」を提案させる）。ただし自動保存ではなく提案制から始めるのが安全。

避ける方式: 会話やコマンドログの全自動保存。すぐノイズだらけになり、重要な判断が埋もれる。

実用的な完成形（最初の一歩）:

- `~/workspace/brain/templates/` を追加
- `~/workspace/brain/scripts/new-note.sh` を追加
- `AGENTS.md` に「作業終了時のmemory update rule」を追加
- 実装タスク後は必要に応じてMarkdownを追加させる
- 重要メモ追加後は git commit する

なお、テンプレート・スクリプト・定期レビューが実際に作られたかは、この7本からは不明。実際に行われたのは指示文の作成と AGENTS.md への反映である。

### 3. 半自動メモリーモードの指示文（長い版）

題は「GBrain Semi-Automatic Memory Mode」。構成は6部。項目を漏らさず再構成したもの（文面は整理し直している）。

```text
# GBrain Semi-Automatic Memory Mode
前置き: このプロジェクトではGBrainを半自動メモリーモードで使う。

## Before Work（作業前）
- 今回の変更に関係しそうな内容をGBrainで検索する。
- 必ず確認する対象（5つ）:
  - related decisions
  - related incidents
  - related architecture notes
  - project-specific notes
  - reusable prompt or workflow patterns
- ヒットあり → 実装前に要点を短くまとめる。
- ヒットなし → 「関連する既存メモは見つからなかった」と明記してから作業する。
- 検索結果だけで判断しない。重要そうな項目は必ず元のMarkdownを読む。

## During Work（作業中）
- 次を見つけたら、後で記録する候補として覚えておく（7つ）:
  - 今後も参照すべき設計判断
  - 実装上の罠、制約、前提
  - 再現条件のあるバグ
  - 失敗したアプローチと、その理由
  - アーキテクチャやデータフローの変更
  - 有効だった検証方法、プロンプト、手順
  - プロジェクト固有の運用ルール
- そのまま保存しないもの: raw conversation log、長いコマンド出力、一時的な試行錯誤。

## After Work（作業後）
- 完了時に、記録すべき内容があるかを必ず判断する。
- 記録する場合は `~/workspace/brain` の適切な場所に簡潔なMarkdownとして追加する。
- 保存先の目安（7つ）:
  - `decisions/`    採用・却下した設計判断と理由
  - `incidents/`    バグ、再現条件、原因、修正内容
  - `architecture/` 構成、統合、データフロー、永続的な技術メモ
  - `experiments/`  検証、比較、ベンチマーク、学び
  - `prompts/`      効果のあったCodex/GBrain運用プロンプト
  - `projects/`     このプロジェクト固有の長期メモ
  - `skills/`       skillやtoolの使い方、効果、注意点
- 書き方: 短く、再利用しやすく、判断中心。
  「何が起きたか」だけでなく「次回のCodexが何を知っていれば助かるか」を書く。

## Memory Update Decision（作業後の報告形式）
- GBrain更新: あり / なし
- ありの場合: 追加・更新したMarkdownパス
- なしの場合: 記録しなかった理由

## Principles（原則、5つ。原文は英語）
- `~/workspace/brain` のMarkdownが durable source of truth。
- GBrainは検索と統合(retrieval and synthesis)に使う。重要な事実は簡潔なMarkdownとして保存する。
- ノイズの多いログより、統合された decisions / incidents / architecture notes / experiments を優先する。
- 何でも自動取り込みしない(Do not auto-ingest everything)。
- 迷ったら、残す価値のある学びを失うより、短い候補メモを作る。
```

### 4. 指示文（短い版、各プロジェクトの AGENTS.md 用。原文は英語）

```text
# GBrain Memory Mode
Use GBrain in semi-automatic memory mode.

Before making changes（変更前、3つ）:
- GBrainで related decisions / incidents / architecture notes / project notes を検索
- 重要なヒットは元のMarkdownを読む
- 実装前に関連する発見を要約する

After making changes（変更後）:
- この作業が durable knowledge を生んだかを判断
- 生んだなら `~/workspace/brain` 配下に簡潔なMarkdownを追加
- 置き場（6つ。長い版と違い `skills/` は無い）:
  - `decisions/`    design choices
  - `incidents/`    bugs with reproduction/fix notes
  - `architecture/` system or integration changes
  - `experiments/`  validation results
  - `prompts/`      reusable workflows
  - `projects/`     project-specific memory

禁止: raw chat logs と noisy command output は保存しない。
基準: 将来のCodexセッションが知るべきことだけを記録する。

タスク終了時の報告（3つ）:
- GBrain update: yes/no
- Markdown path updated, if any
- Reason if no update was made
```

使い分けの推奨: 各プロジェクトには短い版、`~/workspace/brain/AGENTS.md` に長い版。ただし実際には、利用者は長い版を各プロジェクトのセッションに貼り、それを AGENTS.md に反映させた（セッション3・4）。

### 5. AGENTS.md への反映内容

| 項目 | 第2世代のプロジェクト（セッション3） | 第3世代のプロジェクト（セッション4） |
|---|---|---|
| 追加した節 | 「GBrain半自動メモリールール」 | 「GBrain半自動メモリーモード」 |
| 位置 | 既存節の並びの中（二十数行目あたり） | 文書の上部、入口メモの上 |
| 中身 | Before / During / After Work、最終報告形式、`~/workspace/brain` が durable source of truth | 作業前検索、元Markdown確認、作業後の記録判断、最終報告形式 |
| 追加の修正 | 安全境界に「利用者が明示承認した場合のGBrainルール追加・強化の例外」を追記 | なし（無関係の既存未コミット差分には触らない） |
| 事前に読んだメモ | 採用決定、Codex Desktop連携、用語集 | 第2世代で同じ判断をしたプロジェクトメモ |
| brainへの記録 | `projects/` に短いメモ | `projects/` に短いメモ（判断と次回の注意点） |
| 検証 | `git diff -- AGENTS.md` と該当行検索 | 差分確認 |

### 6. データ収集基盤のGoal詳細化で決めたこと（セッション5）

質問と決定の一覧:

| 質問ID | 論点 | 決定 | 残したデメリット・注意 |
|---|---|---|---|
| MKT-Q-0001（改訂後） | 短時間のcollector稼働を含めるか | 含める。承認付き・約1時間・時間を区切る。無期限運用、本格監視、cleanup自動化、大容量蓄積は非対象 | 実行時間・対象端末・停止条件の承認が必要。環境依存で止まる可能性。成果物はGit管理外なので管理と削除方針が要る |
| MKT-Q-0002 | 2台とも動かすか | 両方を約1時間 | Docker状態、ネットワーク、時刻、DB配置に依存 |
| MKT-Q-0003 | Linux機→1台目の経路 | `/mnt/winshare` を初期経路に。live DBは置かず export / manifest だけ | マウントやネットワーク状態に依存。CIFS上の書き込み完了確認、途中ファイル、hash計算の順序を決める必要 |
| MKT-Q-0004 | 2台目→1台目の経路 | 1台目から SSH / copy で取りに行く（pull）。1台目を import の起点にする | Linuxはpush、2台目はpullで方式が揃わない。SSH認証、パス、PowerShell/WSLどちらから取るかをrunbookに書く |
| MKT-Q-0005 | exportの作り方 | 稼働中DBの単純コピーはしない。SQLite backup API / `.backup` 相当でsnapshot DBを作り、それを対象にする | CLI実装が要る。DBが大きいと時間と一時容量が増える。WALモードや失敗時の扱いをrunbookに |
| MKT-Q-0006 | manifest v1 の項目 | 18項目（下） | `table_counts` の対象テーブルと、import後にしか分からない項目の扱い |
| MKT-Q-0007 | hash | `SHA-256`、snapshot DBファイル全体。テーブル単位・payload単位は後続 | 一部テーブルだけの差分検出は不可。同じ論理データでもsnapshot時刻や内部状態でhashは変わり得る |
| MKT-Q-0008 | import結果の記録場所 | manifestは書き換えない「不変の出荷票」。結果は1台目側の import run log に分離（`import_status`、`imported_at_utc`、`import_run_id`、`verified_sha256`、`error_message` など） | 2種類の記録を `export_id` / `snapshot_db_sha256` / `import_run_id` で紐づける実装が要る |
| MKT-Q-0009 | 次のGoalとの境界 | このGoalは受領・検品・取り込み台帳まで。canonical DBへの統合、trades dedupe、gap検出、補完状態の生成は次のGoal | 完了時点では統合済みデータは無い |
| MKT-Q-0010 | 1台目の保存先 | `data\collector-exports\` 配下（下） | Gitに残らないので docs や import run log で索引化が要る。将来は別ドライブ等へ移す可能性 |
| MKT-Q-0011 | 定期export幅・保持期間 | 決めない。検証用の約1時間だけ決め、cadence / retention / cleanup は後続 | 常時運用の前に別途決める必要 |
| MKT-Q-0012（改訂後） | 失敗時の扱い | 下の表 | 片系統失敗のまま完了すると再検証Taskが要る。完了レポートに制約を明記 |
| MKT-Q-0013 | CLI構成 | 3コマンド（下） | 実装とテストが増える。実行順を覚える必要 |
| MKT-Q-0014 | 候補の正本へ反映するか | 反映する（`goal_candidates.md` の `GC-0005 詳細`） | 差分がやや大きい。draft段階の反映なので後で修正が入り得る |

manifest v1 の項目:

```text
manifest_version
export_id
collector_id
host_id
market_id
range_start_utc
range_end_utc
created_at_utc
source_db_path
snapshot_db_filename
snapshot_db_size_bytes
snapshot_db_sha256
table_counts
transfer_method
import_status      ┐ export作成時点では未確定。
imported_at_utc    ├ import後に1台目側で扱う
import_run_id      ┘ （最終的に import run log 側へ分離）
notes
```

manifestの例（値は説明用に置き換え）:

```json
{
  "manifest_version": "1",
  "export_id": "export-<識別>-linux-0001",
  "collector_id": "<取引所>-http-linux-primary",
  "host_id": "linux-primary",
  "market_id": "<取引所>:BTC/JPY:spot",
  "range_start_utc": "<開始UTC>",
  "range_end_utc": "<終了UTC>",
  "snapshot_db_filename": "collector-export-linux-<識別>.sqlite",
  "snapshot_db_size_bytes": 12345678,
  "snapshot_db_sha256": "<hash>",
  "table_counts": {
    "ticker_snapshots": 60,
    "trades": 420,
    "orderbook_snapshots": 60,
    "orderbook_levels": 12000,
    "raw_payloads": 180
  },
  "transfer_method": "linux_winshare",
  "import_status": "imported",
  "imported_at_utc": "<取り込みUTC>",
  "import_run_id": "import-<識別>-001"
}
```

manifestが答えられる問い: どの端末・どのcollectorのDBか／何時から何時までか／転送中に壊れていないか／二重importしていないか／種類ごとに何件入っていたか／1台目でいつ取り込んだか／成功か失敗か。

保存先（リポジトリ直下からの相対）:

```text
data\collector-exports\incoming\{export_id}\
    snapshot.sqlite3
    manifest.json
data\collector-exports\import-runs\{import_run_id}.json
```

`artifacts/` ではなく `data/` にした理由は、実体がレポートではなくデータ本体（SQLite snapshot DB）だから。`data/` は既にGit管理外で誤コミットしにくい。

失敗時の扱い（改訂後）:

| 状況 | Goalの扱い | 追加でやること |
|---|---|---|
| 片系統だけ成功し、基盤と成功側の検証が完了 | `completed with limitation` 相当で完了可能 | 失敗側の再現条件・ログ・再実行手順を issue backlog か完了レポートに |
| 両系統の1時間稼働が失敗したが、sample DB か既存のsmoke DB で基盤は検証できた | 制約付きで完了可能 | incident / issue backlog に記録。必要なら新しいGoal候補「2系統collector短時間稼働の安定化」を作る |
| 基盤そのものも検証できない | `blocked` | 新Goal候補を立てる前に、まずこのGoalの blocked 理由として扱う |

CLIの3コマンド（コマンド名の本体はプロジェクト固有のため `<collector CLI>` と表記）:

```text
<collector CLI> export-db       collector DB から snapshot DB と manifest を作る
<collector CLI> verify-export   snapshot DB の hash・size・table_counts・manifest整合を確認
<collector CLI> import-export   1台目の incoming\{export_id}\ に配置し、import run log を作る
```

3つに分けた理由: どの端末でどこまで成功したかを切り分けられる。失敗時に `verify-export` だけ、`import-export` だけをやり直せる。実装後に `export-db` には `--range-start-utc` / `--range-end-utc` で範囲を明示する運用が加わった。

設定項目の意味（質問22〜24）:

```yaml
market:
  exchange: <取引所名>      # 取引所
  market: BTC/JPY           # 取引対象。ペアの正式表記
  exchange_pair: btc_jpy    # 取引所APIに渡すペア表記
  # market_type: spot       # 市場種別（spot / margin / perp など）
```

### 7. 検証結果（セッション5）

メイン検証（Dockerではなく、配布ソースを直接 `uv run <collector CLI> collect-loop ...` で実行。2台は同じ時間帯）:

| 系統 | ticks | missed | raw_payloads | ticker | trades | orderbook | orderbook levels |
|---|---:|---:|---:|---:|---:|---:|---:|
| Linux機 | 60 | 0 | 180 | 60 | 249 | 60 | 12000 |
| 2台目のWindows機 | 60 | 0 | 180 | 60 | 249 | 60 | 12000 |

- 各tickで `ticker` / `trades` / `orderbook` の3 endpoint を取得するので、60 ticks × 3 ＝ 180 raw_payloads。
- 設定は60秒間隔・60 tick。初回の分境界待ちを含め1時間強。

補足検証（Dockerコンテナ上。2台目はやり直したため時間帯がLinux機の後ろにずれた）:

| 系統 | ticks | missed | raw_payloads | ticker | trades | orderbook | orderbook levels |
|---|---:|---:|---:|---:|---:|---:|---:|
| Linux機のDocker | 30 | 0 | 90 | 30 | 138 | 30 | 6000 |
| 2台目のDocker Desktop | 30 | 0 | 90 | 30 | 155 | 30 | 6000 |

- trades件数の差は、実行時間帯がずれて実際の約定数が違ったため。
- 4本とも1台目で `verify-export` と `import-export` に成功。SHA-256の値は元の回答でも途中省略で示されており、本書では省く。
- 自動テスト: 詳細化のコミット時は11 passed、実装後は15 passed。

### 8. テンプレートへ反映した運用ルール（セッション6）

利用者が指定した10項目:

1. Goal候補の詳細化段階で、詳細仕様、非対象、成功条件、失敗時の扱い、Blocking質問を徹底的に洗う。
2. 「Blocking質問がない」と判断する場合も、何を確認して質問なしと判断したかを記録する。
3. 利用者が正式化を承認したら、開始可能ならそのままGoal開始、Cycle作成、Task作成、実装、検証、文書更新、長期記録まで進める。
4. 正式化後、開始前や実行前に細かく確認で止まる運用は避ける。
5. 途中停止の条件は、破壊的操作、責務境界の重大な曖昧さ、外部環境・認証・利用者の判断が不可欠な場合、成功条件が成立しない場合などに限定する。
6. 実装中に新しい論点が出たら、Goalの範囲を無理に広げず、decision list、issue backlog、後続Goal候補へ記録して進める。
7. 単一Goalは原則コミット直前まで自動実行し、最後に変更内容、検証結果、未解決事項、コミット候補メッセージを提示して止まる。
8. 複数Goalを連続実行する場合は、途中でGoalごとにコミットせず、最後にまとめて確認する。
9. コミット実行時は原則「1 Goal = 1 commit」でGoalごとに分ける。
10. 複数Goalにまたがる共通変更は、分離できるなら分離し、不可分なら理由を記録する。

テンプレートに入った変更:

- Goal候補の段階で「詳細仕様」「失敗時の扱い」「Blocking質問候補」「Blocking質問なしの確認根拠」を必須化。
- 更新対象: テンプレート正本の `AGENTS.md`、Goal/Task の質問・決定テンプレート、`start-next-goal`、`commit-with-plan`、統合基盤側の導入計画、実例側の `AGENTS.md`・`goal_candidates.md`・関連スキルとテンプレートの写し。

一般化（GBrain記述の除去）の中身:

| 元の表現 | 一般化後 | 場所 |
|---|---|---|
| Brain 記録 | 長期記録 | テンプレートの `AGENTS.md` |
| Brain 利用ルール | プロジェクトに長期記録ルールがある場合 | `start-next-goal/SKILL.md` |

- 考え方: 特定の道具（GBrain）や保存先（`~/workspace/brain`）はプロジェクト固有のルールとして各プロジェクトの AGENTS.md に置く。テンプレートには「長期記録の仕組みがあれば従う」という条件つきの一般表現だけを残す。
- 確認コマンドの形: `rg -u -i "gbrain|brain|~/workspace/brain"`（テンプレートの `package` 配下で該当なし）。

追加した同梱スキル `refine-goal-candidate`（プロジェクト固有・Brain前提の `domain-dialogue-docs` を素材に一般化）:

```text
名前: refine-goal-candidate
役割: Goal候補を正式化する前に、対話で詰めて「承認判断できる形」にする
やること:
  - 既存資料の確認
  - 詳細仕様 / 非対象 / 成功条件 / 失敗時の扱い の整理
  - Blocking質問の洗い出し
  - 質問なしと判断した場合の根拠の記録
やらないこと: Goal正式化、active化、Cycle/Task作成、実装、コミット
出力: goal_candidates.md の詳細節、必要なら docs/plans/ の詳細化メモ、
      issue backlog / decision log の更新
構成ファイル: SKILL.md、agents/openai.yaml
```

テンプレート同梱スキルは、これで `start-next-goal`、`project-status-goals`、`goal-task-project-review`、`commit-with-plan`、`refine-goal-candidate` の5つ。

### 9. 最新化したシーケンス図（セッション6）

```mermaid
sequenceDiagram
    autonumber
    actor User as ユーザー
    participant Agent as AIエージェント
    participant GC as goal_candidates.md
    participant GoalDocs as GOAL資料
    participant TaskDocs as Task資料
    participant Work as 実装・検証
    participant Git as Git

    User->>Agent: Goal候補を相談・詳細化
    Agent->>GC: 詳細仕様・非対象・成功条件・失敗時の扱い・Blocking質問を整理
    Agent-->>User: Formalize可否・Blocking質問・推奨方針を提示

    User->>Agent: Goal正式化を承認
    Agent->>GoalDocs: contract / state / decision / question を作成
    alt 開始可能
        Agent->>TaskDocs: cycle_plan / task_brief を作成
        Agent->>Work: 承認済み範囲で実装・検証
        Agent->>GoalDocs: cycle_result / goal_state を更新
        Agent-->>User: コミット直前確認を提示
    else 停止条件あり
        Agent-->>User: 停止理由・推奨回答を提示
    end

    User->>Agent: コミットして
    Agent->>Git: 原則 1 Goal = 1 commit で整理してコミット
```

資料への反映点: `refine-goal-candidate` による正式化前の詳細化ターンを追加／正式化承認後は開始可能ならコミット直前まで進む／複数Goal連続実行は途中コミットせず最後にまとめて確認／コミット時は原則 1 Goal = 1 commit／「正式化後に必ず別途Cycle開始承認で止まる」という古いニュアンスを修正。

### 10. 作業サイクルの締めプロンプトの構成（セッション7、利用者作成）

作業順（8段階）:

1. 現在の成果をわかりやすく説明する（専門用語を減らす）。
2. 改善案と反映対象ファイルを短く整理する（実装・検証・ドキュメント・運用制約の観点で、見落とし、弱点、改善余地、次に試す価値のあること）。
3. cycle資料フォルダのバージョン付きバックアップを作る。
4. バックアップが元フォルダと同内容であることを確認する（ファイル一覧と差分）。
5. cycle資料へ改善案を反映する。
6. 更新後の資料を読み直し、次サイクルで使えるか確認する。
7. 重要な決定、発見した不備、運用ルール変更を Brain / GBrain に簡潔に記録する。
8. 変更内容と次回の使い方を報告する。

バックアップの規則:

```text
<cycle資料フォルダ>_backup_vNNN
  - _backup_v001 が無ければそれを作る
  - 既にあれば、既存の最大番号の次の番号で作る
  - 既存バックアップは上書きしない
  - 作成後、ファイル一覧と元フォルダとの差分なしを確認してから本体を更新する
```

cycle資料の構成（更新対象の12本）:

```text
README.md
OPERATIONS_MANUAL.md
prompts\01_cycle_start_prompt.md      開始時に貼るプロンプト
prompts\02_cycle_close_prompt.md      締め時に貼るプロンプト
reference\01_cycle_entrypoint.md
reference\02_context_digest.md
reference\03_candidate_baselines.md
reference\04_next_model_search_scope.md
reference\05_design_topics.md
reference\06_validation_criteria.md
runbooks\01_execution_runbook.md
runbooks\02_<取引所>_spot_constraints.md
```

必ず確認する12観点:

1. 今回作ったものは一言で何か。
2. 直前の状態と比べて良くなった点。
3. 悪くなった点。
4. 数値上は良く見えるが過信してはいけない点。
5. final_holdout、コスト2倍、90日ローリング、手数料、売買回数、最大下落の見方に問題がないか。
6. 現物運用の制約、資金配分の上限、API制約、live / controlled pilot ready 判定に矛盾がないか。
7. future leak、holdout最適化、データ分割、再現性、成果物パス、実行コマンドに不備がないか。
8. ドキュメントに追記すべきこと、分割すべきこと、古くなりそうなこと。
9. Brain / GBrain に残すべき決定、インシデント、アーキテクチャ変更の漏れ。
10. 次に最も効果がありそうな改善候補。
11. 次回の開始プロンプトだけで、更新後の資料を正しく読んで作業を始められるか。
12. 次回の締めプロンプトだけで、作業後の改善反映サイクルを再実行できるか。

制約と体裁:

- 変更してよいのはcycle資料フォルダ配下とそのバックアップ作成だけ。実装コードや検証ロジックの追加変更はしない。
- フォルダの外（実装、設定、検証成果物、他の資料）を変える必要があると判断したら、勝手に変えず、理由と対象ファイルを示して確認する。
- 「単なる反省メモで終わらせず」、次のサイクルでそのまま使える形で反映する。
- 回答は結論を最初に。チャット出力は句点で改行。
- 完了報告の10項目: わかりやすい説明／良くなった点／悪くなった点または注意点／見落としチェックの結果／バックアップフォルダのパス／バックアップ確認結果／更新したcycle資料の一覧／次サイクルで使う貼り付けプロンプトの場所／Brain・GBrain更新の有無と保存先または未更新理由／次に優先したい改善候補。

### 11. 実際に記録・再利用された例（7本の通し）

記録した例:

| セッション | 置き場 | 記録した内容 |
|---|---|---|
| 3 | `projects/` | 第2世代のプロジェクトで、半自動メモリー規則を AGENTS.md に明記した判断 |
| 4 | `projects/` | 第3世代のプロジェクトで同じ規則を上部に置いた判断と次回の注意点 |
| 5 | `decisions/` | Goal候補の詳細スコープ（約1時間の2端末稼働、snapshot方式、転送経路、manifestとimport run logの分離、保存先、3コマンド、失敗時の扱い） |
| 5 | 決定メモ | Goalの正式化・開始 |
| 5 | 決定メモ | Goalの完了判断と、SMB共有へSQLite snapshotを直接作ると固まるという制約 |
| 5 | 追記 | Docker補足検証の結果 |
| 5 | `incidents/` | Windows SSH経由の `cmd` で `if exist` により `docker run` がスキップされた件（利用者が明示的に記録を指示） |
| 6 | `decisions/` | Goal正式化後の自動実行とコミット分割の方針 |
| 6 | メモ | シーケンス図資料の更新 |
| 7 | `projects/` | 候補の検証結果 |
| 7 | `projects/` | cycle資料の振り返り反映（運用ルール変更） |

再利用された例:

| 場面 | 何を読んで何に使ったか |
|---|---|
| セッション1 | 作業前に検索。ヒットなしを明言して作業（ヒットなしの扱いの例） |
| セッション3 | 採用決定・連携構成・用語集を読み、追記内容を既存方針に合わせた |
| セッション4 | セッション3のメモが見つかり、別プロジェクトに同じ運用を入れる根拠になった |
| セッション5（概要・相談） | 既存の決定（`collector export` の定義、SQLite exportが正式でCSVは補助、共有フォルダーは候補経路）を前提に置いて質問を組み立てた |
| セッション5（正式化） | Brainと正本資料の前提が一致していることを確認してからGoal資料を作った |
| セッション6 | 「試験導入してから正本化」「Blocking質問の抽出不足のincident」「統合基盤は正本ではない」の3メモが、どこを正本にするかの判断軸になった |
| セッション6（シーケンス図） | 直前に記録した「正式化後は自動実行」「1 Goal = 1 commit」の決定を読んで図に反映 |
| セッション7（開始時） | 重要ヒットが複数あり、原本を開いてから実装判断に進んだ |
| セッション7（締め） | 同じセッションの前半で書いた検証メモを原本として読み、反映先を絞った |

---

## 決めたこと

- GBrainは半自動モードで使う。全自動の取り込みはしない。記録は短く・判断中心・「次回のエージェントが知っていれば助かること」。
- 作業前に5種類のメモを検索し、ヒットなしでもその旨を明言する。検索結果だけで判断せず元Markdownを読む。
- 作業後は必ず「GBrain更新: あり / なし」とパスまたは理由を報告する。
- この規則を各プロジェクトの AGENTS.md に常時適用の節として入れる。位置は読まれやすい上部が望ましい（セッション4の判断）。
- AGENTS.md に運用ルール変更を縛る決まりがある場合は、利用者の明示承認による例外を安全境界に書き残す。
- 汎用テンプレートにはGBrain固有の記述を入れない。「長期記録」「プロジェクトに長期記録ルールがある場合」という一般表現にとどめる。
- Goal候補は正式化前に徹底的に詰め（専用スキル `refine-goal-candidate`）、正式化承認後はコミット直前まで自動実行。複数Goalは最後にまとめて確認し、コミットは 1 Goal = 1 commit。
- データ収集基盤のGoalについては「内容の詳細」6節の14項目。
- 作業サイクルの締めでは、バージョン付きバックアップ→同一性確認→資料更新→読み直し→長期記録の順に進める。

## うまくいかなかったこと・注意

- 初期状態のGBrainは、使っているだけでは一切更新されなかった（自動ingestion無効のため）。規則を AGENTS.md に入れて初めて記録が増え始めた。
- GBrainの検索が使えない場面があった。
  - 検索コマンドのタイムアウト（セッション4）。対象を正本フォルダに絞って直接確認した。
  - PGLiteのWASM初期化エラーで検索不能（セッション6）。元Markdownを `rg` で直接検索して代替した。
  - PowerShellから `gbrain` が見えない（セッション7）。WSL側のコマンドと正本フォルダを使った。
  - いずれも「Markdownが正本」という構成のおかげで代替が効いた。
- SMB共有（`/mnt/winshare`）の上にSQLiteのbackupを直接書くと固まり、exportがタイムアウトした。手順を「ローカルディスクでsnapshot作成・検証→共有へコピー」に改めた。
- Windows機へSSH越しに投げた `cmd` の次の形は、対象ファイルが存在しないと後ろの `docker run` まで実行されない。終了コード0・ログなし・DBなしという紛らわしい空振りになった。

  ```cmd
  if exist <DBファイル> del /q <DBファイル> && docker run ...
  ```

  対処はPowerShellで独立した文として実行すること。あわせて bind mount は `-v` より `--mount type=bind,...` を優先する。

  ```powershell
  Remove-Item <DBファイル> -ErrorAction SilentlyContinue
  docker run --mount type=bind,...
  ```

- SSH先のWindowsシェルと `wsl` の引用符が噛み合わず、確認コマンドが何度か崩れた。シンプルなファイル転送と展開に寄せて回避した。
- 2台目のWSLには `uv` が無かった。新規インストールは避け、別の実行形態にした。
- リモートの既存repoは古い未コミット変更を多く抱えていた。上書きせず、配布アーカイブを別ディレクトリに展開して実行した。
- 既存DBに過去の試験分が混ざっていると、manifestの推定範囲がDB全体になる。範囲は引数で明示する。
- 1時間のメイン検証はDocker上ではなかった。利用者に聞かれて初めて明らかになった点で、「何の上で動かしたか」は最初の報告に含めるべきだった（見立て）。
- スキル検証スクリプトは `PyYAML` が無く動かなかった。frontmatterは手動確認にとどまる。
- テンプレートを更新する際、意図せず「Brain 記録」という固有寄りの語を入れてしまい、利用者の指摘で直した。一般化したい文書では、更新のたびに固有語を検索して確認する必要がある。
- 音声入力の誤変換（「推奨」が別の語になる等）が複数あったが、文脈で解釈して進めている。
- 管理者権限が要る解析（Windowsコンポーネントストア）は通常権限では実行できない。

## 残課題

- brainの `templates/`、メモ作成スクリプト、定期レビューの自動化は提案のみ。実施の有無は不明。
- 短い版の指示文を各プロジェクトに、長い版をbrain側に置く、という推奨どおりの配置になったかは不明（実際は長い版が各プロジェクトに入った）。
- GBrainの検索エラー（PGLiteのWASM初期化）の原因と恒久対処は扱われていない。
- データ収集基盤: 定期exportの幅、UTC境界に揃えるか、重複期間、cleanup時期、保持日数、長期保存先。常時運用の開始。次のGoal（canonical merge、dedupe、gap検出）。設定キー `market.market` の改名判断。
- テンプレート: PPTX版の資料が未更新。テンプレートリポジトリと実例側の変更は未コミットのまま終わっている。
- 取引モデルのサイクル: 次の改善3点（長期ローリングの安定、コスト2倍時の耐性、資金配分の連続化）。liveに進むための未整備項目（live接続、API権限、注文上限、損失上限、kill switch、約定照合）。

## 生成物

- 半自動メモリーモードの指示文（長い版・短い版）。
- 取引モデルの研究プロジェクト2世代分の `AGENTS.md` への節の追加、brainの `projects/` メモ2本。
- データ収集基盤のプロジェクト:
  - 相談メモ `docs/plans/gc0005_collector_db_sync_import_detail.md`、候補の正本 `docs/goals/goal_candidates.md` の更新。
  - `docs/goals/GOAL-0005/`（`goal_contract.md`、`goal_state.md`、`cycle_01/cycle_plan.md`、`cycle_01/cycle_result.md`）、`docs/tasks/completed/TASK-0005/`（`task_brief.md`、`completion_report.md`）。
  - 実装 `export_import.py`、`cli.py` への3コマンド追加、テスト、`docs/runbooks/collector_db_import.md`。
  - Git管理外の成果物（`data\collector-exports\incoming\...` に4本、`import-runs\...`）。
  - コミット2本（Docker常駐collector基盤の整備／DB export/import基盤の追加）。
  - brainの決定メモ3本、追記1件、incident 1本。
- テンプレートのリポジトリ: `AGENTS.md`・Goal/Taskテンプレート・`start-next-goal`・`commit-with-plan` の更新、新スキル `refine-goal-candidate`、同梱スキル一覧3か所の更新、シーケンス図入り資料2本の更新、brainの決定メモとメモ各1本。
- 取引モデルの研究プロジェクト（自動化版）: 候補の実装・テスト・設定・検証パッケージ・戦略フロー文書（中身は対象外）、cycle資料12本の更新、`..._backup_v001`、brainの `projects/` メモ2本。
- 手元PC: Cドライブの削除候補一覧（削除は未実施）。
