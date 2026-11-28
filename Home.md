# github-ai-fix-bot システム詳細

GitHub ActionsでIssue・Dependabotアラートの調査、修正PRの提案、PRレビューを実行するBotです。各リポジトリに導入し、そのリポジトリのAIキーを使います。独自の管理サーバーやWeb管理画面はありません。

## 目次

| ページ | 内容 |
| --- | --- |
| [システム構成](System-architecture) | コンポーネント、配置、データの流れ |
| [実行フロー](Execution-flow) | コマンド、ラベル、一括処理、検証、公開 |
| [AI連携とセキュリティ](AI-and-security) | AI選択、キー、権限、隔離、制約 |
| [更新・保守・障害対応](Updates-and-maintenance) | 自動更新、テスト更新、削除、エラーの見方 |
| [操作・設定の詳細ガイド](https://github.com/hrmcngs/github-ai-fix-bot/blob/main/docs/guide.md) | 設定項目と操作手順の全体 |

## まず使う場合

[README](https://github.com/hrmcngs/github-ai-fix-bot#readme)から導入してください。このWikiは内部の動作と運用上の制約を説明します。

修正案は検証後にPRで提案します。人間のレビューが必要です。自動マージには別途、専用ラベルと承認・保護ルールが必要で、Bot更新PRは自動マージしません。

説明の基準：2026-11-28、[mainの実装 20101f2](https://github.com/hrmcngs/github-ai-fix-bot/tree/20101f2bcf6886460930bcbf4e6344c84e9c97a1)。実際の動作は導入先のファイルと設定に依存します。
