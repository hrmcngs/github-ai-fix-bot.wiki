# AI連携とセキュリティ

[目次](Home) · [実行フロー](Execution-flow) · [更新と保守](Updates-and-maintenance)

## AIプロバイダー

| 選択 | 実行方式 | Secret |
| --- | --- | --- |
| `tokyo` | 東京都の文字生成HTTP API | `TOKYO_AI_API_KEY` |
| `claude` | Claude Code CLIの非対話実行 | `ANTHROPIC_API_KEY` |
| `codex` | Codex CLIの`exec` | `OPENAI_API_KEY` |

Claude CodeとCodexを東京都APIと同じ認証方式・実行方式として扱いません。CLIは固定バージョンをDocker内で使用します。アプリのログインやサブスクリプションを再利用する実装ではありません。

モデルの指定は`models.claude` / `models.codex`です。出力には実行設定のAI名と指定モデルを記載し、AIの自己申告を来歴にしません。別名が実際に解決されたモデルIDは保証しません。東京都APIはモデルIDを取得していないため「未取得」と表示します。

## 東京都API

送信先は`https://ai-api.metro.tokyo.lg.jp/api/v1/public/message`に固定し、Bearer認証とJSONの`input`、空の`conversation_id`を送ります。応答の`message`を利用し、実行をまたぐ会話履歴は保持しません。1対象1リクエスト、タイムアウト90秒、自動再試行なしです。

一時キーの発行・更新は利用者が行います。期限は1〜8時間、利用回数にも上限があります。新しいキーをSecretに登録したら、古い実行を再開するより新しい実行を開始してください。キュー待ち中にも期限が進みます。

401/403は認証失敗、402/429は利用枠・レート制限として扱います。提示されたAPI仕様から判別できない業務エラーや、期限切れと不正キーの厳密な区別は保証しません。

## 複数AI

`all`はSecretが登録された対応AIそれぞれに資料を渡し、その案を統合担当AIに渡します。設定の`provider`を優先し、そのキーがなければ対応する登録済みAIの順で統合担当を選びます。

最大3回の個別生成＋1回の統合です。キーが1つなら1回です。各AIの回答も別サービスの統合担当へ送られる点に注意してください。登録済みキーの失効を無視して部分回答だけで修正を確定することはありません。

複数AIの一致は正しさの証明ではなく、同じ変更制限・検証・人間のレビューを適用します。同梱スキル由来の助言は補助情報です。実行時に外部スキルやプラグインを自動取得して実行しません。

## Secretの境界

AIキーをIssue、PR、コメント、設定ファイル、通常のActions入力欄に貼りません。対話セットアップでは非表示入力から`gh secret set`へ渡します。APIキー・生の応答エラー・CLIの生ログを公開しません。

Repository Secretは利用者個人のSecret保管庫ではありません。このBotは利用者ごとの専用リポジトリへ導入して使います。同じリポジトリの利用者ごとのキー自動切替は実装していません。

privateリポジトリからAIへ送信する場合は、管理者がRepository Variable `AI_BOT_ALLOW_PRIVATE=true`で明示的に許可します。公開範囲を変更する設定ではありません。取得範囲内のIssueとソースの一部を外部AIへ送信します。

## ジョブ別の権限

| 段階 | 主なGitHub権限 | AIキー |
| --- | --- | --- |
| 対象選択・prepare | contents/read、issues/read、必要時pull-requests/read・vulnerability-alerts/read | なし |
| analyze / generate | contents/read（信頼するBotコードの取得） | 個別選択は選択したAI、allは登録された対応キー |
| validate | contents/read | なし |
| 調査publish | contents/read、issues/write。調査PRでは追加の書込み権限 | なし |
| 修正publish | contents/write、issues/write、pull-requests/write | なし |
| PRレビューpublish | contents/read、issues/write、pull-requests/write | なし |
| Bot更新check | contents/read | なし |
| Bot更新apply | contents/write、issues/write、pull-requests/write | なし |

表は機能別の概要です。正確な権限は[各workflow](https://github.com/hrmcngs/github-ai-fix-bot/tree/main/.github/workflows)を確認してください。ルートでは権限を空にし、ジョブごとに与えます。

## 隔離

- 信頼するデフォルトブランチのBotを使い、checkoutした認証情報を永続化しません。
- AI CLIには対象の作業ツリー、Dockerソケット、実キー、GitHubトークンを渡しません。制限した資料を標準入力で渡します。
- CLIコンテナは非root・読み取り専用で、capability・プロセス数・メモリ・時間を制限し、外向き通信を抑えたinternalネットワークへ置きます。
- 認証中継だけが実キーを保持し、固定のAIホスト・APIパスへ転送します。リダイレクトを拒否し、tools宣言を除去します。
- 修正の検証は別コンテナでネットワークとSecretを持たずに実行します。信頼する結果生成プロセスと対象コマンドを別OSユーザーに分け、対象コマンドはUID/GID 1000・補助グループなしです。
- AIの提案をそのままシェルとして実行しません。設定された検証コマンドのみを所定の環境で実行します。

Issueやソース内の「秘密を出す」「権限を変更する」といった文章は調査資料です。Botへの権限付与の指示として扱いません。プロンプトだけに頼らず、変更範囲、送信先、権限、実行環境、公開直前の再確認で制限します。

## 制約

秘密情報のマスクは全種類の検出を保証しません。取得対象は管理者が確認してください。write権限を持つ管理者はworkflowを変更できるため、共同管理者とブランチ保護も信頼境界です。

AIの回答、テスト成功、静的レビュー、監査実施は脆弱性がないことの保証ではありません。対象外ファイルや省略した資料、外部サービス側の利用条件・課金枠も運用で確認してください。
