## CQRS/Event Sourcingシステム実装入門

2024/3/24 Object-Oriented Conference 2024


# プログラム概要

- 以下の見出しを作る

# ハンズオンの目的

CRUDシステムより、複雑なCQRS/Event Sourcingを理解する

# 環境準備

- リポジトリURLの確認
- とりあえず、IDEで開く
- 動作確認する

# システム構成

- システム構成図の確認

## コンポーネント

### Write API Server

- 書き込み命令を受け付けるサーバ
- Create GroupChat, Post Messageなど
- GraphQLサーバとしてMutationを実装
- DynamoDBに対して読み書きを行う

### Read API Server

- 読み込み命令を受け付けるサーバ
- Get GroupChat, Get Messageなど
- GraphQLサーバとしてQueryを実装
- MySQLを想定してリードモデルの読み込みを行う

### Read Model Updater

- Write API Serverが生成したドメインイベントをDynamoDBからコンシュームし、Read ModelをMySQL上に生成するコンポーネント
- MessagePostedイベントが発生すると、Read DB上のMessageｓテーブルにMessageリードモデルを構築します。
- 本番ではAWS Lambdaを想定しているが、ローカルではスタブ上から関数呼び出しする実装

# コードベースの概要

- レイヤー
- 実行環境

## レイヤー構造

### レイヤーの概要    
### ドメイン層
### ユースケース層
### インターフェイスアダプタ層
### ブートスラップ


## 実行環境

### Docker

- Dockerfile
- Docker Compose構成

