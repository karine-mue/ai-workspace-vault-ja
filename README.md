# AI Workspace Vault

人間とAIが同じ作業状態を参照するための共有作業場テンプレート。

## コンセプト

- チャット履歴を信頼できる情報源として依存しない。
- プロジェクトの現在状態をMarkdownファイルに保持する。
- AIシステムが同一のワークスペース構造を読むことで文脈を回復できるようにする。
- 元資料、プロジェクト状態、事業設計、調査ログ、公開成果物を分離する。

```text
リモート: Google Driveまたは他のクラウドストレージ
  - 商用AIサービスはコネクタまたはツール経由でファイルを読み書きできる。

ローカル: デスクトップ同期クライアント
  - 人間ユーザーはローカルでファイルを編集する。
  - ローカルLLMおよびローカルツールはローカルコピーを読み取れる。
  - 同期がリモートとローカルを橋渡しする。
```

## ディレクトリ構造

```text
ai-shared-workspace-template/
├── README.md
├── LICENSE
├── .gitignore
├── _current_state.md
├── 00_meta/
│   ├── README.md
│   ├── project_index.md
│   ├── llm_usage.md
│   ├── decision_log.md
│   └── weekly/
│       └── YYYY-WNN.md
├── 01_core_profile/
│   └── README.md
├── 02_source_history/
│   └── README.md
├── 03_research_projects/
│   └── README.md
├── 04_business_design/
│   └── README.md
├── 05_public_outputs/
│   └── README.md
├── 99_archive_unsorted/
│   └── README.md
└── obsidian_templates/
    ├── daily_log.md
    ├── project_note.md
    └── decision_log_entry.md
```

## AIによるワークスペースの読み取り方

推奨される読み取り順:

1. `_current_state.md`
2. `00_meta/README.md`
3. `00_meta/project_index.md`
4. 対象フォルダのREADME
5. 対象ファイル
6. 必要に応じて元資料ファイル

## Obsidianユーザー向け

このテンプレートはObsidianのvaultとして使用できる。

ただし、`.obsidian/`はローカルワークスペース状態とユーザー固有の設定を含むため、Gitでは意図的に無視される。

Obsidianテンプレートを使用する場合は、`obsidian_templates/`内のファイルを各自のObsidianテンプレートフォルダにコピーする。

## 設計原則

```text
_current_state.md             = 状態管理
00_meta/README.md            = 構造管理
00_meta/project_index.md     = 参照管理
```

ワークスペースそのものが永続的なコンテキスト層となる。