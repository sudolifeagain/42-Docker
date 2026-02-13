# 42 Docker Environment

42のプロジェクト開発用Docker環境です。

## セットアップ

### 環境変数

`.env`ファイルにワークスペースのパスを設定してください：

```env
HOST_WORKSPACE_PATH=C:/Users/あなたのユーザー名/Documents/Github
```

## 使い方

### VS Code Dev Containers（推奨）

1. `42-mywork`フォルダをVS Codeで開く
2. 自動的にDev Containerで再オープンされます

**ローカルに戻る場合**：左下の緑アイコン → 「Reopen Folder Locally」

### 手動操作

```shell
# コンテナを起動
docker compose up -d

# コンテナに接続
docker compose exec 42env bash

# コンテナを停止
docker compose down
```

## トラブルシューティング

### YAMLエラーが発生する場合
`docker-compose.yml`にタブ文字が含まれていないか確認してください。
