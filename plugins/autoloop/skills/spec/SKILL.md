---
name: spec
description: 要求、またはデモへのフィードバックから specs/<topic>/ の SPEC.md・BACKLOG.md と tests/ のテストを作り、ループ用の設定と branch を用意して、/autoloop:implement のループの始め方を案内して止まる。デモが無くても使える。実装はしない。
disable-model-invocation: true
---

# spec

要求を、`/autoloop:implement` のループが回せる形（SPEC.md・BACKLOG.md・テスト・設定・stack）にする。要件を受け取ったら、SPEC.md と BACKLOG.md は確認を挟まずに AI が書く。人間が途中でやめたら、そこまでの成果物を残して止まる。

用語・SPEC.md と BACKLOG.md の形式・タスク行のルール・持ち主のルールは `${CLAUDE_PLUGIN_ROOT}/CONVENTIONS.md` に従う。

既存の機能の保守なら、その機能の SPEC.md・BACKLOG.md に新しい要求の分だけ足す（手順は同じ）。

## 手順

1. **確かめる**：`<topic>` を決める。入力を次の順で集める。
   - 人間が伝えた要求・要件・デモへのフィードバック
   - `specs/<topic>/demo.html` があれば読み、シナリオを拾う
   - どちらも無ければ、作りたいものと動作がわかる操作シナリオを聞く（デモで確かめたければ「`/autoloop:demo` でデモを作れます」と添える）
2. **SPEC.md**：シナリオ・フィードバック・要件から書く。
3. **BACKLOG.md**：既存コードと `tests/` を読み、完了条件を 1 タスク = 1 コミットの大きさに分けて書く。
4. **見せる**：SPEC.md の要点とタスク一覧（ID・やること・after）を表で見せる。「質問」が残っていれば 1 つずつ聞いて反映する。直しを言われたら反映する。
5. **テスト**：各タスクの `test:` のテストが無ければ、タスクごとにテストの下書きを見せ、OK をもらってから `tests/` に書く。テストが何を確かめるかを 1 行で添える。人間が「自分で書く」と言ったものは一覧に残す。
6. **設定**：「プロジェクト設定」を入れる。`.gitignore` に `specs/*/demo.html` が無ければ足す。
7. **branch**：`gh stack --version` が失敗したら「`gh stack` 拡張を入れてください」と伝えて止まる。今が `main`（デフォルト branch）なら、`gh stack init feature/<topic>`（要求がバグ修正なら `fix/<topic>`）で stack の一番下の branch を作る。既に stack の branch にいればそのまま使う。
8. **コミット**：`specs/<topic>/`・`tests/`・`.claude/settings.json`・`.gitignore` の差分を見せ、OK をもらってコミットする（`/autoloop:implement` は作業ツリーが clean でないと止まる）。リモートがあれば `gh stack push` する。
9. **案内**：「ラウンド計画」を作り、「終了時の案内」を実際の数字で埋めて伝え、止まる。実装コードは書かない。

## プロジェクト設定

`${CLAUDE_SKILL_DIR}/settings.json` を、リポジトリの `.claude/settings.json` にマージする。既存の設定は残し、`hooks.PreToolUse` は同じものが無ければ追加する（何度実行しても同じ結果になる）。

```sh
tpl="${CLAUDE_SKILL_DIR}/settings.json"
mkdir -p .claude && [ -f .claude/settings.json ] || echo '{}' > .claude/settings.json
jq -s '.[0] as $cur | .[1] as $tpl | ($cur * ($tpl | del(.hooks))) | .hooks.PreToolUse = (($cur.hooks.PreToolUse // []) as $p | $p + ($tpl.hooks.PreToolUse | map(select(. as $h | $p | index([$h]) | not))))' \
  .claude/settings.json "$tpl" > .claude/settings.json.tmp && mv .claude/settings.json.tmp .claude/settings.json
```

入る設定:
- `autoContinueAtUsageLimit: true` — 使用量上限で止まっても、リセット後に自動で続ける。
- `worktree.baseRef: "head"` — implementer の worktree を今の HEAD（直前のラウンドで done にしたコミットを含む）から切る。
- サブエージェント（implementer など）からの `tests/` 配下の編集を exit 2 で止める PreToolUse hook。人間と対話しているメインのセッションは止めない。

普段の作業に影響しないよう、グローバルではなくこのループを回すリポジトリにだけ入れる。

## ラウンド計画

`after:` のタスクが全部 done になったものを、上から 1 ラウンド最大 2 件選ぶ規則で、todo がどの順に進むかを表にする。失敗や修正の依頼が無い場合の見込みとして示す。

```
| ラウンド | タスク |
|---|---|
| 1 | T1 <やること>, T2 <やること> |
| 2 | T3 <やること> |
```

## 終了時の案内

```
準備ができました（todo N 件、テスト K 件追加、人間が書くテスト L 件）。

<ラウンド計画の表>

stack: <土台>（タスクごとに <土台>-t<n>-<slug> を上に積む。1 層 = 1 PR）
specs: specs/<topic>/

1. 人間が書くテストがあれば書いてコミットする
   - <一覧。無ければこの項目を省く>
2. 設定を読み直すため、新しいセッションでループを始める:
     zellij attach -c <topic>
     claude
     /goal specs/<topic>/BACKLOG.md の todo が空になるまで /autoloop:implement を繰り返す。3 時間たったら止める
   zellij の Ctrl+o は Claude Code と重なるので、Claude Code 側のキーを使うときは先に Ctrl+g でロックする
3. ループはレビューを待たずに最後まで進む。タスクが終わるたびに PR と説明 artifact ができて通知が来るので、途中でもレビューする
   - PR に `OK` とコメント → レビュー済み
   - PR に `修正: <内容>` とコメント → 次のラウンドでその層を直し、上の層を載せ直す
4. 全部終わったら /autoloop:accept で未レビューの PR と未確認の完了条件を見て、レビューした層から下から順にマージし、振り返る
```
