# skills

Claude Code 用の自作 plugin 集。

```
/plugin marketplace add hitsan/skills
/plugin install autoloop@hitsan
/plugin install tdd@hitsan
/plugin install writing@hitsan
```

## autoloop

`/autoloop:demo` → `/autoloop:spec` → `/autoloop:implement`（`/goal` で繰り返す）→ `/autoloop:accept` の順に使う。各 skill は必要なファイルがあれば単体でも動く（デモ無しで `spec` から始めてもよい）。

| skill | 内容 |
|---|---|
| demo | 要求をシナリオに言い直し、決め打ちの HTML デモ（`specs/<topic>/demo.html`）で体験してもらい、未定義の操作を問いとして集める |
| spec | 要求かデモへのフィードバックから SPEC.md・BACKLOG.md・テストを作り、ループ用の設定と stack の branch を用意する |
| implement | BACKLOG から最大 2 件を implementer で並列実装し、テスト・verifier・コードレビューを通ったものだけを stacked PR にする |
| accept | 未レビューの PR と完了条件を人間と確かめてマージし、ずれを SPEC/BACKLOG に戻し、blocked を立て直して振り返る |

agents: `implementer`（worktree で 1 タスク実装）、`verifier`（合否判定）。
共通の約束事（用語・ファイルの形式・レビューコメントの規則）は [`plugins/autoloop/CONVENTIONS.md`](plugins/autoloop/CONVENTIONS.md)。
`gh stack` 拡張が必要。

## tdd

| skill | 内容 |
|---|---|
| tdd | t_wada スタイルの TDD サイクル（テストリスト→Red→Green→Refactor）の手順とルール。コードを書く・変更するときに自動で読み込まれる |

## writing

| skill | 内容 |
|---|---|
| writing | 他人が読む日本語の文章（PR の説明文、記事、README、ドキュメント）を書くときの文体のルールと例。ターミナルでの返答とコミットメッセージには使わない |
