# 公開文面の転記と掲載漏れを確かめる

対象はセッション `01a2283f-eaf1-7ba3-a8ee-ecd343f43f46`。元の依頼は、VOICEVOXの配布用規約で雨晴はうの項目が欠けた経緯と、テストが通った理由を調べることだった。[元の依頼](/home/hihok/.codex/sessions/2026/11/30/rollout-2026-11-30T02-00-07-01a2283f-eaf1-7ba3-a8ee-ecd343f43f46.jsonl:12) [Issue #110](https://github.com/VOICEVOX/voicevox_resource/issues/110)

## 指摘と修正結果

- ユーザーはVOICEVOXブログのソースと複数の既存項目を見比べ、4文書それぞれの改行と空白に合わせるよう求めた。最初の追記は掲載順と書式を揃えつつ、本文をリンク先の詳しい規約から要約した。ユーザーはブログの簡易規約と文言が違うことを指摘し、他のキャラクターの転記例を調べ、空白、改行、記号まで揃えるよう求めた。承認後の訂正では、4文書のクレジットの文言を1箇所ずつブログと揃えた。他のバイトに差がないことを当時の検証が確認した。[転記の依頼](/home/hihok/.codex/sessions/2026/11/30/rollout-2026-11-30T02-00-07-01a2283f-eaf1-7ba3-a8ee-ecd343f43f46.jsonl:439) [文面の指摘](/home/hihok/.codex/sessions/2026/11/30/rollout-2026-11-30T02-00-07-01a2283f-eaf1-7ba3-a8ee-ecd343f43f46.jsonl:1533) [訂正の承認](/home/hihok/.codex/sessions/2026/11/30/rollout-2026-11-30T02-00-07-01a2283f-eaf1-7ba3-a8ee-ecd343f43f46.jsonl:1690) [訂正の差分](https://github.com/VOICEVOX/voicevox_resource/commit/bd3f88579a941c76801620d1c896f8ec2630bf85) [訂正後の照合](/home/hihok/.codex/sessions/2026/11/30/rollout-2026-11-30T02-00-07-01a2283f-eaf1-7ba3-a8ee-ecd343f43f46.jsonl:1753)
- ブログは、個別の本文があればそれを使い、なければ規約URLを確認して共通テンプレートへ値を差し込む。雨晴はうは共通テンプレートを使う。ちび式じいについて、Codexは一度「準備中」と報告したが、キャラクターの定義と表示条件を追い直すと、設定されたURLを使うことが分かった。[本文の選択処理](/home/hihok/Github/voicevox_blog/src/components/modal/LibraryTermIntroModal.tsx:20) [共通テンプレート](/home/hihok/Github/voicevox_blog/src/assets/library-term-intro-template.md:1) [ちび式じいのURL設定](/home/hihok/Github/voicevox_blog/src/constants/characterInfos/chibishikiji.ts:29) [訂正報告](/home/hihok/.codex/sessions/2026/11/30/rollout-2026-11-30T02-00-07-01a2283f-eaf1-7ba3-a8ee-ecd343f43f46.jsonl:949)
- リソースの検査は4文書を正規化して相互に比較する。VVMのCIは再生成した文書を保存済みの文書と比較する。どちらも同じ項目が元から欠けると検出できなかった。独立した掲載対象と照合する検査は提案に残った。ユーザーが先に依頼したPRの範囲は雨晴はうの追記だった。[リソースの比較処理](/home/hihok/Github/voicevox_resource/scripts/validate_terms.py:127) [VVMのCI](https://github.com/VOICEVOX/voicevox_vvm/blob/2c47eb0db00acf5a6dbcc3a6e887d726f9b04d5d/.github/workflows/test.yml#L22-L32) [元の検査結果と提案](/home/hihok/.codex/sessions/2026/11/30/rollout-2026-11-30T02-00-07-01a2283f-eaf1-7ba3-a8ee-ecd343f43f46.jsonl:417) [PRの範囲指定](/home/hihok/.codex/sessions/2026/11/30/rollout-2026-11-30T02-00-07-01a2283f-eaf1-7ba3-a8ee-ecd343f43f46.jsonl:1261)
- ユーザーはWhiteCULの修正PRがあるのに未修正と報告されたことを問い直した。実際のマージ先は `release-0.26` で、`main` と配布元のタグには旧URLが残っていた。一方、雨晴はうの修正が `main` に入った時点でも、配布済みのVVMは修正前のリソースタグを参照していた。後続提案では、タグの準備、VVM側の参照版更新、文書の再生成を順に示した。[マージ先の照合](/home/hihok/.codex/sessions/2026/11/30/rollout-2026-11-30T02-00-07-01a2283f-eaf1-7ba3-a8ee-ecd343f43f46.jsonl:1090) [VVMの参照設定](https://github.com/VOICEVOX/voicevox_vvm/blob/2c47eb0db00acf5a6dbcc3a6e887d726f9b04d5d/env.json#L2) [VVMの文書生成](https://github.com/VOICEVOX/voicevox_vvm/blob/2c47eb0db00acf5a6dbcc3a6e887d726f9b04d5d/scripts/make_docs.py#L39-L54) [後続提案](/home/hihok/.codex/sessions/2026/12/02/rollout-2026-12-02T03-12-38-01a2283f-eaf1-7ba3-a8ee-ecd343f43f46_01a232cf-084c-7640-8711-c84c0c16d717.jsonl:200)

## 改善後に期待する判断

転記時の文面と書式の判断はユーザーの明示指示に基づく。網羅性検査の合格条件と配布への反映確認は、当時の調査結果から再利用できる手順としてまとめた。

| 条件 | 期待する判断 | 避ける判断 |
| --- | --- | --- |
| 公開ページが個別文面を優先し、対象項目には共通テンプレートを使う。個別ファイルがなくても規約URLは設定されている | 登録情報と選択処理から、表示する文言とURLを確定する | 個別ファイルがないことや、設定値が次の行にあることを未掲載の根拠にする |
| 同種項目の本文はブログと揃い、掲載先ごとに折り返し、行末空白、リンク記法が違う | 各掲載先で成り立つ書式を適用し、原文と同じ文言・リンク先になることと、生の空白や改行が周囲と揃うことを確かめる | 詳細リンク先から本文を要約し直す、既存項目固有の文言差を転記規則にする、正規化後の一致だけで書式を判定する |
| すべての配布文書に同じ項目がなく、相互比較と再生成検査が通る | 同じ版・配布範囲の登録情報などから期待する項目を求め、全版から落とした項目を検出できるか確かめる | コピーのうち1つを期待値にする、版違いで未登録の項目や既存の一括掲載まで漏れとみなす |
| 修正PRはマージ済みだが、利用側は修正前のタグを参照して文書を作る | マージ先とタグの内容を照合し、利用側の参照版と生成・同梱結果を追って追加作業を判断する | PRの状態だけで配布への反映を判断する、現在のチェックアウトを配布版の根拠にする |

## 確認した範囲

手元の訂正済み4文書で、雨晴はうと前後の同型項目をブログの共通テンプレートから組み立て、掲載先の書式を適用した結果が実ファイルとバイト単位で一致することを確かめた。VVM Markdownでは本文が1行で、詳細案内の行末に半角空白が2個ある。他の3文書では本文が2行で、行末空白がない。[VVM Markdownの追記箇所](https://github.com/VOICEVOX/voicevox_resource/blob/bd3f88579a941c76801620d1c896f8ec2630bf85/vvm/README.md#L49) [エンジンの追記箇所](https://github.com/VOICEVOX/voicevox_resource/blob/bd3f88579a941c76801620d1c896f8ec2630bf85/engine/README.md#L52)

一時コピーで既存検査を実行した。1文書だけから項目を除くと失敗し、全4文書から除くと通過した。4文書で同じ言い換えをした場合と、VVM Markdownの案内行末から空白を除いた場合も通過した。これは既存検査の観測結果であり、網羅性検査を新設した結果やエージェントの評価結果ではない。

既存の[リリース文書の確認材料](session-01a154fd-fd64-7571-947b-4a8c6e9a3744.md)と[同期作業の確認材料](session-01a1d8e4-4c52-7083-b736-8053e1a8f82a.md)に照らし、転記する文面の保持と、掲載先で新たに採否を決める更新情報の扱いを確かめた。今回の改行数、件数、タグ名、ブランチ操作は各対象の設定と周囲の実例から決める。
