# Setup Guide

本アプリは、Slack App（Bot）として動作します。  
事前に Slack App を作成し、Bot Token 等の設定を行う必要があります。

---

## 前提条件
- Docker
- Docker Compose
- Slack ワークスペース
- Slack App の作成権限

---

## 0. Slack App の作成（事前準備）
Slack API の管理画面から新しい Slack App を作成します。

- Bot User を追加
- Bot Token を発行
- Events API を有効化（実装に応じて設定）

※ 詳細な設定手順は本Wikiでは省略しています。

---

## 1. リポジトリのクローン
当リポジトリをフォークし、リポジトリのクローンを行ってください。
※ 詳細な手順は本Wikiでは省略しています。
## 2. 環境変数の設定
プロジェクト直下に .env ファイルを作成し、以下の環境変数を設定します。
```
SLACK_BOT_TOKEN=xxxx
SLACK_SIGNING_SECRET=xxxx
```
※ .env ファイルは .gitignore により Git 管理対象外です。
## 3. コンテナを起動する
```
docker compose up
```
## 4.Slackで動作確認
以下で起動したのち、Botを追加したSlackワークスペースで[How to Use](How-to-Use) 記載のメッセージを送信
```
yarn start
```