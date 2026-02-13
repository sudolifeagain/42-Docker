# 42 Docker Environment

42 Tokyo の開発環境を Docker で再現するプロジェクトです。
ホストマシン (Ubuntu 22.04) のランタイム・コンパイラ構成を、他の PC でもそのまま利用できます。

### セットアップ

```shell
cp .env.example .env
```

`.env` を開き、`HOST_WORKSPACE_PATH` を自分のワークスペースパスに変更してください。

```env
# Windows例
HOST_WORKSPACE_PATH=C:\Users\YourName\Documents\Github

# Mac/Linux例
HOST_WORKSPACE_PATH=/home/yourname/projects
```

### 使い方

#### VS Code Dev Containers（推奨）

1. `42-mywork`フォルダをVS Codeで開く
2. 自動的にDev Containerで再オープンされます

**ローカルに戻る場合**：左下の緑アイコン → 「Reopen Folder Locally」

#### 手動操作

```shell
# ビルド & 起動
docker compose up -d

# コンテナに入る
docker compose exec 42env zsh

# 停止
docker compose down
```

### バージョン管理

`.env` でツールのバージョンを一元管理しています。変更後は再ビルドしてください。

```env
GCC_VERSION=10              # gcc/g++ のバージョン (apt サフィックス)
CLANG_VERSION=12            # clang のバージョン (apt サフィックス)
GO_VERSION=1.18.1           # Go の正確なバージョン
NODE_MAJOR_VERSION=0        # 0=Ubuntu標準(v12), 22=NodeSource v22.x
```

```shell
# バージョン変更後の再ビルド
docker compose build --no-cache
docker compose up -d
```

### 含まれるツール

| カテゴリ | ツール |
|----------|--------|
| C/C++ | gcc, g++, clang, make, cmake, valgrind, nasm, binutils |
| 言語 | Python3, Node.js, Go, Ruby, PHP, Perl |
| エディタ | vim, nano |
| ユーティリティ | git, curl, wget, zsh, man |
| 42 専用 | norminette, francinette (raco) |

### トラブルシューティング

#### YAMLエラーが発生する場合
`docker-compose.yml`にタブ文字が含まれていないか確認してください。
