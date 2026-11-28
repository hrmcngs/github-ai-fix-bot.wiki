# 更新・保守・障害対応

[目次](Home) · [システム構成](System-architecture) · [AIとセキュリティ](AI-and-security)

## 自動更新

導入先の`Bot update notices`は毎時17分（UTC）に更新を確認します。GitHubの定期実行には遅延があり、即時配送は保証しません。AIの手動・自動モードとは独立しています。

1. 導入記録の管理ファイルとハッシュを読みます。
2. 固定の公開配布元`hrmcngs/github-ai-fix-bot`のmainをコミットSHAに固定します。
3. 配布一覧、Git tree、ファイル種別、容量、Git blobハッシュを検証します。
4. 導入先に独自の変更や既存ファイルとの衝突がないか確認します。
5. 専用ブランチに更新PRを作成し、人間のレビューを待ちます。

上流コード・インストーラーを実行する処理ではありません。AI API・AIキーは使いません。配布元は匿名で読み、導入先のトークンを配布元へ送信しません。

GitHub-hosted runnerの共有IPで匿名REST API枠が尽きる場合があります。残り0の403、または429では、一時bare Gitリポジトリへ固定配布元を取得する方式に切り替えます。checkoutせず、データとして読み、同じコミット・ファイルハッシュを検証して一時領域を削除します。この対応より前の導入版は、手動更新が必要です。

## 更新範囲

| 範囲 | 本体 | config.json | Actions定義 | 追加トークン |
| --- | --- | --- | --- | --- |
| `runtime`（既定） | 更新 | 保持 | 保持 | 不要 |
| `full`（手動） | 更新 | 保持 | 更新 | `AI_BOT_UPDATE_TOKEN` |

fullのトークンは導入先限定のfine-grained PATにContents・Pull requests・WorkflowsのRead and writeを付け、Actions Secretへ登録します。通常の入力欄には貼りません。

runtimeで飛ばしたworkflowのハッシュは旧値のまま保持します。導入記録のコミットSHAは全ファイルを一括更新済みという意味ではありません。workflowに依存する新機能は手動更新まで使えない場合があります。

同じ版・同じ範囲の開いている更新PRは再利用します。見送って閉じた版を自動で作り直しません。更新なしはActions Summaryに表示します。Bot更新PRは自動マージ対象ではありません。

`GITHUB_TOKEN`で作成したPRは通常のpush/PRワークフローが自動起動しない制約があります。必要なCIを手動実行してからマージしてください。[GitHubの説明](https://docs.github.com/en/actions/concepts/security/github_token)

## 手動確認とテスト更新

導入先で更新だけ確認する場合：

- **Actions → Bot update notices → Run workflow → scope=runtime**
- または **AI investigation → Run workflow → operation=update-only**

`operation=investigate`はAI調査を実行します。「更新も確認」のチェックだけでは更新専用になりません。`update-only`はAI設定が未登録・不正でも更新処理と切り離します。

配布元の更新を意図的に作って配送を試す場合：

1. **Bot本体のリポジトリ → Actions → Bot test update → Run workflow**を実行します。
2. コメント1行だけを変えるテスト更新PRが作成されます。未完了なら既存PRを再利用します。
3. 人間がそのPRをレビューしてマージします。
4. 導入先の次の定期確認を待つか、更新専用の手動実行で確認します。
5. 届いた更新PRをレビューします。AIの動作やプロンプトを変更するテストではありません。

テスト更新Actionは配布元のデフォルトブランチからwrite以上の利用者が起動します。導入先から配布元のmainを直接変更する仕組みではありません。

## 手動アップグレード

対象リポジトリ内で実行します。

```sh
curl -fsSL https://raw.githubusercontent.com/hrmcngs/github-ai-fix-bot/main/install.sh | bash -s -- --upgrade
```

既存configを保持し、置換対象をGit管理領域の`ai-bot-backups/upgrade.*`へバックアップします。配置後は`git diff`を確認し、PRで取り込んでください。ソースの取得完了・全対象の事前検査後に配置します。`--ref <40桁SHA>`で版を固定できます。

## アンインストール

Node.jsがある環境で、対象リポジトリ内から実行します。

```sh
curl -fsSL https://raw.githubusercontent.com/hrmcngs/github-ai-fix-bot/main/install.sh | bash -s -- --uninstall
```

導入記録と固定の許可リストを照合し、記録済みBotファイル・config・導入記録をGit管理領域の`ai-bot-backups/uninstall.*`へ全件バックアップ・照合してから削除します。記録がなければ自動削除しません。不正なパス・symlink・バックアップ先があれば削除前に停止します。

未知のファイル、プロジェクトのソース、レポート、Secrets、ラベル、PR、Dependabot設定は残します。空になったBotディレクトリだけを除去します。削除はローカルの変更なので、GitHub上でも停止するには差分をコミットしPRで取り込んでください。実行中ジョブのキャンセルやリモート設定の削除は行いません。

## Dependabotの修正PR

インストーラーはログイン済みGitHub CLIと導入先の管理者権限がある場合、GitHub標準のDependabot alerts / security updatesを有効化します。`--skip-security-updates`で省略できます。

対応エコシステムで修正版が利用可能な脆弱性に対してGitHubがPRを作ります。Botが全依存を無条件に最新化する機能ではありません。更新PRが来ない場合はSecurityのアラート、修正版の有無、dependency graphとsecurity updatesを確認します。

## 障害の切り分け

| 表示・症状 | 確認すること |
| --- | --- |
| `AUTH` / `LIMIT` | AIキーの期限・利用枠。更新後は新しい実行を開始 |
| 修正案の生成失敗 | AI応答・CLI・認証。構文確認やテスト未実行の場合と区別 |
| 検証失敗 | Summaryの失敗コマンド、終了コード、オフラインで利用できる依存・ツール |
| 対象一覧取得失敗 | 対象番号、権限、private送信許可、Dependabot有効化 |
| PR作成失敗 | ActionsによるPR作成許可、contents / pull-requestsのwrite、組織ポリシー |
| 更新元の取得失敗 | 古い更新コントローラー、ネットワーク、匿名API制限、配布形式 |
| 独自変更との競合 | 変更を消さずに停止。差分とバックアップを確認して手動更新 |
| 更新PRが来ない | 最新runの有無・失敗・Summary、定期実行の有効化、更新差分、既存または閉じた更新PR |
| 新しい選択肢がない | runtimeではworkflowを更新しない。手動`--upgrade`で定義も取り込む |

APIキー・トークン・生の外部サービス応答を不具合報告へ貼らないでください。Actionsのrun URL、失敗ジョブ、Secretを含まない安全なエラー分類を使います。
