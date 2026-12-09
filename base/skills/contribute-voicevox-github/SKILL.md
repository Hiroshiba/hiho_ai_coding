---
name: contribute-voicevox-github
description: VOICEVOX Organization のリポジトリで Issue や PR を作成する。テンプレートの取得方法とフォーマットがある。主に VOICEVOX への貢献時に使うが、他のリポジトリへの貢献時にも使える。
---

# VOICEVOX GitHub 貢献

VOICEVOX Organization のリポジトリに Issue や PR を作成する際のガイド。

## テンプレートの取得

### Issue テンプレート

一覧表示:

```bash
hiho_get_github_template issue -o VOICEVOX -r {repo}
```

取得:

```bash
hiho_get_github_template issue -o VOICEVOX -r {repo} -t {template}
```

### PR テンプレート

```bash
hiho_get_github_template pr -o VOICEVOX -r {repo}
```

## 文章の書き方

### 体言止め禁止

本文は体言止めを使わず、文章として完結させる。箇条書き（Pros/Cons 等）だけは体言止めでも問題ない。

Good:

```markdown
ブランチ制限がなく、フォークリポジトリで全ブランチに対してワークフローが実行されてしまいます。
```

Bad (本文が体言止め):

```markdown
ブランチ制限がなく、フォークリポジトリで全ブランチに対してワークフローが実行される状態。
```

### 文体の把握

Issue や PR を作成する前に、依頼者の過去の Issue や PR を確認して文体を把握する。

```bash
# 依頼者の username を取得
gh api user --jq '.login'

# 依頼者の Issue を確認
gh issue list --repo VOICEVOX/{repo} --author {username} --state all --limit 5

# 依頼者の PR を確認
gh pr list --repo VOICEVOX/{repo} --author {username} --state all --limit 5
```

### 自然な日本語スキルの実行

本文のmarkdownファイルを書く直前に、必ず`natural-japanese`スキルを実行する。

## 本文の渡し方

Issue・PR・コメントの本文は一時ファイル経由で渡す。`-b` で直接渡すとバッククォートや `$` がシェルに展開され、本文が壊れる。

1. `mkdir -p hiho_temp && tempdir="$(mktemp -d hiho_temp/hiho.XXXXXXXXXX)" && printf '%s\n' "${tempdir}/body.md"` を実行し、出力されたパスを `<tempfile>` とする
2. 本文を Markdown として `<tempfile>` に書く
3. 作成・コメントのコマンドに `-F <tempfile>` を渡す

## Issue 作成

テンプレートに従い、依頼者の文体に合わせて本文を一時ファイルに書き、作成する。

```bash
gh issue create -R VOICEVOX/{repo} -t "タイトル" -F <tempfile>
```

## PR 作成

### ブランチ

VOICEVOX Organization のデフォルトブランチから新規作成する。現在のブランチから続ける方が適切な場合はそのまま進める。

### 説明文

テンプレートに従い、依頼者の文体に合わせて作成する。

**端的に書く**: 1-2 行で済むなら短く。文脈が複雑な場合のみ詳細に説明する。動作確認に使ったコマンドや実行結果は書かない。

**リンク必須**:

- 関連 Issue
- 起点となったコメント
- 関連 PR スレッド

**書くことがない項目は削除**: テンプレートの項目に書く内容がない場合、見出しごと削除する。

**`refined-review-hiho`スキルを使う**: PR説明とPR内容だけをスキルに従わせてください。スキルが存在しない場合はパスする。

Good:

```markdown
## 内容

typosの検査対象に隠しファイルと隠しディレクトリを追加します。

## 関連 Issue

ref https://github.com/VOICEVOX/voicevox/pull/3070
```

Bad 1 (空の項目を「ありません」で埋める):

```markdown
## スクリーンショット・動画など

ありません。
```

Bad 2 (実行したコマンドや確認結果を書く):

```markdown
## その他

typos v1.12.12とv1.47.2、および`pnpm run lint`が成功することを確認しました。
```

**方針が不明な場合は Ask**: 文章内容・分量・含めるべき項目が判断できない場合のみ確認する。「念のため」の確認はしない。

説明文を一時ファイルに書き、作成する。

```bash
gh pr create -R VOICEVOX/{repo} -t "タイトル" -F <tempfile>
```

## コメント

Issue や PR へのコメントも本文を一時ファイル経由で渡す。

```bash
gh issue comment {番号} -R VOICEVOX/{repo} -F <tempfile>
gh pr comment {番号} -R VOICEVOX/{repo} -F <tempfile>
```
