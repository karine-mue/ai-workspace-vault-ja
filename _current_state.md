# _current_state.md

## 0. Header

- project_name:
- current_date:
- timezone:
- owner:
- status:
- last_updated:
- next_review:

---

## 1. Current Position

現在のプロジェクト状態を短く記載する。

### Summary

- 現在の主目的:
- 現在のフェーズ:
- 直近の到達点:
- 次の山場:
- いま止めていること:

---

## 2. Active Projects

現在動いている作業だけを列挙する。  
完了済み・保留中・将来構想はここに混ぜない。

| ID | Project | Status | Priority | Next Action | Due / Trigger |
|---|---|---|---|---|---|
| P001 | 例: 公開記事作成 | active | high | 下書き確認 | 2026-05-01 |
| P002 | 例: データ整理 | waiting | medium | 外部回答待ち | 回答受領後 |

---

## 3. This Week

今週だけを見る。  
長期計画ではなく、今週の行動制御用。

### Goals

- 
- 
- 

### Must Do

- 
- 
- 

### Optional

- 
- 
- 

### Do Not Do

- 
- 
- 

---

## 4. Daily Log

日次の軽い記録。  
詳細な日報ではなく、あとから状態復元できる粒度で書く。

### YYYY-MM-DD

- Done:
  - 
- Observed:
  - 
- Decision:
  - 
- Next:
  - 

---

## 5. Pending / Waiting

自分では進められないもの、外部回答待ち、期限待ちを分離する。

| Item | Waiting For | Since | Next Check | Note |
|---|---|---|---|---|
| 例: 外部回答 | ○○からの返答 | 2026-04-30 | 2026-05-07 | 回答後に再開 |

---

## 6. Decisions

現在有効な判断だけを書く。  
古い判断や経緯は `decision_log.md` に退避する。

| Date | Decision | Reason | Valid Until / Review |
|---|---|---|---|
| 2026-04-30 | 例: 今週は新規実装しない | 体調回復優先 | 2026-05-06 |

---

## 7. Constraints

現在の制約条件。  
AIに毎回伝える必要があるものを置く。

### Time / Energy

- 

### Environment

- 

### Tools

- 

### Confidentiality

- 

### Output Rules

- 

---

## 8. Source of Truth

どのファイルを正本として扱うかを明示する。

| Domain | Source File / Folder | Note |
|---|---|---|
| Project Index | `00_meta/project_index.md` | 横断索引 |
| Weekly Plan | `00_meta/weekly/YYYY-WNN.md` | 週次管理 |
| Public Outputs | `05_public_outputs/` | 公開用成果物 |

---

## 9. LLM Instructions

AIがこのファイルを読んだ時の行動規則。

```text
1. 最初にこの `_current_state.md` を読む。
2. 次に `00_meta/README.md` と `00_meta/project_index.md` を読む。
3. 回答前に、対象ProjectのStatusとNext Actionを確認する。
4. active / pending / archived を混同しない。
5. 不明な場合は推測で補完せず、Unknownとして扱う。
6. 公開用に出す場合は、固有名詞・機密情報・個人情報を抽象化する。