# 00_meta/README.md

## 0. Purpose

このVaultの目的を記載する。

例:

このVaultは、プロジェクトに関する情報・素材・判断・成果物を整理し、人間とAIが同じ作業状態を参照できるようにするための共有作業場である。

---

## 1. Vault Policy

このVaultの基本方針。

- チャット履歴ではなく、Markdownファイルを正本とする
- AIは毎回 `_current_state.md` から現在地を読む
- 未整理素材と公開成果物を混在させない
- 機密情報・個人情報・固有名詞は公開用出力では抽象化する
- 判断履歴は残す
- 古い情報は放置せず、archiveまたはsourceへ退避する

---

## 2. Directory Structure

ProjectVault/
├── _current_state.md
├── 00_meta/
│   ├── README.md
│   ├── project_index.md
│   ├── llm_usage.md
│   ├── decision_log.md
│   └── weekly/
├── 01_core_profile/
├── 02_source_history/
├── 03_research_projects/
├── 04_business_design/
├── 05_public_outputs/
└── 99_archive_unsorted/

---

## 3. Directory Roles

| Path | Role | Notes |
|---|---|---|
| `_current_state.md` | 現在状態 | AIが最初に読む |
| `00_meta/` | 制御平面 | 索引・運用ルール・判断履歴 |
| `01_core_profile/` | 中核定義 | 自己定義・提供価値・ポジショニング |
| `02_source_history/` | 事実素材 | 時系列・実績・案件別メモ |
| `03_research_projects/` | 研究・実装 | 技術実験・評価・実装ログ |
| `04_business_design/` | 事業設計 | サービス仮説・顧客像・価格・提案 |
| `05_public_outputs/` | 公開成果物 | note、README、プロフィール、外部公開文 |
| `99_archive_unsorted/` | 未分類・低信頼 | 正本として扱わない |

---

## 4. Read Order for LLM

AIがこのVaultを読む順序。

1. `_current_state.md`
2. `00_meta/README.md`
3. `00_meta/project_index.md`
4. 対象フォルダのREADME
5. 対象ファイル
6. 必要なsource files

---

## 5. Write Rules

AIまたは人間がファイルを更新する時のルール。

### General

- 既存ファイルを上書きする前に、必要ならバックアップまたは差分を残す
- source file と public output を混ぜない
- 判断変更は `decision_log.md` に残す
- 現在状態に影響する変更は `_current_state.md` に反映する

### File Creation

- 新規素材は該当するsource folderへ置く
- 公開可能になったものだけ `05_public_outputs/` へ置く
- 迷うものは一時的に `99_archive_unsorted/` へ置き、正本扱いしない

---

## 6. Confidentiality / Publication Rule

公開時の抽象化ルール。

| Type | Internal | Public |
|---|---|---|
| 個人名 | 実名あり | 役割名に抽象化 |
| 会社名 | 実名あり | 業種・規模に抽象化 |
| 案件名 | 実名あり | 機能・構造に抽象化 |
| 日付 | 必要なら具体 | 年月・時期に丸める |
| 数値 | 正確値 | レンジまたは比率 |
| 障害 | 詳細あり | 構造に抽象化 |

---

## 7. Status Labels

Projectやファイルの状態ラベル。

| Status | Meaning |
|---|---|
| `active` | 現在進行中 |
| `waiting` | 外部回答・期限待ち |
| `draft` | 草稿 |
| `review` | 確認中 |
| `published` | 公開済み |
| `paused` | 一時停止 |
| `archived` | 完了または凍結 |
| `deprecated` | 使わない |
| `unknown` | 状態不明 |

---

## 8. Update Cycle

更新頻度の目安。

| File | Timing |
|---|---|
| `_current_state.md` | 作業開始時・終了時・状態変化時 |
| `project_index.md` | 新規Project追加・状態変更時 |
| `decision_log.md` | 方針変更時 |
| `weekly/` | 週次レビュー時 |
| `05_public_outputs/` | 公開前・公開後 |

---

## 9. LLM Instruction Block

このVaultを読むAIへ:

1. 最初に `_current_state.md` を確認する。
2. 次にこのREADMEと `project_index.md` を確認する。
3. `active` / `waiting` / `archived` を混同しない。
4. `99_archive_unsorted/` は正本として扱わない。
5. 公開用出力では具体名・機密情報を抽象化する。
6. 不明点は推測で埋めず、`Unknown` として扱う。
7. 変更提案は、どのファイルを更新するか明示する。

---

## 10. Maintenance Notes

- 月次または週次で未分類ファイルを整理する
- 古い判断は `decision_log.md` に残し、現在状態からは外す
- 公開済み出力は、元sourceへの参照を保持する
- AIごとの出力差分は必要に応じて `llm_usage.md` に追記する