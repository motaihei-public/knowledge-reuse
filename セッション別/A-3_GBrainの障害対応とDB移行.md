# GBrainの障害対応とDB移行

- 番号: A-3
- 種別: セッション（Codex）
- テーマ: 01

## 依頼と狙い

導入済みの GBrain（知識基盤。Codex から MCP 経由で検索する）が繰り返し壊れるようになった。このセッションで利用者は、(1) GBrain が特定の接続先を使っていないかの確認、(2) 自動修復用の定期タスクと関連ファイルの撤去、(3) 不調の診断と回復、(4) 毎回壊れる原因の調査、(5) 最も効く対策の選定、(6) DB を PGLite から PostgreSQL へ移す計画と実施、を順に頼んだ。狙いは「壊れるたびに作り直す」状態を終わらせること。

## 経過

### 1. 接続先の確認

利用者の問いは、GBrain が LAN 内のあるHTTPエンドポイント（アドレスは伏せる）を使っていないか、というもの。

調べた順:

1. 作業フォルダ内の記録を検索。該当のアドレスも GBrain 設定の文字列も無かった。
2. 環境変数、利用可能ツール、そのエンドポイント自体の応答を確認。このセッションには GBrain 専用ツールは見当たらなかった。エンドポイントは生きており、どのパスでも「想定外のエンドポイントまたはメソッド」という同じ JSON エラーを返した。
3. Codex の設定ファイルを確認。`mcp_servers.gbrain` があった。
4. `gbrain serve` のヘルプを確認し、HTTP サーバなのか stdio 型なのかを見た。

結論: エンドポイントのサーバは存在するが、Codex の GBrain 接続には使われていない。接続は次の形で、WSL Ubuntu 上の `gbrain serve` を起動する MCP サーバ方式（HTTP ではない）。

```toml
[mcp_servers.gbrain]
command = "wsl"
args = ["-d", "Ubuntu", "--", "bash", "-lc", "gbrain serve"]
```

回答の末尾には、Codex 標準メモリの該当行を根拠として引いた印が付いていた（メモリに brain への言及はあるが HTTP 接続先の設定は無い、という確認）。

### 2. 自動修復タスクと関連ファイルの撤去

利用者: 「gbrainに関するタスクスケジューラを消去し、関連ファイル・スクリプトも削除してください。※フォルダは残してよい」

手順:

1. 何が GBrain 関連かを実体で確認。見つかったのは Windows の定期タスク1件（PGLite の自動修復を定期実行するもの。名前にデータ収集基盤のプロジェクトの略称が入っていた）。
2. 関連資料から、このタスクが使う構成を把握: 自動修復の PowerShell スクリプト、インストール用スクリプト、スタートアップフォルダの `.cmd`、ローカルのアプリデータ配下の自動修復ログ。
3. タスクの実際の実行先を確認。リポジトリ内のスクリプトではなく、タスク用スクリプト置き場にある実行コピーだった。これも対象に加えた。
4. 削除: タスクの登録解除、実行コピー、リポジトリ側の元スクリプト、スタートアップの `.cmd`、自動修復ログ24件。フォルダ（タスク用スクリプト置き場の GBrain フォルダ、自動修復ログのフォルダ）は残し、中身を0件にした。
5. 確認: タスク一覧で GBrain のタスクは0件。GBrain／PGLite／タスク用スクリプト置き場を参照するタスクの実行設定も0件。ファイル確認コマンドは PowerShell の構文を直して再実行した。リポジトリ側のスクリプトは未追跡ファイルだったため、削除後の git の状態にも残らない。
6. 記録: 後から「なぜ無いのか」を確かめられるよう、撤去の決定を短いメモとして残すことにした。`gbrain put` は PGLite の WASM 初期化エラーで失敗したため、Markdown の正本フォルダ（WSL 内だが Windows 側から見える）へ決定メモを直接追加した。

### 3. 診断と回復

利用者: 「gbrainの調子が悪いみたいだから診断して回復させて」

症状:

- `gbrain search` が「PGLite が WASM ランタイムの初期化に失敗した」で落ちる。`gbrain list` も同じ。
- `gbrain doctor --fast` はDB確認を飛ばすため健康に見える。通常の `doctor` はDB接続不可。
- `gbrain serve` は起動中。

過去の障害メモ・決定メモ・構成メモ（Markdown 正本）を直接読み、既存の運用方針「PGLite は Markdown 正本から作り直せる索引。壊れたら退避して再構築する」を確認した。

回復手順:

1. `gbrain serve` を SIGTERM で止める。
2. 現在の `~/.gbrain/brain.pglite` を「.broken-<時刻>」という名前で退避。
3. `gbrain init --pglite`
4. `gbrain sync --repo ~/workspace/brain --full --no-embed --yes --json`
5. `gbrain embed --stale`

最初の復旧スクリプトは PowerShell 側の `$` 展開に食われて途中で止まった（GBrain 本体には変更が入る前）。PowerShell 側で PID と退避先を明示的に組み立てる形に変えてやり直した。

結果:

- 同期で 95 ページを取り込み、96 チャンクを作成。96 チャンクとも embedding 済み。
- `gbrain search`／`list`／`query --no-expand`／`get` が成功。
- `doctor` はDB接続・95 ページ・embedding 100% まで正常だが、`cycle_freshness` が未完了で総合は unhealthy。前回の復旧手順と同じく `gbrain dream --source default --json` を一度実行。
- `dream` は完走したが結果は partial。理由は lint の残り90件、孤立ページ95件、Anthropic のAPIキー未設定による take 提案の失敗で、復旧不能な障害ではない。
- 最終の `gbrain doctor --json` は warnings まで回復: DB接続 95 ページ、スキーマ版 107、embedding 100%、sync freshness ok、cycle freshness ok、stale locks ok。
- 残った警告: PGLite では pgvector 検査不可、リンクと timeline が薄く brain score が低い、JSONB 整合性検査不可、takes が0件、schema pack に後継あり。
- `gbrain serve` は新しい PID で立ち上がり直した。
- 今回の障害と復旧手順を incident として GBrain に保存した。

### 4. 「なんで毎回壊れるの?」の原因調査

利用者: 「なんで毎回壊れるの?原因教えて。調査して。」

Codex は「推測ではなく、どこまで証拠で言えるかを分けて整理する」と宣言して調べた。

調査の筋道:

1. 既存の incident／architecture メモを読み直す。一括読みは PowerShell の変数展開に邪魔され、明示パスに切り替えた。既存記録から、繰り返している症状は2種類と分かった。
   - `gbrain serve` が PGLite を握ったままで、CLI が詰まる。
   - PGLite の WASM 初期化そのものが落ちる。
2. 現在の実体を確認。設定は完全にローカル PGLite。再構築直後なので `postmaster.pid` もロックも無い。ただし壊れた退避フォルダが3世代あり、短い間に同じ索引を作り直してきた履歴があった。
3. バージョンと配置を確認。GBrain 0.41.26.0 は `@electric-sql/pglite 0.4.3` に固定。DB は WSL の ext4 上にあり、Windows ドライブ越しの入出力ではない（これは原因から除外）。
4. GBrain のロック実装を読む。次の2点が見つかった。
   - ロック実装のコメントに「PGLite は組み込み Postgres（WASM）で、同時に1接続。並行アクセスすると `Aborted()` になる」と明記されている。
   - 同じファイルで古いロックの閾値が5分（`STALE_THRESHOLD_MS = 5 * 60 * 1000`）。ロックを持つプロセスが生きていても、5分を超えると古い扱いでロックを強制削除する。
5. 上流の文書を確認。GBrain の ENGINES 文書では、PGLite の並行性は「単一プロセス」、Postgres は接続プール。PGlite の API 文書も参照。

結論: 主因は、同じローカル PGLite を `gbrain serve`（Codex の MCP として長時間動く）と直接の CLI が同時に開こうとすること。`serve` は5分以上生きるのが正常なので、5分で古い扱いにするロック判定と設計が噛み合っていない。

発生の筋書き:

1. Codex が `gbrain serve` を起動する。
2. `serve` が PGLite のDBを開いたままになる。
3. 5分以上経つ。
4. 別プロセスで `gbrain search` などを直接実行する。
5. ロック実装が「5分超だから古い」と判断し、生きている `serve` のロックを消し得る。
6. CLI が同じ PGLite を開こうとして、WASM が `Aborted()` で落ちる。
7. 索引が壊れ、再構築が必要になる。

補足: エラー文に出る「特定OS版の WASM 不具合」という案内は、この環境（WSL Ubuntu）の直接原因ではない見込み。GBrain 側のエラー分類が `Aborted()` を汎用の案内に寄せているだけ、という見立て。

この調査結果も incident として GBrain に保存した。

### 5. 対策の比較

利用者: 「だとすると、どういった対策が一番適切で効きますか?」

| 順位 | 対策 | 評価 |
|---|---|---|
| 1（本命） | WSL 内のローカル Postgres + pgvector へ移行 | 外部サービス不要。Markdown 正本も維持。MCP も CLI も同じ Postgres に通常の接続で入れるので、衝突の類型そのものが消える。最もバランスが良い |
| 2（次点） | Supabase などの Postgres へ移行 | 複数マシンから使うなら強い。外部サービス・認証・ネットワークへの依存が増える |
| 3（暫定） | PGLite のまま、`serve` と CLI を同時に使わない | CLI 診断の前に必ず `serve` を止める運用。踏み間違えやすく、根治ではない |
| 4（避けたい） | ロックの閾値だけ伸ばす、手動再構築でしのぐ | 単一プロセスの制約は残る。症状を遅らせるだけ |

推奨は1。実行前の確認は「ローカルの WSL 内 Postgres で進めてよいか」の1点だけ、とした。

### 6. 移行計画

利用者: 「もう移行計画を立てて実施してほしいです。まず、実行する前に計画を立てて教えてください。」

計画の前に確認したこと: 現構成は `engine=pglite`。WSL 内に Postgres は未導入。APT の候補に `postgresql-18` と `postgresql-18-pgvector` がある。`gbrain migrate --help` は詳細を出さないので、導入済みの実装（`migrate-engine.ts`）を直接読んで手順を確定した。導入時の決定メモにも「Postgres/pgvector は後段」と書いてあり、今は「常時 serve と CLI 利用が必要になった」というその条件に当たる。`sudo -n true` は通らないので、実施には sudo 権限が要る。

方針: WSL Ubuntu 内にローカルの PostgreSQL 18 + pgvector を入れる。`gbrain migrate --to postgres --url <接続文字列>` で移す。Markdown 正本と既存の PGLite は消さない。移行後は `serve` も CLI も同じ Postgres を見る。

手順（10項目）:

1. 事前退避。設定ファイル、PGLite の索引、Markdown 正本の状態を確認し、索引と設定を退避。
2. 競合停止。`gbrain serve` があれば SIGTERM で止める（PGLite を安全に読むため）。
3. Postgres 導入。`postgresql-18` と `postgresql-18-pgvector`。systemd 配下で起動できる状態にする。
4. DB とユーザー作成。DB 名・ユーザー名とも `gbrain`。パスワードはローカル用に生成し、接続文字列は GBrain の設定ファイルにだけ保存。
5. 拡張の有効化。
   ```sql
   CREATE EXTENSION IF NOT EXISTS vector;
   CREATE EXTENSION IF NOT EXISTS pg_trgm;
   CREATE EXTENSION IF NOT EXISTS pgcrypto;
   ```
6. 移行。`gbrain migrate --to postgres --url postgresql://gbrain:<password>@localhost:5432/gbrain`。実装上、ページ、チャンク、embedding、タグ、timeline、raw data、リンク、主要設定をコピーし、最後に設定ファイルを Postgres 向けに書き換える。
7. 再同期。`gbrain sync --repo ~/workspace/brain --full --no-embed --yes --json`、続けて `gbrain embed --stale`。
8. 検証。`gbrain doctor --json`、`gbrain search "<語>"`、`gbrain list -n 8`、`gbrain query "<語>" --no-expand`、`gbrain get <原因調査の incident>`。
9. Codex の MCP 確認。Codex 側の `gbrain serve` 設定はそのままでよい（GBrain 側の設定が Postgres になれば `serve` も Postgres につながる）。
10. 記録。決定と構成の更新を残す:「Postgres を標準DBにした」「PGLite は退避済み索引として残す」「今後は serve と CLI の同時利用可」。

ロールバック: 設定ファイルを退避前に戻せば PGLite 構成へ戻る。PGLite と Markdown 正本は消さないので復旧経路が残る。

注意点: 唯一の障害は sudo（パッケージ導入、サービス操作、DB ユーザー作成）。

### 7. 実施

利用者は、問題がなければ実行を始め、問題や質問が出たら作業を止めて尋ねるよう指示した。

1. 権限と現状を再確認し、root 経由で導入できることを確かめた。
2. バックアップ。事前確認では PGLite は正常、Markdown は100件、DB は約61MB。バックアップ名の時刻部分が PowerShell の展開に巻き込まれたので、名前を明示して取り直した。
3. PostgreSQL 18 と pgvector を導入（成功）。
4. DB・ユーザー・拡張の作成。PowerShell と bash の引用符が衝突したので一時スクリプトに切り替えた。スクリプト内の乱数生成が `pipefail` と相性の悪い書き方で一度止まり、そこだけ直して再実行。接続確認まで通った。
5. 移行1回目 → 停止。Postgres 側の初期スキーマ作成中、`gbrain` ロールに `BYPASSRLS` 権限が無く、スキーマのマイグレーションが v24 で止まった。PGLite と設定は未変更、Postgres 側は途中状態。Codex は「DB を作り直し、ロールに `BYPASSRLS` を付けて再実行」を提案し、利用者が承認。
6. 移行2回目 → 停止。v35 のマイグレーションで `EVENT TRIGGER` の作成が必要になり、これは `SUPERUSER` でないと作れない。Codex は「ローカル専用DBに限って `gbrain` ロールを superuser にする。今後のスキーマ更新でも権限不足で止まりにくくなる。権限は強くなる」と説明して確認を求め、利用者が承認。
7. 移行3回目 → 成功。97 ページが Postgres に移り、設定は `postgres` に切り替わった。
8. 再同期。100 件の Markdown のうち 5 件を新規・更新として取り込み、95 件は変更なし。古い embedding は 0 件。
9. doctor。接続・スキーマ・embedding は正常。唯一の fail は「移行後の default source で full cycle が未完了」。
10. `gbrain dream` を実行 → 途中の `conversation_facts_backfill` で「DB接続が無い（connect() が呼ばれていない）」というエラー。Codex は作業を止め、選択肢を2つ示した（移行は完了扱いにして別件として調べる／このまま原因を調べて回復させる）。推奨は後者で、利用者も後者を選んだ。

### 8. `dream` の接続切れの原因調査と回復

1. GBrain 内に同じエラーの既存記録は無かった。構成メモはまだ PGLite 前提だったので、回復後に更新することにした。
2. 失敗したフェーズは `conversation_facts_backfill`。本来は既定で無効のはずのフェーズ。
3. 単独フェーズを試そうとすると、失敗した `dream` の cycle ロックが残っていた。持ち主の PID はもう存在せず、DB 上のロックだけが残っていた（失敗時の後片付け漏れ）。ロックを消して単独フェーズを実行すると、正常に「無効」としてスキップした。つまりこのフェーズの常時設定の不良ではない。
4. `--source default` 付きの full cycle を走らせて再現させ、原因を特定した。`dream` の最初の `lint` フェーズが、補助のエンジンを `engine.connect({})` で開こうとし、既にあるモジュール単位のDB接続を「自分の接続」と誤認して切断していた。そのため後続のフェーズが「接続が無い」になる。
5. 導入済みの GBrain パッケージの `commands/lint.ts` に最小の修正を当てた。Postgres の場合だけ、lint 用の短期エンジンを独立した接続プールでつなぎ、親の接続を閉じないようにする。
6. `--source default` 用のロックも、PID は存在しないのに有効期限だけ未来のまま残っていた。doctor の期限判定では古い扱いにならない種類なので、PID の死亡を確かめたうえで消した。
7. 再実行で接続切れは消え、full cycle は最後まで通った。status は partial だが、理由は接続ではなく既存の lint・孤立ページ・APIキー系の警告。
8. 最終の doctor は warnings、失敗チェックなし。connection、schema_version、embeddings、sync_freshness、cycle_freshness、stale_locks はすべて ok。ページ数は 103、embedding の網羅率は 100%。
9. Markdown 正本に、Postgres 標準化の決定、`dream` 接続切れの incident、構成メモの更新（Postgres 前提）を書き、GBrain へ同期。追加した incident が検索と `get` で読めることを確認。
10. 作業フォルダに置いた一時スクリプトを片付けた。

## 内容の詳細

### 移行後の構成

```text
Codex Desktop（MCP・stdio）
   └ wsl 経由で gbrain serve
          ↓
GBrain（WSL Ubuntu）  engine = postgres
          ↓
PostgreSQL 18 + pgvector（WSL Ubuntu 内、ローカル専用）
   拡張: vector / pg_trgm / pgcrypto
   ロール gbrain: superuser（ローカル専用DBに限定）

知識の正: ~/workspace/brain（Markdown、Git）
旧 PGLite: 退避済み索引として残置
```

### 症状と原因の対応

| 症状 | 原因 | 対処 |
|---|---|---|
| CLI がロック待ちで止まる | `serve` が PGLite を保持中 | （PGLite 時代）serve を使っていない時に実行 |
| search／list が WASM 初期化失敗 | 単一プロセス前提の PGLite を serve と CLI が同時に開いた。5分で生存中のロックを古い扱いにする判定が引き金 | 索引を退避して再構築。根治は Postgres 移行 |
| `doctor --fast` は正常に見える | DB 確認を飛ばすため | 通常の doctor と実際の検索で確かめる |
| 移行が v24 で停止 | ロールに `BYPASSRLS` が無い | DB 作り直し＋権限付与 |
| 移行が v35 で停止 | `EVENT TRIGGER` 作成に superuser が必要 | ロールを superuser に（ローカル限定） |
| `dream` が「接続が無い」で失敗 | lint フェーズの補助エンジンが親の接続を切断 | `commands/lint.ts` に最小修正 |
| 失敗後に cycle ロックが残る | 後片付け漏れ。期限が未来のため doctor では古い扱いにならない | PID の死亡を確かめて手で削除 |

## 決めたこと

- GBrain の標準DBをローカルの PostgreSQL 18 + pgvector にする。`serve` と CLI の同時利用を可とする。
- PGLite の索引は消さず、退避済みとして残す（ロールバック経路）。
- `gbrain` ロールは、ローカル専用DBに限って superuser とする。
- PGLite 用の自動修復タスクと関連スクリプト・ログは撤去する（フォルダは残す）。
- 作業中に停止条件に当たったら止めて利用者に確認する。権限の引き上げは2回とも確認を取ってから実施した。

## うまくいかなかったこと・注意

- PowerShell から WSL へ渡すコマンドで、`$` の展開や引用符の衝突が繰り返し起きた（復旧スクリプト、バックアップ名、DB 作成、設定確認）。一時スクリプト化や明示的な組み立てで回避。
- `gbrain put` は PGLite が壊れている間は使えない。記録は Markdown 正本へ直接書く。
- 導入済みパッケージへの手当て（`lint.ts`）は、GBrain を更新すると失われる可能性がある（見立て。セッション内では未検証）。
- `dream` の partial は残る（lint の残り、孤立ページ、APIキー未設定）。
- エラー文の案内（特定OSの WASM 不具合）は当てにならなかった。

## 残課題

- doctor の警告（リンク密度、takes 未使用、schema pack の更新）。
- `dream` の lint 残りと孤立ページの整理。
- 当てた修正の上流での扱い（不明）。
- 最初に問われた LAN 内エンドポイントが何のサーバなのかは特定していない（GBrain に使われていないことだけ確認）。

## 生成物

- WSL Ubuntu 上の PostgreSQL 18 + pgvector と、GBrain 用のDB・ロール。
- Postgres 向けに切り替わった GBrain 設定。
- `commands/lint.ts` への最小修正。
- Markdown 正本への記録: 自動修復タスク撤去の決定、WASM 再構築による復旧の incident、PGLite 共有アクセスが根本原因だとする incident、ローカル Postgres 標準化の決定、`dream` の lint 切断の incident、構成メモの更新。
- 退避された PGLite 索引（壊れた世代と、移行前の正常な世代）。
