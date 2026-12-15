# Claude Code 単独長期運用のための「失敗→指摘→決まり→強制」学習ループ設計
- 番号: M-03
- 種別: 資料（Claude の調査レポート）
- テーマ: 05

## この資料は何か

- 作成元: Claude に調査を依頼して得た設計レポート。公式ドキュメント、研究論文、コミュニティ実装を調べ、出典71件を付けている。
- 問い: 1人で Claude Code を長く使う環境で、エージェントの失敗と利用者の指摘を次回以降に生かす仕組みをどう作るか。利用者の仮説「再発の多くは知識不足ではなく、完了の定義と効果の確認が欠けていることによる」が正しいかも検証する。
- 題材になった失敗2件:
  1. 受け付けで止まり効果を確かめない（ジョブ起動コマンドは受理されたが、実際には動いていなかった）
  2. 書いた場所と読まれる場所の食い違い（変更がダッシュボードに反映されない）
- 前提と制約: ファイルとgitで完結させる。常時読み込む文脈を増やさない。手作業を増やさない。使用量を増やさない（長時間の見張りをさせない）。手元PCは Windows、ほかに GPU機と記録用のLinux機がある。ローカルLLMの推論サーバーが使える。既存の「台帳とダッシュボード」の仕組みがある。
- 失敗の2分類: A型＝機械が判定できる失敗、B型＝人の指摘で分かる失敗。

## 全体の結論

- 仮説は「おおむね正しい」と判定。ただし範囲は限られる。冒頭の2件は知識不足ではなく、「完了の定義」と効果の実測が欠けていたことによる失敗。
- 教訓を文章で溜めるだけでは止まらない。中心に置くのは **Stop フックによる「実測の証拠がなければ完了と言わせない」関門**。
- 教訓はツール呼び出しに連動して必要な分だけ差し込む。再発したものや機械的に検査できるものは、フックと検査スクリプトに格上げする。
- 好みや意図の食い違い（B型の一部）は検証だけでは防げないので、教訓の蓄積と短い確認が要る。
- 推奨構成は、ファイルとgitで完結する5段の昇格ラダー: 出来事ログ（自動）→ 教訓カード（1件1ファイル、適用条件・理由・反例・検証方法つき）→ ツール呼び出し連動の差し込み → スキル／チェックリスト → フック／検査スクリプト。
- 中核になるフックは4つ。

| フック | 役割 |
|---|---|
| Stop | 未検証の義務があれば1回だけ差し戻す |
| PostToolUse | 起動・編集を検知して検証義務を登録する |
| UserPromptSubmit | 指摘らしい発話を記録待ちに入れる |
| PostToolUseFailure | 失敗を自動記録する |

- ローカルLLMは、会話記録からの教訓下書きと重複検出という後処理にだけ使う。
- 最初の半日でやるのは「検証義務＋Stop関門＋verify.py」の3点。これで冒頭の2件は構造的に「完了報告」まで進めなくなる。
- 指摘の自動検出は精度が低いので自動で決まりにはしない。週1回10分の確認を経て昇格させる。

## 章ごとの内容

### 1. 要約：推奨構成

**4つの原則**

1. 完了＝効果の実測。「コマンドが受理された」は完了ではない。完了を名乗れるのは、プロセスが生きていてログが進んでいる、あるいはダッシュボードが実際に読む場所に変更が現れている、という実測があるときだけ。この判定を Stop フックで強制し、検証は1回だけ行う（見張りにしない）。
2. 教訓は「強さ」で管理する。RCA² の対策階層（強い＝強制・設計変更、中間＝チェックリスト・ソフトウェアの警告、弱い＝教育・方針）に倣い、教訓ごとに今どの強さにいるかを持たせる。再発したら一段上げる。
3. 常時読み込む文脈は増やさない。CLAUDE.md に足すのは「完了の定義」の数行だけ。個々の教訓は、該当するツール呼び出しや発話が来たときだけ最大3件差し込む。
4. 人の指摘は自動で決まりにしない。検出は自動、下書きはローカルLLM、昇格は人が週1回承認する。

**構成要素（層の定義）**

| 層 | 置き場所 | 作るもの | 読み込み |
|---|---|---|---|
| 出来事 | `learning/events/YYYY-MM.jsonl` | フック（自動） | 読まない（後処理のみ） |
| 指摘の記録待ち | 同上（`type: B-candidate`） | UserPromptSubmit フック | 読まない |
| 教訓カード | `learning/lessons/L-xxxx-*.md` | `/lesson` スキル、ローカルLLMの下書き | 該当時のみ差し込み |
| 常時の決まり | `CLAUDE.md`、`.claude/rules/` | 昇格時のみ | 毎セッション（paths 付きのルールは該当ファイルに触れたときのみ） |
| 手順 | `.claude/skills/*` | 昇格時 | 起動時は説明文のみ |
| 強制 | `.claude/hooks/*`、`learning/verify/*` | 昇格時 | 文脈を消費しない |

### 2. 仮説の検証

- 2件とも「検証の欠落」型。1件目は受理（acknowledgement）と効果（effect）の取り違え。2件目は書き込み先と読み取り元の不一致で、読み取り側を実測すれば必ず見つかる。どちらも規則を知らなかったことが原因ではなく、終了の時点で効果を観測しなかったことが原因。
- 文章の規則が効きにくい根拠:
  - 公式のメモリ文書が CLAUDE.md とメモリを「context, not enforced configuration」と書き、確実に止めたいものは PreToolUse フックで扱うよう案内している。
  - RCA² の対策階層（IHI Action Hierarchy Tool）が、訓練・方針・注意喚起を「弱い対策」、強制機能（forcing function）を「強い対策」とし、各レビューで少なくとも1つは強いか中間の対策を入れるよう求めている。
- 自己点検だけでは足りない根拠: Huang ら（arXiv:2310.01798, ICLR 2024）は、外部フィードバックなしの「内在的な自己修正」では推論性能が上がらず、むしろ下がる場合があると報告。「終わる前に自分で見直せ」という文言より、外部の状態（プロセス、ファイル、HTTP応答）を読む検証のほうが有効。
- 限界: B型の中には「期待と違う」という好みや意図の不一致があり、実測では判定できない。ユーザーの編集から好みを文章として推定する PRELUDE/CIPHER（arXiv:2404.15269, NeurIPS 2024）がこの種類を対象にしている。ここは教訓カードと短い確認で扱う。

この資料には「実験／観察／主張」のような根拠の区分ラベルは無い。代わりに、Claude Code の仕様について「公式で確認」「二次資料のみ」「未確認」の3段階を付けている（5章の表）。

### 3. 手法の比較

「この環境への適否」の評価軸は3点: ファイルとgitで完結するか、常時の文脈を増やさないか、手作業が増えないか。記号は ◎＝中心的に採用、○＝一部採用、△＝発想のみ。

| 手法 | 何を記録 | どう一般化 | いつ取り出す | 更新・削除 | 適否と採る要素 |
|---|---|---|---|---|---|
| Reflexion (2303.11366) | 試行ごとの言語による振り返り | 同じ課題の再試行用メモ | 次の試行 | エピソード単位のバッファ | △ 課題をまたいだ再利用には弱い。「外部シグナルを読んで振り返る」点だけ採用 |
| ExpeL (2308.10144) | 成功・失敗の軌跡と洞察 | 成功と失敗の対比から洞察を抽出 | 課題の類似度で検索 | ADD/EDIT/UPVOTE/DOWNVOTE。重要度が0で削除（初期値2） | ◎ 投票と0で削除する仕組みを「再発回数／反証回数」として採用 |
| Voyager (2305.16291) | 実行可能コードのスキル庫 | 自己検証を通ったコードだけ登録 | 説明文で検索 | 追加中心 | ○ 「検証済みの手順だけをスキルにする」を採用 |
| Generative Agents (2304.03442) | 全経験の自然言語記録 | 定期的に上位の振り返りを合成 | 新しさ・重要度・関連度 | 合成で積み上げる | △ 週次レビューの発想のみ |
| AWM (2409.07429) | 成功軌跡から抽出したワークフロー | 共通手順を抽出 | 課題に応じて提示 | オンラインで追加 | ○ 相対成功率 +24.6%／+51.1%（Mind2Web／WebArena）。ただしオンラインでは軌跡を評価する判定器の正しさが前提 |
| Dynamic Cheatsheet (2504.07952) | 戦略・コード片 | 自分で整理する短いメモ | 毎回全体、または検索して合成 | キュレーターが書き換え | ○ AIME で Claude 3.5 Sonnet の正答率が2倍超、GPT-4o の Game of 24 は10%→99%（Suzgun ら）。「短く移植可能な断片」の方針を採用 |
| ACE (2510.04618, ICLR 2026) | 項目化したプレイブック | Generator/Reflector/Curator の3役 | 全体を文脈に | 差分だけ追記し、全面書き換えはしない | ◎ 全面書き換えで詳細が消える「context collapse」と「brevity bias」を避けるため、カード単位の差分更新を採用 |
| RACE (2612.03366) | 規則ごとの効用推定 | 規則単位の変異・評価・選択 | 全体 | 効用の低い規則を淘汰 | ○ ACE の「playbook-as-log」は肥大化すると指摘。最終的な規則数は21〜43。上限と淘汰の根拠として採用 |
| ReasoningBank (2509.25140) | 自己判定した成功と失敗から抽出した推論戦略 | 失敗からも抽出 | 検索 | 統合 | ○ 失敗から学ぶ点を採用。自己判定の誤りには注意 |
| MemGPT/Letta | 文脈内のメモリブロックと外部保存 | エージェントが自分で編集。睡眠時間（sleep-time）エージェントが整理 | 常時（ブロック） | 自己編集 | △ 常駐ランタイムが必要。「本作業の外で整理する」発想のみ採用（＝ローカルLLMの後処理） |
| Mem0 (2504.19413) | 会話から抽出した事実 | 抽出→類似検索→ADD/UPDATE/DELETE/NOOP | 埋め込み検索 | 矛盾は DELETE | ○ 4操作の語彙を教訓の更新操作に採用。サービス自体は不要 |
| A-MEM (2502.12110) | 属性つきノート（Zettelkasten） | ノート間のリンクと既存ノートの更新 | 検索 | 新しい記憶が古い記憶を更新 | △ 「関連カードへのリンク」欄だけ採用 |
| LangMem | 意味・エピソード・手続きの3種類の記憶 | プロンプト最適化（metaprompt/gradient） | ストア検索 | システムプロンプトを更新 | △ LangGraph 前提。手続き記憶をプロンプト差分として扱う考え方は参考になる |
| PRELUDE/CIPHER (2404.15269) | ユーザー編集の差分 | LLMが編集から好みを文章化 | 文脈が近い過去を検索 | 集約 | ◎ B型の中心。「編集・指摘→好みの記述」をカードの `rule` に、文脈を `applies_when` にする |
| 自然発生フィードバック抽出 (2407.10944) | 会話中の指摘 | 5分類で抽出 | ― | ― | ◎ 自動検出の精度の目安 |
| claude-reflect (GitHub) | 指摘・肯定・好み | 正規表現で捕捉し、`/reflect` 実行時に意味検証 | CLAUDE.md へ反映 | 重複統合・矛盾検出 | ○ 実装はある。精度の公表値はない |
| superpowers verification-before-completion | ― | 「新しい検証の証拠なしに完了を主張しない」スキル | スキル起動時 | ― | ○ 文言は採用。ただしスキルは任意に発動するため、Stop フックで裏付ける |
| 非難しない事後検証・RCA²・CAPA・ポカヨケ・チェックリスト | 出来事と寄与要因 | 5回のなぜ → 対策の強さで選ぶ | 再発時 | 対策の効果を測定 | ◎ 昇格基準の骨格 |

**表から導いた結論**

- 研究系の手法の多くは「抽出→検索して差し込み」で効果を出している。
- 一方で、肥大化（RACE）、詳細の消失（ACE）、評価器の誤り（AWM、ReasoningBank）が繰り返し課題になっている。
- そこで設計の芯を3点にする: 1件1ファイルの差分更新、件数の上限と淘汰、外部の実測で判定。

### 4. 人の指摘からの学習（B型、重点）

**4.1 研究の知見**

- 編集から好みを推定する（PRELUDE/CIPHER）: 元の出力と編集後の出力を LLM に見せて「この編集が示す好み」を文章化し、文脈が近い過去の好みを検索・集約して次の生成に使う。学習した好みは真の好みと有意に類似する。文章なので利用者が読んで直せる。
- 自然な会話中の指摘は多い（Don-Yehiya ら、arXiv:2407.10944）: LMSYS-Chat-1M から手作業で注釈した223会話のうち77会話（約34.5%）に計101件のフィードバックがあり、全体として約30%の会話に指摘が含まれる。内訳は、言い直し37、訂正つきの指摘18、訂正なしの指摘13、確認要求24、肯定9。分類はこの5つ。

**4.2 短く抽象的な指摘から原因と適用範囲を特定する手順**（`/lesson` スキルに書く順）

1. 解釈を1行で復唱する。「指摘の解釈：A が B になっていない／範囲：今回のジョブ起動全般」。誤っていれば利用者が一言で直せる形にする。開いた質問より負担が小さい。
2. 期待と実際を観測で埋める。「期待」には利用者が見るもの（ダッシュボード、GPU使用率）、「実際」には実測値を書く。差がそのまま原因の手がかりになる。
3. 原因を「知識／手順／検証／意図」の4つに分ける。原因が「検証」なら、決まりではなく検証義務を追加する。「意図」なら好みカードを作る。
4. 確認の質問は、2つの解釈で修正内容が変わるときだけ挟む。
   - 根拠: Ambig-SWE（arXiv:2502.13069）では、エージェントは促されない限り質問せず、明示的に促しても仕様が足りない入力と足りている入力を見分けるのが難しい。
   - 質問した場合の効果は大きく、SWE-Bench Verified の仕様不足版では対話によって非対話設定より最大74%改善した（Vijayvargiya ら）。
   - ただし Asking What Matters（arXiv:2604.14624）によると、質問を増やしても性能は頭打ちか低下する。
   - 「指示か感想か」が曖昧なとき: 感想として記録だけしておき、同じ趣旨が2回目に来たら指示として昇格させる。

**4.3 過剰な一般化と狭すぎる記録を避ける書式**

1件のカードに必ず次の4つを持たせる。

- `rule`: 命令形で1文。検証できる形にする（公式文書も「検証できる具体的な指示」を推奨）
- `applies_when`: コマンドの正規表現、パスの glob、作業の種類
- `not_when`: 反例。過剰な一般化を止める
- `why`: 理由。適用範囲を判断する根拠になる

さらに `evidence` に元の出来事のIDを入れる。狭すぎる記録は「同じ原因の出来事が2件以上つながったら `applies_when` を広げる」形で育てる。

**4.4 自動検出の精度と運用上の帰結**

- 研究での精度（Don-Yehiya ら。4bit量子化した Mixtral-8x7B-Instruct、5分類プロンプト）: 134件を出し、正解は58件。範囲単位で適合率0.43±0.05・再現率0.58±0.06（1000回のブートストラップ）。分類まで一致させると0.28／0.38。人どうしの一致度も κ=0.65 にとどまる。分類なしのプロンプトでは693件の候補を出し、正解と一致したものは0件。
- 実装例（claude-reflect）: 正規表現で即時に捕捉し、`/reflect` 実行時に `claude -p` で意味検証して誤検出を除く。v3.3.0 では63個の正規表現をやめ、短いプロンプトごとにモデルで判定する方式に移った。精度の測定値は公開されていない。
- 帰結: 自動検出は「記録待ちに入れる」までにとどめ、決まりにするのは人の承認後。正規表現は日本語向けに少数で十分。誤検出は週次レビューで捨てる。

### 5. Claude Code で使える部品

参照したのは公式の hooks reference と memory のページ。ページに版の表記は無いが、本文には v2.1.314 までの版の条件が書かれている。

**5.1 フックの種類（公式の一覧）**

| 種類 | イベント |
|---|---|
| セッション単位 | `SessionStart`、`SessionEnd`、`Setup` |
| ターン単位 | `UserPromptSubmit`、`UserPromptExpansion`、`Stop`、`StopFailure`、`Interrupt` |
| ツール | `PreToolUse`、`PermissionRequest`、`PermissionDenied`、`PostToolUse`、`PostToolUseFailure`、`PostToolBatch` |
| サブエージェント・タスク | `SubagentStart`、`SubagentStop`、`TaskCreated`、`TaskCompleted`、`TeammateIdle` |
| 文脈 | `InstructionsLoaded`、`PreCompact`、`PostCompact` |
| 環境 | `ConfigChange`、`CwdChanged`、`DirectoryAdded`、`FileChanged`、`WorktreeCreate`、`WorktreeRemove` |
| その他 | `PreSkillShellCommand`、`PreModelSwitch`、`PostModelSwitch`、`Notification`、`MessageDisplay`、`Elicitation`、`ElicitationResult` |

ハンドラの型と主な設定:

- 型は `command`／`http`／`mcp_tool`／`prompt`／`agent` の5つ。`agent` は実験的と明記されている。
- `if` 欄（権限ルールの構文、例 `Bash(git *)`）で引数まで絞れる。効くのはツール系イベントだけ。
- Windows では `shell: "powershell"` を指定するか、`args` を使う exec 形式を使う。exec 形式では `command` が実在する実行ファイルでなければならない。

本設計で使う挙動と確認状況:

| イベント | 使い方 | 確認状況 |
|---|---|---|
| `Stop` | `decision:"block"`＋`reason` で終了を止め、続行させる。終了コード2も同じ効果 | 公式 |
| `Stop` の入力 | `stop_hook_active`、`last_assistant_message` | 二次資料。公式の該当節は取得範囲外 |
| `Stop` の連続続行上限 | 8回 | 二次資料 |
| `PostToolUse` | `additionalContext` を返す。止めることはできない（ツールは実行済み） | 公式 |
| `SessionStart` | 文脈の追加のみ | 公式 |
| `UserPromptSubmit` | `additionalContext` | 二次資料。標準タイムアウト30秒も二次資料 |
| 文字数上限 | 注入できる文字列は1万字まで。超過分はファイルに逃がされる | 二次資料（公式文の引用あり） |
| `PreToolUse` の `additionalContext` | 公式の該当節は未取得。代わりに PostToolUse（公式で確認済み）で注入する設計にしてある | 未確認 |

**5.2 役割分担と読み込み**

| 部品 | 読み込み | 文脈の消費 | 本設計での役割 |
|---|---|---|---|
| CLAUDE.md | 毎セッション全文（4MiB超は読まない）。下位ディレクトリのものは該当ファイルに触れたとき | 全文。200行未満を推奨し、長いほど遵守が落ちると明記 | 「完了の定義」の数行のみ |
| `.claude/rules/*.md` | `paths` なしは毎回。`paths` ありは該当ファイルを Read/Write/Edit したとき | 該当時のみ | 昇格したパス限定の決まり |
| auto memory | `MEMORY.md` の先頭200行か25KBまで。個別ファイルは必要時 | 索引分 | 既存の user/feedback 型メモリはそのまま使う。教訓カードとは分ける |
| スキル | 説明文は常時、本文は起動時 | 説明文分 | `/lesson`、`/lesson-review`、`verify-effect` |
| サブエージェント | 起動時に別の文脈 | 主の文脈を汚さない | 週次レビューでカードの重複判定をさせてもよい |
| プラグイン | フック・スキル・コマンドをまとめて配布する単位 | ― | 1人運用なら不要。プロジェクトの `.claude/` で足りる |
| `/doctor prompt-audit` | 手動 | ― | 指示ファイルの矛盾・古さを監査。v2.1.283 以降 |

**5.3 セッション記録**

- 保存場所と形式: `~/.claude/projects/<作業ディレクトリをダッシュ化した名前>/<session-id>.jsonl` に JSONL で保存。サブエージェントの記録は `<session>/subagents/`（公式「Explore the .claude directory」）。
- 保持期間: 既定は30日で、`cleanupPeriodDays` で変更できる。v2.1.248 以降、デスクトップアプリで開始・継続したセッションは年齢に関係なく保持される（`desktopSessionCleanupPeriodDays` で期限を設定可能）。
- 後処理での利用: 書式は内部仕様で版ごとに変わると公式に明記されている（二次資料による引用）。後処理スクリプトは `type`／`message`／`content` を防御的に読み、壊れても学習ループ全体が止まらない作りにする。フックの入力には `transcript_path` が渡される。

**5.4 コミュニティ実装の証拠の強さ**

| 実装 | 証拠 |
|---|---|
| claude-reflect | コード、テスト用ディレクトリ、版ごとの更新記録（Windows のパス区切り修正、誤検出対策など）があり、動く実装として信頼できる。効果（再発の減少）の測定はない |
| obra/superpowers の verification-before-completion | スキル本文は公開されている。効果の測定はなく、主張にとどまる |
| フック解説記事（totalum、hindsight など） | 設定例の紹介。運用で効果が出た証拠はない |

### 6. 推奨設計

**6.1 ディレクトリ構成**

```
<project>/
  CLAUDE.md                       # 「完了の定義」節を追加（8行以内）
  .claude/
    settings.json                 # フック登録
    hooks/  capture_feedback.py  track_obligation.py  stop_gate.py
            log_failure.py  inject_lessons.py  _common.py
    skills/ lesson/SKILL.md  lesson-review/SKILL.md  verify-effect/SKILL.md
    rules/                        # 昇格したパス限定の決まり
    state/                        # セッションごとの検証義務（.gitignore）
  learning/
    events/YYYY-MM.jsonl          # A型の自動記録とB型候補（git管理）
    inbox/                        # ローカルLLMの下書き（未承認）
    lessons/L-0001-ack-is-not-effect.md ...
    index.json                    # build_index.py が生成
    verify/verify.py  targets.json
    tools/build_index.py  triage_local_llm.py  metrics.py
```

**6.2 教訓カードの書式（A型とB型で共通、`kind` で区別）**

A型とB型を別の書式にすると照合や昇格の処理が二重になるので共通にし、B型だけが `feedback_quote` と `interpretation` を持つ。

```markdown
---
id: L-0001
kind: A            # A=機械判定 / B=人の指摘
status: enforced   # candidate / active / enforced / retired
strength: strong   # weak(文章) / intermediate(差し込み・チェックリスト) / strong(フック・検査)
triggers:
  cmd_regex: ["ssh\\s+<GPU機>\\S*.*(nohup|Start-Process|python\\s+\\S*train)", "jobctl\\s+start"]
  path_glob: []
  prompt_kw: ["起動", "走らせ"]
rule: "ジョブ起動後は verify.py job で生存とログ進行を1回確認してから完了と報告する"
applies_when: "GPU機・記録機で長時間プロセスを起動したとき"
not_when: "即時に終わるコマンド（終了コードと出力で判定できるもの）"
why: "nohup/Start-Process は受理だけで0を返す。起動直後の例外や環境変数の不足は受理の後に起きる"
verify: "python learning/verify/verify.py job --last"
discovered_by: feedback   # auto / feedback
feedback_quote: "動いてないよ"
interpretation: "起動コマンドは成功したが、プロセスが数秒で落ちていた"
cause_class: verification # knowledge / procedure / verification / intent
evidence: ["E-<出来事ID>"]
recurrences: 2
last_triggered: <最後に発火した日>
last_confirmed: <最後に正しいと確認した日>
links: ["L-0002"]
---
状況／行ったこと／期待／実際／修正 を各1〜2行で。
```

**6.3 CLAUDE.md への追記（常時読み込むのはこれだけ）**

```markdown
## 完了の定義
- 「完了」「動いた」「反映した」は、効果を実測した後にだけ書く。受理・終了コード0は効果ではない。
- 効果の実測は `python learning/verify/verify.py <種類>` を1回。見張らない。失敗したら原因を書いて止まる。
- 実測できないときは報告の先頭に【未検証】と書き、何を見れば確認できるかを1行で示す。
- 利用者の指摘を受けたら、修正前に「解釈：…／範囲：…」を1行で述べ、修正後に /lesson を実行する。
```

**6.4 フックの設定例（`.claude/settings.json`）**

```json
{
  "hooks": {
    "UserPromptSubmit": [{ "hooks": [{ "type": "command", "command": "python",
      "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/capture_feedback.py"], "timeout": 10 }]}],
    "PostToolUse": [{ "matcher": "Bash|PowerShell|Edit|Write", "hooks": [
      { "type": "command", "command": "python",
        "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/track_obligation.py"], "timeout": 10 },
      { "type": "command", "command": "python",
        "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/inject_lessons.py"], "timeout": 10 }]}],
    "PostToolUseFailure": [{ "matcher": "Bash|PowerShell", "hooks": [{ "type": "command",
      "command": "python", "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/log_failure.py"], "async": true }]}],
    "Stop": [{ "hooks": [{ "type": "command", "command": "python",
      "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/stop_gate.py"], "timeout": 15 }]}]
  },
  "cleanupPeriodDays": 365
}
```

**6.5 フックの本体（Python 標準ライブラリだけで動く。各スクリプトの役割と動き）**

| スクリプト | イベント | 動き |
|---|---|---|
| `_common.py` | （共通） | `CLAUDE_PROJECT_DIR` を根にする。標準入力の JSON を読む `read_input`。出来事を `learning/events/<年月>.jsonl` に時刻つきで追記する `append_event`。セッションIDごとの状態ファイル `.claude/state/<session_id>.json`（中身は `pending`＝未検証の義務、`injected`＝差し込み済みのカードID）を読む `state` と書く `save`。`hookSpecificOutput.additionalContext` を出力する `emit` |
| `track_obligation.py` | PostToolUse | `targets.json` を読み、ツール入力の `command` が `cmd_regex` に合うか、`file_path`（区切りを `/` に直す）が `path_glob` に合えば、`pending` にその義務（`verify` と `why`）を登録する。ツール出力に `VERIFY-OK <id>` が現れたら、その義務を `pending` から外す |
| `stop_gate.py` | Stop | `pending` が空、または最後の返答に「【未検証】」が含まれていれば素通し。`stop_hook_active` が真（2回目）なら止めずに `unverified-stop` を出来事に記録して通す。それ以外は `decision:"block"` を返し、理由に「効果が未実測の操作がある。各1回だけ実行して結果を報告。見張りは不要。実行できない場合は先頭に【未検証】と書いて終了」と、義務ごとの検証コマンドと理由の一覧を付ける |
| `inject_lessons.py` | PostToolUse | `index.json` から `status` が `active` か `enforced` で、このセッションでまだ差し込んでいないカードのうち、コマンドの正規表現かパスの glob が合うものを最大3件選ぶ。`injected` に記録し、`lesson-injected` を出来事に残し、`[ID] rule（例外: not_when）` の形で差し込む |
| `capture_feedback.py` | UserPromptSubmit | 発話が300字以内で、指摘らしい日本語の正規表現に合えば、`B-candidate`（セッションID、発話、`transcript_path`）を出来事に追記し、「指摘の可能性。修正前に『解釈：…／範囲：…』を1行で述べ、修正と実測の後に /lesson を実行」を差し込む。誤検出は週次レビューで捨てる前提 |
| `log_failure.py` | PostToolUseFailure | `tool_name`、`tool_input.command`、`tool_response` の先頭500字を `type: A-failure` として追記するだけ（非同期実行） |

`capture_feedback.py` の検出パターン:

```
(違う|ちがう|そうじゃな|動いてな|反映され|なってな|確認した[？?]|また同じ|前も|じゃなくて|期待と)
```

出来事の `type` の語彙: `B-candidate`、`A-failure`、`lesson-injected`、`unverified-stop`。

**6.6 検証スクリプト（1回きりで見張らない）**

`targets.json` の例:

```json
[{"id":"job","cmd_regex":["ssh\\s+<GPU機>\\S*.*(nohup|Start-Process|train)","jobctl\\s+start"],
  "verify":"python learning/verify/verify.py job --last","why":"受理≠起動成功"},
 {"id":"dashboard","path_glob":["*/dashboard/sources/*","*/collector/*.py"],
  "verify":"python learning/verify/verify.py dashboard --changed","why":"書いた場所≠読まれる場所"}]
```

`verify.py` の骨格（ホスト名、パス、台帳の読み方は環境に合わせて置き換える前提）:

- `job --last`: 台帳の最新エントリ（`ledger/last_job.json`）を読み、ssh でプロセスの生存を確かめる（`Get-Process -Id` や `pgrep -f` に相当するコマンド）。次にログのサイズを測り、20秒待ってもう一度測る（有限の2点だけ）。生存していてサイズが変わっていれば `VERIFY-OK job`、そうでなければ `VERIFY-FAIL job` を、`alive=` と `log 前->後` つきで出す。
- `dashboard --changed`: `learning/verify/dashboard_map.json`（`read_from` に読み取り元の機械とパス、`expect_newer_than_s` に許容する古さの秒数。例は600）を読み、読み取り元ファイルの更新時刻を ssh の `stat` で取り、許容内なら `VERIFY-OK dashboard`、そうでなければ `VERIFY-FAIL dashboard read_from=<パス>` を出す。
- 終了コードは成功0、失敗1。
- 要点: ダッシュボードの検証は**ダッシュボードの読み取り元**（`read_from`）を見る。書き込み先を見ても意味がない。既存の「台帳とダッシュボード」の突き合わせ機能が読み取り元の定義を持っているなら、それを `dashboard_map.json` の代わりに使う。

**検証義務の登録と解除の流れ（まとめ）**

1. 登録: 起動コマンドや対象ファイルの編集が `targets.json` に合うと、`track_obligation.py` がセッション状態の `pending` に義務を入れる。
2. 解除: `verify.py` の出力に `VERIFY-OK <id>` が出ると、次の PostToolUse で義務が外れる。
3. 差し戻し: 義務が残ったまま終わろうとすると Stop が1回だけ止める。
4. 逃げ道: 実測できないときは報告の先頭に【未検証】と書けば終了できる。2回目の Stop は通し、`unverified-stop` として記録に残る。
5. 持ち越しの仕組み（次のセッションへ引き継ぐ台帳）はこの資料には無い。状態はセッション単位。

**6.7 スキル本文案**

`.claude/skills/lesson/SKILL.md`:

```markdown
---
name: lesson
description: 利用者の指摘または失敗の後に、教訓カードを1件作成・更新する
disable-model-invocation: true
---
1. learning/events の直近の B-candidate / A-failure を読む。該当がなければ会話から状況を要約する。
2. 「解釈／期待（利用者が見るもの）／実際（実測値）」を埋める。2つの解釈で修正が変わる場合のみ利用者に1問だけ確認する。
3. 原因を knowledge / procedure / verification / intent に分類する。verification なら targets.json に検証条件を足すことを第一案にする。
4. learning/lessons を grep し、同じ原因のカードがあれば新規に作らず recurrences+1、evidence 追記、applies_when の見直しを行う（ADD/UPDATE/NOOP）。
5. 新規なら 6.2 の書式で status: candidate。rule は検証可能な1文、not_when を必ず書く。
6. python learning/tools/build_index.py を実行し、lint エラーを0にする。
```

`lesson-review`（週1回、10分）の手順:

- inbox と candidate を一覧し、各件を承認・統合・破棄する
- 昇格基準（6.8）に当てはまるものを提示する
- 90日間差し込まれていないカードは retired を提案する
- 矛盾の候補（同じ trigger で rule が逆向きのもの）を列挙する

`verify-effect`: 6.3 の要点と `targets.json` の読み方を書いた短い手順。

**6.8 昇格と降格の基準**

| 条件 | 行き先 |
|---|---|
| 初回、影響が小さい、機械的に検査できない | candidate（差し込まない） |
| 承認済み、または同じ原因が2回目 | active（呼び出しに連動して差し込む） |
| 機械的に検査できる（実測で真偽が出る） | 回数に関係なく、直ちに `targets.json` か PreToolUse 拒否に（strong） |
| 影響が大きい（計算資源の浪費が半日以上、データの破損） | 初回でも strong |
| active になった後に再発した | 一段上げる（差し込み→スキルやチェックリスト→フック）。文章の書き直しだけで済ませない |
| 複数の作業種類に効く横断的な決まりで、10語程度に縮められる | CLAUDE.md か `rules/` へ（CLAUDE.md は200行未満を維持） |
| 90日間差し込まれていない | retired（ファイルは残し、索引から外す） |
| フックの誤爆が月2回以上 | 一段下げて条件を見直す |
| 反証が2回（守ったのに利用者に否定された） | retired、または not_when に追記（ExpeL の DOWNVOTE に相当） |

**6.9 取り出し方の規模見積もり**

- 数十〜数百件なら、正規表現・glob・キーワードによる照合と `index.json` で足りる。発火の条件をカード側に明示しておけば、埋め込み検索のような「似ているが無関係」な差し込みも起きない。
- 埋め込みが必要になるのは、300件を超えた場合か、週次レビューで「発火すべきだったのにしなかった」見逃しが毎週出る場合。
- そのときも、ローカルLLMの推論サーバーで重複検出や見逃し分析の後処理に使うだけにとどめ、実行時の経路には入れない。

**6.10 ローカルLLMによる後処理（`triage_local_llm.py`）**

- 起動の仕方: SessionEnd フックか、記録用のLinux機の定期実行。
- 処理内容:
  1. `B-candidate` の前後数ターンを `transcript_path` から抜き出す
  2. GPU機の推論サーバー（OpenAI 互換と仮定）に 6.2 の書式で下書きを作らせ、`learning/inbox/` に置く
  3. 既存カードとの重複・矛盾の候補を添える
- 入力プロンプトの設計: 抽出には Don-Yehiya らの5分類を使う。分類なしだと誤検出が大量に出るため。
- 自己申告の確信度は使わない。同論文では96%超が最高値の5を付けており、判別に役立たなかった。

### 7. 構築手順

**最小構成（半日）**

- 作るもの: 6.3（CLAUDE.md の追記）、6.4（フック設定）、6.5 のうち `_common`・`track_obligation`・`stop_gate`・`capture_feedback`、6.6（検証スクリプトと `targets.json`）、カード2枚（8章の L-0001 と L-0002）。
- 防げるようになること: 起動して受理を確認しただけの完了報告、ダッシュボード関連ファイルを編集して読み取り元を確かめない完了報告。どちらも Stop で1回差し戻される。
- 指摘は記録待ちに溜まり始める。
- 確認方法: わざと即座に落ちるジョブを起動し、Stop で差し戻されて `VERIFY-FAIL` が報告されることを見る。

**次の段階（1週間）**

- 作るもの: `inject_lessons`、`log_failure`、`build_index.py`（必須欄の lint と trigger 重複の検出）、`/lesson`、`/lesson-review`、`metrics.py`、`triage_local_llm.py`。
- 防げるようになること: 同じ種類のコマンドで過去の失敗の決まりが事前に示される、失敗の取りこぼし、指摘の記録漏れ。

**発展（必要になったら）**

- `prompt` 型の Stop フックで「報告と実測結果の整合」を意味的に判定する（費用がかかるので、義務がある時だけ）
- 埋め込みで重複を検出する
- 教訓をプラグインにまとめて他のプロジェクトと共有する
- `/doctor prompt-audit` を月1回実行する

**効果測定（`metrics.py` が events から集計）**

| 指標 | 定義 |
|---|---|
| 再発率 | active 化した後に、同じカードの evidence が増えた件数／差し込み回数 |
| 週ごとの指摘件数 | 承認された B 型の件数 |
| 決まりになるまでの日数 | 最初の出来事から active／enforced になるまでの日数 |
| 未検証終了件数 | `unverified-stop` の件数 |
| 事前捕捉率 | 利用者より先に `VERIFY-FAIL` が出た件数／検証の総数 |

### 8. 冒頭の失敗2件をこの仕組みに通した場合

**例1: 起動は受理されたが動いていなかった**

- 記録される内容:
  - 利用者の「動いてないよ」を `capture_feedback` が B-candidate として記録する。
  - `/lesson` でカード L-0001 ができる（6.2 の記入例そのもの）。原因は `verification`、強さは strong。
  - `targets.json` に `job` 条件が登録される。
- 次回の防がれ方:
  1. ssh で `nohup ... train` を実行すると、`track_obligation` が義務 `job` を登録し、`inject_lessons` が L-0001 を1行差し込む。
  2. エージェントが「起動しました」で終えようとすると、Stop が `verify.py job --last` の1回実行を指示する。
  3. 20秒の2点測定でログが進んでいなければ `VERIFY-FAIL` となり、エージェントは原因（例: CUDA の環境変数が不足）を報告する。
  4. 検証はこの1回だけで、その後の見張りはしない。

**例2: 変更がダッシュボードに反映されない**

- 記録される内容（カード L-0002）:
  - rule:「ダッシュボードに出す値を変えたら、ダッシュボードの読み取り元を verify.py dashboard で確認する」
  - not_when:「ダッシュボードの表示コードだけの変更」
  - why:「収集側は記録機のデータ置き場を読み、手元の作業コピーは読まない」
  - 原因: `verification`＋`knowledge`
- 次回の防がれ方:
  1. `path_glob` に一致する Edit で義務が登録される。
  2. 終了時に Stop が読み取り元の更新時刻を確かめさせる。
  3. 古いままなら `VERIFY-FAIL read_from=<読み取り元のパス>` となり、書き込み先の誤りがその場で分かる。
- さらに再発した場合: PreToolUse フックで、読み取り元ではないパスへのダッシュボード用データの書き込みを拒否する段階に上げる（RCA² の「強制機能」）。

### 9. 失敗しやすい点と対策

| 問題 | 根拠 | 対策 |
|---|---|---|
| 教訓が溜まりすぎて守られなくなる | 公式文書は CLAUDE.md が長いほど遵守が落ちるとしている。IFScale（Jaroslawicz ら, arXiv:2507.11538）は7社の20モデルを評価し、指示を500件にすると最良のモデルでも正確さ68%。RACE は ACE 型の肥大化を指摘 | 常時の文脈は「完了の定義」だけにする。差し込みは1回の呼び出しにつき3件・1セッション1回まで。90日で retired。active の上限は50件程度（RACE の最終規則数21〜43を目安） |
| 誤った教訓の定着や矛盾 | 指摘の自動検出は適合率0.43。公式文書は、矛盾する指示があるとどちらか一方が恣意的に選ばれうるとしている | 人の承認を経て active にする。not_when を必須にする。反証2回で retired。lint で trigger が同じで逆向きの rule を検出する |
| 振り返りが的外れになる（原因の取り違え） | 外部フィードバックなしの自己修正は改善しない（Huang ら）。AWM・ReasoningBank も評価器の誤りに依存する | 「期待」と「実際」を実測値で埋めることを必須にする。原因分類が `verification` なら必ず検証条件に落とす。自己申告の確信度は使わない |
| 記録が形だけになり読まれない | RCA² は弱い対策だけの計画を不十分とする | 読まれることに頼らない。発火した事実（`lesson-injected`）と再発を測る。読まれなくても効くフックへの昇格を正規の道にする |
| Stop 関門の無限ループや過剰な続行 | 二次資料によると連続続行は8回で打ち切られる | `stop_hook_active` で2回目は通す。【未検証】と明記すれば終了できる逃げ道を用意する |

## 表と基準値

本文に出た基準値を集める。

| 項目 | 値 |
|---|---|
| CLAUDE.md への追記 | 「完了の定義」4行（構成図の注記では8行以内） |
| CLAUDE.md の長さ | 200行未満を維持。4MiB超は読まれない |
| auto memory の読み込み | `MEMORY.md` の先頭200行か25KB |
| 教訓の差し込み | 1回の呼び出しにつき最大3件、同じカードは1セッション1回 |
| active カードの上限 | 50件程度（RACE の最終規則数21〜43が目安） |
| 引退 | 90日間差し込まれていない |
| 降格 | フックの誤爆が月2回以上 |
| 反証 | 2回で retired か not_when 追記 |
| 昇格の回数基準 | 同じ原因が2回目で active。機械検査できるものと影響大（浪費が半日以上、データ破損）は初回で strong |
| 埋め込みを検討する規模 | 300件超、または見逃しが毎週出る |
| 指摘候補とみなす発話の長さ | 300字以内 |
| 失敗ログに残す出力 | 先頭500字 |
| ジョブ検証の測定 | 20秒あけた2点。ssh のタイムアウト30秒 |
| ダッシュボード検証の許容 | 読み取り元の更新が600秒以内（例） |
| フックのタイムアウト | 10秒（Stop は15秒） |
| セッション記録の保持 | 既定30日。設定例では `cleanupPeriodDays: 365` |
| 週次レビュー | 週1回10分 |
| Stop の連続続行上限 | 8回（二次資料） |
| フックの注入文字数上限 | 1万字（二次資料） |
| 指摘の自動抽出の精度 | 適合率0.43±0.05、再現率0.58±0.06。分類一致まで求めると0.28／0.38。注釈者間 κ=0.65 |

## 不採用案・限界・未確認事項

**未解決**

- `PreToolUse` の `additionalContext` の可否、`Stop` 入力の正式な欄名、`UserPromptSubmit` のタイムアウトは、公式の該当節を取得できず二次資料でしか確認していない。導入時に `claude --debug` で入力 JSON を一度ダンプして確認する。
- セッション記録の書式は版ごとに変わるため、後処理は壊れやすいと見込んでおく必要がある。
- 自然な会話での指摘検出の精度を日本語・コーディング作業で測った研究は見つからなかった。週次レビューでの破棄率を自前の精度指標にする。

**採用しなかった案**

| 案 | 理由 |
|---|---|
| Mem0・Letta・LangMem の導入 | 常駐サービスかランタイムが必要で、制約に合わない。考え方（4操作、本作業外での整理、手続き記憶）だけ採用 |
| 全教訓を CLAUDE.md に集約（claude-reflect の既定の動作） | 常時の文脈が増え、遵守が落ちる |
| 埋め込み検索を実行時の経路に入れる | 数百件規模では照合規則で足り、誤った差し込みと遅延が増える |
| agent 型フックで毎回意味検証する | 実験的機能で、使用量が増える |
| 自動検出からそのまま決まりにする | 適合率0.43では誤った教訓が定着する |
| 長時間ジョブの完了までエージェントに見張らせる | 使用量の制約に反する。起動直後の1回検証と、既存のダッシュボードで足りる |

**引かれた研究・事例と使われ方（一覧）**

| 名前 | 何の根拠として引かれたか |
|---|---|
| Claude Code 公式文書（memory、hooks reference、Agent Skills、.claude ディレクトリ） | CLAUDE.md は文脈であって強制でないこと、フックの仕様、読み込みの仕方、記録の保存場所 |
| RCA²／IHI Action Hierarchy | 教育・方針は弱い対策、強制機能は強い対策。昇格ラダーの骨格 |
| Huang ら「LLM は自己修正できない」（ICLR 2024） | 自己点検でなく外部の実測を課す根拠 |
| PRELUDE/CIPHER | 好み・意図の不一致は検証で防げず、編集から好みを文章化する方式が要る |
| Don-Yehiya ら（自然発生フィードバック） | 指摘の頻度（約30%の会話）、自動抽出の精度、5分類、確信度が役立たないこと |
| Ambig-SWE、Asking What Matters | 質問は促さないと出ないが効く（最大74%改善）。増やしすぎると頭打ち・低下 |
| ExpeL、Mem0、ACE、RACE、Voyager、Dynamic Cheatsheet、ReasoningBank、AWM、Reflexion、Generative Agents、MemGPT/Letta、A-MEM、LangMem | 手法比較。採った要素は表のとおり |
| IFScale | 指示500件で最良モデルでも68%。常時文脈を増やさない根拠 |
| claude-reflect、superpowers | 実装の先例。効果測定は無い |
