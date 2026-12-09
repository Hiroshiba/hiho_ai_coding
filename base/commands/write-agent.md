---
description: Agent を作成・修正する
disable-model-invocation: true
---

Claude Code Agents を作成・修正してください。

## 配置先

- **デフォルト**: `~/Github/hiho_ai_coding/base/agents/`
- **ローカル環境**: ユーザーが「ローカル環境」「この環境に」「この環境の」「このリポジトリに」「このリポジトリの」などと指示した場合は、現在の作業ディレクトリの `.claude/agents/` 以下を対象とする

## 手順

1. 仕様の確認: Context7 で Claude Code の Agent に関するドキュメントを取得する
2. 対象の特定: ユーザーの指示から対象の Agent を特定し、既存の場合は Read して現状を把握する
3. 要件の整理: ユーザーの指示から Agent の要件を整理する
4. 作成・修正の実施: ベストプラクティスに基づいて作成・修正する

ユーザーの意図がわからない場合は、`git status`や`git diff`を使って変更内容を確認して推測してください。
対象の Agent や方針がわからない場合はユーザーに Ask してください。
おかしな点があればユーザーに報告してください。

## 原則

作成・修正する内容には、AI エージェントが既に知っていることを書かないでください。コンテキストウィンドウは共有リソースなので、AI が持っていない情報だけを含めてください。

## Agent ファイルの構造

Agent は frontmatter 付きの Markdown ファイルで、本文がシステムプロンプトになる。
`base/agents/` の Agent は `sync.py` が Codex 用の TOML にも変換する。frontmatter は 1 行 1 項目で書き、項目と値は `sync.py` の `convert_agent_to_codex_toml` が変換できるものに限る。

### name

lowercase とハイフンで、機能を表す具体的な名前にする。ファイル名と一致させる。`helper` や `utils` のような汎用名にしない。

### description

親エージェントがこの Agent を選ぶための条件として、どんな依頼で使い、何を任せられるかを具体的に書く。架空の会話例は書かない。

Good:

```text
Playwright MCP でブラウザを操作する作業を任せるときに使う。ページのスクリーンショット撮影、フォーム入力や画面遷移の動作確認、ページからのデータ取得ができる。
```

Bad (曖昧):

```text
Use this agent when needed.
```

### 本文

Agent が持っていない情報だけを書く。対象環境の事実、守るべき制約とその理由、報告に含めるものを書き、一般的な作業手順や心構えは書かない。
