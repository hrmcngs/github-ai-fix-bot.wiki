# システム構成

[目次](Home) · [実行フロー](Execution-flow) · [AI連携とセキュリティ](AI-and-security)

## 全体像

```mermaid
flowchart TD
    A[Issue・PRコメント / ラベル / Actions手動実行] --> B[対象選択・起動者の権限確認]
    B --> C[prepare: 対象SHAと許可範囲の資料を固定]
    C --> D[analyze / generate: 選択したAIで調査・修正案生成]
    D --> E{修正するか}
    E -->|調査・レビュー| G[公開直前に対象と権限を再確認]
    E -->|コード修正| F[validate: Secretなし・ネットワークなしで検証]
    F -->|成功| G
    F -->|失敗| H[PRを作らず安全な失敗理由を表示]
    G --> I[コメント / 調査レポートPR / 修正PR / COMMENTレビュー]
    J[定期実行 / 更新専用の手動実行] --> K[AIを使わずBotの更新確認]
    K --> L[専用ブランチに更新PR]
```

GitHubが起動イベント、権限、実行履歴、成果物、PRを管理します。AIサービスへの通信とCLIの取得には外部サービスを使います。GitHub内だけでモデルを実行する仕組みではありません。

## ファイル配置

| 配置 | 役割 |
| --- | --- |
| `.github/ai-bot/config.json` | AI、モデル、取得パス、修正・自動マージの設定。秘密情報は書かない |
| `.github/ai-bot/src/` | Node.jsのコントローラーと検証・公開処理 |
| `.github/ai-bot/Dockerfile` | AI CLI・認証中継コンテナの構築 |
| `.github/ai-bot/Dockerfile.verify` | Secretを持たないコード検証用コンテナ |
| `.github/ai-bot/distribution.json` | 配布するBotファイルの一覧 |
| `.github/ai-bot/installation.json` | 導入元、コミットSHA、管理対象ファイルのGit blobハッシュ |
| `.github/workflows/` | 起動条件、ジョブ間の依存、権限、Secretの受け渡し |
| `reports/ai/issue-<番号>.md` | 調査結果をPRにする場合の保存先 |

Bot実行コードの外部npm依存はありません。既存アプリの`package.json`をBot用に置き換える必要もありません。Node.jsとDockerを使うGitHub-hosted Ubuntu runnerが対象です。

## コントローラー

| モジュール | 責務 |
| --- | --- |
| `bulk.js` | Issue・アラートの一覧、権限確認、matrixへの分割 |
| `main.js` / `core.js` | 調査資料とプロンプト、調査の生成・公開 |
| `fix.js` / `fix-core.js` | 修正案、許可する変更、検証結果、修正PR |
| `review.js` | PR差分の静的レビューとCOMMENT投稿 |
| `conflicts.js` | PRの共通祖先・head・baseを使う競合統合案 |
| `providers.js` / `cli.js` / `broker.js` | 東京都API、CLI、認証中継 |
| `ai-selection.js` / `guidance.js` | AIの選択・統合、同梱した助言の適用 |
| `verify-container.js` | 隔離した検証コマンドの実行と結果生成 |
| `proposals.js` / `proposal-state.js` | 専用ブランチ、PR、旧版の識別・参照 |
| `markdown.js` | AI出力を投稿する際のMarkdown整形 |
| `updates.js` | AIを使わないBot更新の取得・検証・PR作成 |
| `auto-merge.js` | 明示設定・承認・保護ルールがそろったBot提案のマージ |

## ワークフロー

| ファイル | 主な用途 |
| --- | --- |
| `investigate.yml` / `investigate-one.yml` | 一覧選択と対象ごとの調査・調査PR |
| `fix.yml` / `fix-one.yml` | 一覧選択と対象ごとの修正・競合対応 |
| `review.yml` | PRレビュー |
| `proposal-updates.yml` | Issue本文更新に伴う旧Bot提案の整理 |
| `auto-merge.yml` | 条件を満たすBot提案のマージ |
| `bot-updates.yml` | 導入先のBot更新確認と更新PR |
| `check.yml` | 配布元の構文・テスト・CLI・隔離環境の検証 |
| `test-update.yml` | 配布元だけでテスト更新PRを作成 |

`check.yml`と`test-update.yml`は配布元の保守用です。すべてのワークフローが導入先へ配布されるわけではありません。

## データの範囲

通常調査はデフォルトブランチのSHAを固定し、Issue本文またはアラートと許可パスの一部を収集します。既定値は最大12ファイル、1ファイル16000バイト、合計64000バイトです。全リポジトリを読んだ結果ではありません。

`include`は末尾`/`のディレクトリ前方一致、またはファイル完全一致です。globではありません。通常調査の資料に任意のIssueコメント・README・外部URLを自動収集しません。PRレビューと競合統合は、それぞれ専用の資料取得処理を使います。

成果物には容量上限とマスク処理を適用し、通常の調査資料・結果は保持期間1日のActions成果物でジョブ間に渡します。publicリポジトリの投稿・Summaryは公開情報として扱ってください。
