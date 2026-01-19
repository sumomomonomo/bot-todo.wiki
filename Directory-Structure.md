# Directory Structure

本プロジェクトのディレクトリ構成は、機能ごとに分けることで拡張性を意識しています。
```
.
├ bolt.js # Slack Bot エントリーポイント
├ compose.yaml # Docker Compose 設定（ローカル開発用）
├ package.json
├ yarn.lock
├ todo/
│ ├ index.js # Todo機能のロジック
│ ├ package.json # todoモジュール用設定
│ ├ compose.yaml # todo機能用Docker設定
│ └ test.js # テストコード
└ .gitignore
```
※ .env は .gitignore により管理対象外です。

### 設計方針
- Botの起点を `bolt.js` に集約
- 機能単位でディレクトリを分割し、将来的な拡張を想定