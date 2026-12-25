---
name: preset
description: 用途ごとに決めたpluginの組み合わせ（AWS・Terraformなどのインフラ用）を、今いるリポジトリだけに入れる・外す・一覧で見せる。「インフラ用のプラグイン入れて」のように頼まれたときに使う。
---

用途ごとのpluginを、今いるリポジトリのlocalスコープ（`.claude/settings.local.json`）に入れる。

## 組み合わせ

| 名前 | 用途 | plugin | marketplaceの取得元 |
|---|---|---|---|
| infra | AWSとTerraform | `aws-core@claude-plugins-official` | `anthropics/claude-plugins-official` |
| infra | AWSとTerraform | `terraform-skill@antonbabenko` | `antonbabenko/agent-plugins` |

## 入れる

1. 依頼から組み合わせを決める。決まらないときと一覧を聞かれたときは、名前・用途・pluginを見せて選んでもらう。
2. `git rev-parse --show-toplevel`のディレクトリで以降のコマンドを実行する。gitリポジトリでなければ、入れずに伝える。
3. `claude plugin marketplace list --json`に無いmarketplaceだけを`claude plugin marketplace add <取得元> --scope local`で足す。
4. pluginごとに`claude plugin install <plugin> --scope local`を実行する。
5. `git check-ignore -q .claude/settings.local.json`が失敗したら、設定ファイルがコミットに入りうることを伝える。
6. 入れたpluginを伝え、`/reload-plugins`を打つよう案内する。

## 外す

同じディレクトリで、pluginごとに`claude plugin uninstall <plugin> --scope local`を実行する。marketplaceは残す。終わったら`/reload-plugins`を案内する。

## ルール

- userとprojectのスコープは変えない。
- 表に無いpluginは入れない。頼まれたら、表に足すかをユーザーに聞く。
- 途中で失敗したら、入ったものと失敗したものを分けて伝える。
