# skills

Claude Code用の自作plugin集。

```
/plugin marketplace add hitsan/skills
/plugin install autoloop@hitsan
/plugin install tdd@hitsan
/plugin install writing@hitsan
```

## autoloop

`/autoloop:demo`→`/autoloop:spec`→`/autoloop:implement`（`/goal`で繰り返す）→`/autoloop:accept`の順に使う。各skillは必要なファイルがあれば単体でも動く（デモ無しで`spec`から始めてもよい）。

| skill | 内容 |
|---|---|
| demo | 要求をシナリオに言い直し、決め打ちのHTMLデモ（`specs/<topic>/demo.html`）で体験してもらい、未定義の操作を問いとして集める |
| spec | 要求かデモへのフィードバックからSPEC.md・BACKLOG.md・テストを作り、ループ用の設定とstackのbranchを用意する |
| implement | BACKLOGから最大2件をimplementerで並列実装し、テスト・verifier・コードレビューを通ったものだけをstacked PRにする |
| accept | 未レビューのPRと完了条件を人間と確かめてマージし、ずれをSPEC/BACKLOGに戻し、blockedを立て直して振り返る |

agents: `implementer`（worktreeで1タスク実装）、`verifier`（合否判定）。
共通の約束事（用語・ファイルの形式・レビューコメントの規則）は[`plugins/autoloop/CONVENTIONS.md`](plugins/autoloop/CONVENTIONS.md)。
`gh stack`拡張が必要。

## tdd

| skill | 内容 |
|---|---|
| tdd | t_wadaスタイルのTDDサイクル（テストリスト→Red→Green→Refactor）の手順とルール。コードを書く・変更するときに自動で読み込まれる |

## writing

| skill | 内容 |
|---|---|
| writing | 他人が読む日本語の文章（PRの説明文やREADMEなど）を書くときの文体のルールと例。ターミナルでの返答とコミットメッセージには使わない |
| outline-what-why-how | 技術記事の構成を、何か→なぜ→どう使うか→設計判断の順で作る。自分の環境や設定の紹介に向く |
| outline-build-story | 技術記事の構成を、作ったもの→うまくいかなかったこと→原因→作り直しの順で作る。失敗や方針転換があった開発記事に向く |
| outline-prerequisite-first | 技術記事の構成を、前提知識→ツールの紹介→機能ごとの問題・解決・例の順で作る。分野の外の読者に向けたツール紹介に向く |
| outline-reader-questions | 読者とゴールを聞いてから、読者が抱く疑問の順に見出しを並べて技術記事の構成を作る。記事の型が決まっていないときに向く |

`outline-*`は見出しと各節のメモだけを出す。本文は`writing`のルールで書く。
