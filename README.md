# AI Automation Prompts

Prompts for AI-powered scheduled automations.

ChatGPTなどの定期実行タスクで利用するプロンプトを管理するPublicリポジトリです。

## プロンプト

| タスク | 内容 | プロンプト |
| --- | --- | --- |
| セキュリティ速報 | エンジニア向けの重要なセキュリティ情報をWeb検索で調査し、日本語で報告 | [security-briefing.md](prompts/security-briefing.md) |
| 投資・マーケット速報 | 日本株・米国株・マクロ経済・為替・金利の重要情報を毎朝まとめて日本語で報告 | [investment-briefing.md](prompts/investment-briefing.md) |
| GitHub障害情報 | GitHub Statusの新規障害・復旧・原因報告を障害ごとのSlackスレッドに集約 | [github-status-briefing.md](prompts/github-status-briefing.md) |
| サービス障害情報 | 複数サービスの障害・重要メンテナンスをSlackに通知 | [service-status-briefing.md](prompts/service-status-briefing.md) |
| 技術情報ダイジェスト | 技術フィードから日次の速報と週次の学習記事を選び、Slackに配信 | [tech-news-digest.md](prompts/tech-news-digest.md) |

Slack向けの3本は、実行環境で収集元・通知先・実行時刻などを指定します。GitHub専用版と複数サービス版は、同じ通知先のGitHub障害をどちらか一方に担当させてください。技術情報ダイジェストの日次・週次タスクには、候補を共有する非公開の永続ストレージが必要です。

## 実行設定（ChatGPT）

### セキュリティ速報

- **タスク名**：セキュリティ速報
- **実行時刻**：毎日 08:00、11:30、17:30（JST）
- **通知先**：ChatGPTのスケジュールタスク内（プッシュ通知・メールはChatGPTアカウントの設定に従う）
- **外部送信**：Slackなどへの投稿なし

### 投資・マーケット速報

- **タスク名**：投資・マーケット速報
- **実行時刻**：毎日 08:00（JST）
- **通知先**：ChatGPTのスケジュールタスク内（プッシュ通知・メールはChatGPTアカウントの設定に従う）
- **外部送信**：Slackなどへの投稿なし

## 公開に関する注意

Publicリポジトリです。APIキー、アクセストークン、パスワード、個人情報、社内限定情報をコミットしないでください。
