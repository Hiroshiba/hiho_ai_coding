---
name: refine-manage-development-with-codex-from-session
description: このスキルを明確に利用するよう指示された場合だけ使う。`manage-development-with-codex`スキルを改善する。ユーザーが対象セッションを指定し、スキル改善を明示的に依頼したときに使う。通常の実装、通常のコードレビュー、ログの要約だけには使わない。
---

`hiho_get_codex_session_jsonl_paths`で指定されたセッションのログのパスを取得してください。

各JSONLの総行数を取得し、出力上限に収まるように行範囲を区切って先頭から末尾まで読んでください。
出力が途中で切れた範囲はさらに細かく区切って読み直してください。1行の出力が上限を超える場合は、その行の内容を分けて読んでください。
読み切った行範囲を総行数と照合し、全行を漏れなく読んだことを確認してください。

skill creatorに従って`~/Github/hiho_ai_coding/base/skills/codex/manage-development-with-codex/SKILL.md`を改善してください。

詳しくは`hiho_get_codex_session_jsonl_paths -h`を実行してください。
