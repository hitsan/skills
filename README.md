# skills

Claude Code用の自作plugin集。

```
/plugin marketplace add hitsan/skills
/plugin install autoloop@hitsan
/plugin install tdd@hitsan
/plugin install japanese@hitsan
/plugin install tell@hitsan
/plugin install coding@hitsan
/plugin install preset@hitsan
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
| tdd | 振る舞いを決めて失敗する単体テストを書く手順とルール。実装は範囲に含まない。振る舞いが変わるコードを書く前に自動で読み込まれる |

## japanese

| skill | 内容 |
|---|---|
| japanese | 他人が読む日本語の文章（PRの説明文やREADMEなど）を書くときの文体のルールと例。ターミナルでの返答とコミットメッセージには使わない |

## tell

| skill | 内容 |
|---|---|
| tell | 何かを説明するartifact（HTMLページ）の構成・図・レイアウトのルールと例。ターミナルでの説明には使わない |

## coding

| skill | 内容 |
|---|---|
| coding | 実装だけをSonnetに任せる手順。計画・テスト・指示・確認は会話中のモデルが行う。依頼に無いものは足さない。コードを書く・変更するときに自動で読み込まれる |

agents: `coding`（Sonnetで1件を実装）。

## preset

| skill | 内容 |
|---|---|
| preset | 用途ごとに決めたpluginの組み合わせを、今いるリポジトリのlocalスコープに入れる。外すことと一覧の表示もできる。「インフラ用のプラグイン入れて」のように頼むと読み込まれる |

組み合わせは[`SKILL.md`](plugins/preset/skills/preset/SKILL.md)の表で管理する。
