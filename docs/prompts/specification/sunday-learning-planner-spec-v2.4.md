# Sunday Learning Planner Specification v2.4

## Overview

v2.4.0で、前週以前のLearning Checklistのうち未完了の項目（引き継ぎ項目）を入力に加え、引き継ぎ項目がある週は新しいタスクを極力追加しないようにした。このドキュメントはv2.3との差分に焦点を当てる。共通する目的・出力内容はv2.0仕様、プロンプトのバージョン管理はv2.3の実装ドキュメントを参照。

プロンプト全文は [sunday-learning-planner-v2.4.md](../implementations/sunday-learning-planner-v2.4.md)。

---

# Background

v2.3までは、Sunday Learning Plannerは前週のLearning Checklistの達成状況を一切読んでいなかった。そのため、前週の項目が終わっていなくても毎週3〜6件の新しい項目が追加され、未完了の項目が積み上がっていた。

「終わっていないものがあるなら、まずそれを終わらせる」計画にするため、引き継ぎ項目を最優先の入力として扱う。

---

# What Changed from v2.3

## Input: Carry Over Items（手順1-4）

Learning Checklist（`collection://3c1a2d2d-0b55-8013-a23a-000b8ad526ea`）から、以下の条件の項目をすべて取得する。

- `Done = false`
- `Source Report Date` が実行日（JST）より前

取得するのは各項目の Name / Source Report Date / ページURL。該当がなければ空。取得に失敗しても致命的エラーにはせず、空として扱い完了報告に記載する。

---

## Planning Rule: Carry Over Items Rules

引き継ぎ項目が1件以上ある場合:

| ルール | 内容 |
| --- | --- |
| 計画の中心 | 学習STEPと完了条件は、原則として引き継ぎ項目の完了で構成する |
| 新規タスク | 引き継ぎ項目だけでは今週のゴールに届かない場合に限り、最大1件 |
| 表記 | STEPに「【引き継ぎ】」「【新規】」を明記する。新規を足す理由は「③ 今週学ぶ理由」に書く |
| 量が多いとき | 新規は足さず、Current Sprintに近い引き継ぎ項目から今週分を選ぶ。残りは「⑦ 次週へ引き継ぐ候補」へ |
| 関係がなくなったとき | Current Sprintと無関係になった項目だけ「⑤ 今週やらないこと」で見送りを提案する。完了扱い・削除はしない |
| 分割 | 項目が大きすぎて残っている場合は、STEPを細かく分け直してよい。ただし元の項目の範囲内に留め、新規タスクとして数えない |

引き継ぎ項目がない場合は、v2.3と同じ。

Decision Priority（Current Sprint → Current Focus → …）は変更していない。引き継ぎ項目のルールは「テーマをどう選ぶか」ではなく「今週の作業量をどう組むか」に効く。

---

## Learning Checklist Generation（手順4）

| 状況 | 新規作成する項目 |
| --- | --- |
| 引き継ぎ項目あり | レポートで「【新規】」とした項目のみ（0〜1件）。引き継ぎ項目と同じ・似た内容は作らない |
| 引き継ぎ項目なし | 従来どおり3〜6件 |

既存の引き継ぎ項目ページの Done / Reflected / Source Report Date は変更しない。

---

## Completion Report（手順5）

引き継ぎ項目の件数と、Learning Checklistに新規追加した件数を報告に含める。

---

# Unaffected

- Output Format（見出し構成）: 変更なし。過去のレポートと同じ形式で比較できる
- Sunday Learning Reportsへの保存形式（` Version` / ` Source Report Date`）
- Learning Checklistのスキーマ（プロパティ追加なし）
- Saturday Step 0（Learning Progress Sync）: 変更なし。Done になった引き継ぎ項目は従来どおり反映される
- 重複防止チェックが存在しないという既知の制約

---

# Known Considerations

- 未完了の項目が長期間残り続けると、毎週それが計画の中心になり続ける。Current Sprintと無関係になったものは「今週やらないこと」で見送りが提案されるが、Notion上で項目を閉じる（Doneにする・削除する）のは学習者本人が行う。
- 引き継ぎ項目の有無は `Done = false` だけで判断している。意図的にやらないと決めた項目は、Doneにするか削除しないと引き継ぎ続ける。

---

# Version

Current Version

v2.4.0

Status

Implementation Complete

Supersedes

v2.3
