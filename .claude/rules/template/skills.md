---
paths:
  - ".claude/skills/**"
  - "README*.md"
---
<!-- [Template] research-project-template 由来。プロジェクト固有の記述は AGENTS.md に書くこと -->

## スキル一覧

**スキル名の接頭辞は「操作対象の層」を表します。**

### epic 層

| スキル | 用途 |
|-------|------|
| `/epic-cycle <epic番号>` | ゴール達成まで task を繰り返し回す |

### task 層

| スキル | 用途 |
|-------|------|
| `/task-start [説明]` | **現状と目標を対話で確認**して task を作成、既定構成の子 issue を生成、実行確認 |
| `/task-run <task番号>` | task 配下の issue を既定順で自動処理（子は sub-issue API で自動解決） |

### issue 層

| スキル | 用途 |
|-------|------|
| `/issue-create` | **Issue 作成の単一情報源。** 他スキルは `gh issue create` を直接呼ばない |
| `/issue-start <番号>` | issue に着手（ブランチ→Worktree） |
| `/issue-branch [説明]` | 同一 Worktree 内で小タスクを分ける |
| `/issue-report` | 現在の進捗を Issue に報告 |
| `/issue-finish` | issue を完了（レビュー→**マージ**→クローズ） |

### 横断

| スキル | 用途 |
|-------|------|
| `/issue-scan` | 全 Issue の状態をスキャン |
| `/issue-diff` | Issue 仕様と実装の乖離を分析 |
| `/issue-gaps` | 乖離検出・不足 Issue の作成 |
| `/issue-backlog` | バックログ処理 |
| `/issue-unblock` | ブロッカー解消 Issue の作成 |
| `/progress [--stop]` | 進捗一覧のサーバーを確かめ、無ければ立てて URL を出す（repo ごとの固定番号） |

### コミット

| スキル | 用途 | Issueクローズ |
|-------|------|--------------|
| `/commit` | **ルータ。** 引数から `/commit-only` `/commit-push` `/commit-merge` に振り分ける | 振り分け先による |
| `/commit-only` | ローカルにコミットのみ | ❌ |
| `/commit-push` | コミット＆プッシュ（途中保存） | ❌ |
| `/commit-merge` | コミット＆マージ（タスク完了） | ✅ |

### レビュー

| スキル | 用途 |
|-------|------|
| `/review` | 多角的コードレビュー（複数の観点をサブエージェントで並列レビュー） |
| `/review-spec` | 実装前の仕様レビュー |
| `/review-integrity` | 定期的な実装整合性チェック（報告 issue を起票） |

### QA（ユーザーへの問い合わせ）

| スキル | 用途 |
|-------|------|
| `/qa-setup` | QAシステム（Slack/Discord連携）のセットアップ |
| `/qa-ask` | 質問を `.dev/qa/questions.jsonl` に追記 |
| `/qa-check` | `.dev/qa/answers.jsonl` の未処理回答を確認 |

### テンプレート管理

| スキル | 用途 |
|-------|------|
| `/template-sync` | テンプレートの最新更新を取り込み |
| `/template-contribute` | テンプレートへの改善PRを作成 |

### 論文の執筆

判断基準は `paper-writing.md`（`paths:` で遅延）。原稿の場所・道具・印はプロジェクト側の `docs/paper/README.md`。

| スキル | 用途 |
|-------|------|
| `/paper-review [章] [観点番号]` | 原稿を同期し、機械の点検と観点別の点検を回して、指摘を tex のコメントで入れる |
| `/paper-goal-review <節>` | 1 つの節を、節と段落の目標に照らして点検し、報告だけを返す |
| `/paper-explore <対象>` | 書く前に条件と候補を並べ、全部の条件が成り立つ組を探す。既定は報告だけ |
| `/paper-format [ファイル]` | 書いた後に当てる形式の約束（文の印、変えた記録、build と push） |

### リリース

| スキル | 用途 |
|-------|------|
| `/release <version>` | 開発用ファイル（`.claude/` `.spec/` `.dev/` 等）を除いたクリーンな成果物を生成し GitHub Release を作成 |

### Worktree管理

| スキル | 用途 |
|-------|------|
| `/worktree-init` | 初回セットアップ（共有データパス・相対パス設定→`/spec-init`） |
| `/worktree-setup` | Worktreeにデータディレクトリを作成 |
| `/worktree-safe-remove` | Worktreeを安全に削除 |

### 仕様・ルール管理

| スキル | 用途 |
|-------|------|
| `/spec-init` | `.spec/` にプロジェクト固有のルール・失敗パターンを対話的に追加（再実行可） |

`.spec/` の3ファイル（`core-rules.md` / `invariants.md` / `known-issues.md`）は
`auto-reviewer` が判断前に**必ず読む**必須コンテキストです。
実プロジェクトの失敗実績から抽出した既定が同梱されており、**既定だけでも動作します**。
プロジェクト固有の内容は `/spec-init` で追加してください。
