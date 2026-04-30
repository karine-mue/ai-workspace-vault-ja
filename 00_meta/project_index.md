# 00_meta/project_index.md

## 0. Header

- index_name: project_index
- last_updated:
- owner:
- scope:
- source_of_truth: false
- note: 詳細本文ではなく、各Projectへの入口として使う

---

## 1. Index Policy

このファイルの役割。

- Projectの横断索引
- 詳細本文は各フォルダ・各ファイルに置く
- 状態、優先度、次アクション、参照先だけを管理する
- active / waiting / archived を混同しない
- 公開用成果物とsource素材の対応を追えるようにする

---

## 2. Project Summary

| ID | Project | Domain | Status | Priority | Main Folder | Next Action | Due / Trigger |
|---|---|---|---|---|---|---|---|
| P001 | 例: 公開プロフィール整備 | profile | active | high | `01_core_profile/` | 草稿確認 | 2026-05-01 |
| P002 | 例: 技術検証ログ整理 | research | waiting | medium | `03_research_projects/` | 外部回答待ち | 回答受領後 |
| P003 | 例: note記事化 | public | draft | medium | `05_public_outputs/` | 抽象化確認 | 未定 |

---

## 3. Active Projects

現在動いているProjectだけを書く。

### P001: Project Name

- status:
- priority:
- owner:
- folder:
- current_state:
- next_action:
- blockers:
- related_files:
  - 
- public_output:
  - 

---

## 4. Waiting / Pending

外部回答待ち・期限待ち・保留中のProject。

| ID | Project | Waiting For | Since | Next Check | Resume Condition |
|---|---|---|---|---|---|
| P002 | 例: 外部確認 | 回答待ち | 2026-04-30 | 2026-05-07 | 回答受領 |

---

## 5. Draft / Review

草稿・レビュー中の成果物。

| ID | Output | Status | Source | Review Point | Next Action |
|---|---|---|---|---|---|
| O001 | 例: note草稿 | draft | `02_source_history/...` | 具体名の抽象化 | 公開前確認 |

---

## 6. Published Outputs

公開済み成果物。

| ID | Title | Published At | Public Path / URL | Source Folder | Notes |
|---|---|---|---|---|---|
| PUB001 | 例: 公開記事 | 2026-05-01 | URL or path | `03_research_projects/` | 固有名詞抽象化済み |

---

## 7. Source Materials

重要なsource fileの索引。  
すべてのファイルを列挙せず、参照頻度が高いものだけ。

| ID | Source | Folder | Type | Sensitivity | Used For |
|---|---|---|---|---|---|
| S001 | 例: 実績メモ | `02_source_history/` | memo | internal | profile / note |
| S002 | 例: 技術ログ | `03_research_projects/` | log | publicizable | GitHub README |

---

## 8. Cross-links

Project間の関係。

| From | Relation | To | Note |
|---|---|---|---|
| P001 | uses | S001 | 公開プロフィールの根拠 |
| P003 | derived_from | P002 | 技術検証をnote化 |
| PUB001 | based_on | S002 | 公開用に抽象化済み |

---

## 9. Archive Index

完了・凍結・廃止されたProject。

| ID | Project | Final Status | Archived At | Archive Path | Reason |
|---|---|---|---|---|---|
| A001 | 例: 旧草稿 | archived | 2026-04-30 | `99_archive_unsorted/` | 新版へ統合済み |

---

## 10. LLM Use

```text
このproject_indexを読むAIへ:

1. まず `_current_state.md` で現在の優先順位を確認する。
2. このindexではProjectの状態と参照先だけを確認する。
3. 詳細本文は各Projectのfolder/fileを読む。
4. active以外のProjectを勝手に再開しない。
5. waiting状態のProjectはResume Conditionを満たすまで進めない。
6. 公開用成果物を作る場合は、Source MaterialsとConfidentialityを確認する。