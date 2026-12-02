---
name: implement
description: specs/<topic>/BACKLOG.md から着手可能なタスクを最大 2 件選んで implementer で並列実装し、テスト・verifier・コードレビューを通ったものだけを stack に 1 層ずつ積んで PR にする。PR に付いた修正の依頼は、該当の層を直して上の層を載せ直す。説明 artifact を更新して通知する。/goal から繰り返し呼ばれる前提。
disable-model-invocation: true
---

# implement

1 回の呼び出しで 1 ラウンドだけ進める。`/goal` から繰り返し呼ばれる前提なので、ラウンドが終わったら止まる。人間のレビューは待たない。人間はループと並行してタスクごとの PR をレビューし、修正の依頼は次のラウンドで拾う。

用語（topic・stack・先頭・タスク branch・リモート無し）、タスク行のルール、レビューコメントの規則、持ち主のルールは `${CLAUDE_PLUGIN_ROOT}/CONVENTIONS.md` に従う。

## 手順

1. **確かめる**: 次のどれかに当たれば、伝えて止まる。
   - `gh stack view` で stack が無い → 「stack がありません。stack の branch に切り替えてください（`/autoloop:spec` で作れます）」
   - `SPEC.md` が無い → 「SPEC.md がありません（`/autoloop:spec` で作れます）」。`BACKLOG.md` も同じ
   - `.claude/settings.json` に `autoContinueAtUsageLimit` が無い → 「ループ用の設定がありません（`/autoloop:spec` で入れられます）」
   - 作業ツリーが clean でない → コミットするよう伝える
   - リモートがあれば `gh stack sync` を実行する（下の層が main にマージされていれば、残りの層を載せ直す）。衝突などで止まったら伝える
   - そのあと `gh stack top` で先頭に移る。
2. **修正の依頼を拾う**（リモート無しなら飛ばす）: stack の open な PR のコメントから、未対応の修正を探す。1 つの層につき 1 件まで。
3. **選ぶ**: 修正を優先し、`todo` のうち `after:` のタスクが全部 `done` にあるものと合わせて、最大 2 件選ぶ。修正を拾った層のタスクは、このラウンドでは done ではないとみなす（そのタスクを `after:` に持つタスクは選ばない）。選べるものが無ければ 8 へ。
4. **実装**: 選んだものごとに `implementer` エージェントを **並列で** 起動する（各自 worktree で動く）。渡す内容:
   - 新しいタスク: タスク行そのまま、`SPEC.md` のパス、base（先頭）、タスク branch 名、前回の失敗理由（あれば）
   - 修正: 元のタスク行、修正コメントの内容、`SPEC.md` のパス、base（その層の branch）、branch 名（`<層の branch>-fix`）
5. **取り込む**: 先に stack の各 branch の HEAD を控える（`gh stack view --json`）。そのあと、修正 → 新しいタスクの順に 1 件ずつ処理する。
   1. 載せる:
      - 修正: `git branch -f <層> <返った branch>` で層を進め（層から切ったので fast-forward になる）、`gh stack rebase --no-trunk` で上の層を載せ直す。衝突したら `gh stack rebase --abort` して失敗扱い。
      - 新しいタスク: `git rebase --onto <先頭> <返った base> <branch>` で先頭の上に載せる。衝突したら `git rebase --abort` して失敗扱い。
   2. 先頭（新しいタスクならその branch）でプロジェクトのテストを実行する。落ちたら失敗扱い。
   3. `verifier` エージェントに、タスク行（修正ならコメントの内容も）、`SPEC.md` のパス、差分を渡して合否を受け取る。差分は、新しいタスクなら `git diff <先頭>..<branch>`、修正なら控えた HEAD から層までの差分。NG なら失敗扱い。
   4. Skill ツールで組み込みの `/code-review` を呼び、同じ差分をレビューする（新しいタスクなら `<branch>`、修正なら層の branch を対象にする。`--comment`・`--fix` は付けない）。この差分の範囲外への指摘は無視する。
      - 直すべき指摘（バグ・SPEC とのずれ・セキュリティなど）が 1 つでもあれば NG で、失敗扱い。理由は指摘の要約。
      - 直すべき指摘が無ければ OK。nit（好み・細かな整理）は控えておき、PR の本文に添える。
   5. ここまで（テスト・verifier・コードレビュー）が全部 OK のときだけ:
      - 新しいタスク: `BACKLOG.md` で該当行を `- [x]` にして `done` へ移し、その branch にコミットする。先頭に戻って `gh stack add <branch>` で積む。
      - 試し方のコマンドを実行して出力を取り、「説明 artifact」に節を足す（修正なら元の節に追記する）。
      - リモートがあれば `gh stack submit --auto --open` で push して PR を作る。新しい PR は `gh pr edit` でタイトルを `T<n>: <やること>` に、本文を implementer の説明（変更・判断したこと・試し方）・「説明: <artifact の URL>#T<n>」・verifier の判定・コードレビューの nit（あれば）にする。修正なら `gh pr comment <PR> --body "対応: <修正コメントの URL>"` に変更の要約と nit（あれば）を添える。
   - 失敗扱いのときは、各 branch を控えた HEAD に `git branch -f` で戻す。修正の失敗は `対応できず:` をコメントし、人間に任せる。
6. **失敗を記録**: 失敗した新しいタスクは、タスク行のルールに従って `fail:` を追記するか、2 回目なら `blocked` へ移す。先頭にコミットし、リモートがあれば `gh stack push` する。
7. **片付ける**: worktree と、返った branch のうち stack に入れなかったもの（修正の branch を含む）を、ローカルとリモートの両方から消す。
8. **知らせる**: `PushNotification` で「T1, T2 をレビューできます（未レビュー N 件）: <説明 artifact の URL>」と送る。使えなければ、このラウンドの報告に含める。
9. このラウンドの結果（done / 修正 / 失敗 / blocked / 未レビュー件数）を短く報告して止まる。`todo` が空で、拾っていない修正も無ければ「終了時の案内」を伝える。

## 説明 artifact

topic ごとに 1 つ。タスクが done になるたびに節を 1 つ足して公開し直す。人間が PR から飛んで、タスクごとにレビューするためのもの。

- HTML の置き場所は `$(git rev-parse --git-common-dir)/specs/<topic>/explain.html`（コミットしない。作業ツリーも汚さない）。
- 初めて公開したら、`BACKLOG.md` の 1 行目（`# BACKLOG` の次の行）に `説明: <URL>` と書く。2 回目からはその URL に公開し直す。
- 節の id は `T<n>`（PR から `<URL>#T<n>` で飛べるようにする）。中身: やること、PR へのリンク、変更ファイルと増減行数、判断したこと、試し方のコマンドと実際の出力、修正があればそのコメントと変更の要約。
- Artifact ツールが使えなければ作らず、PR の本文に同じ内容を書く。

## ルール

- 親は実装しない。実装は implementer、判定は verifier とコードレビューに任せる。
- `tests/` と `SPEC.md` は人間の持ち物。implementer にも親にも編集させない。
- `main` には push もマージもしない。マージは人間が `/autoloop:accept` で層ごとに行う。

## プロジェクト側の設定

`/autoloop:spec` が `.claude/settings.json` に入れる（`autoContinueAtUsageLimit`・`worktree.baseRef`・`tests/` 編集禁止 hook）。

## 終了時の案内

`todo` が空のとき:

```
BACKLOG.md の todo がすべて終わりました（done N 件、blocked M 件、未レビュー K 件）。
- 説明: <説明 artifact の URL>
- stack: `gh stack view` で層と PR の一覧が見られます
- 未レビューの PR に OK か「修正: ...」をコメントしてください。修正を頼んだら、もう一度ループを回します
- 新しいセッションで /autoloop:accept を呼ぶと、未レビューの PR と未確認の完了条件を一緒に見て、マージと振り返りまで進めます
```

blocked・依存待ちで進めないとき:

```
進められるタスクがありません（blocked N 件、依存待ち M 件）。
新しいセッションで /autoloop:accept を呼ぶと、できあがりの確認と blocked の立て直しを手伝います。
```
