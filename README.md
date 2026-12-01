# skills

Claude Code 用の自作 plugin 集。

```
/plugin marketplace add hitsan/skills
/plugin install autoloop@hitsan
```

## autoloop

`poc` → `build-next`（`/goal` で繰り返す）→ `review` → `retro` の順に使う。

| skill | 内容 |
|---|---|
| poc | 要求を聞き、決め打ちの HTML デモで体験してから SPEC.md・BACKLOG.md・テストを作る |
| build-next | BACKLOG から最大 2 件を implementer で並列実装し、verifier を通ったものを stacked PR にする |
| review | 未レビューの PR と未確認の完了条件を人間と確かめる |
| retro | 結果を要約し、blocked を立て直す |

agents: `implementer`（worktree で 1 タスク実装）、`verifier`（合否判定）。
`gh stack` 拡張が必要。
