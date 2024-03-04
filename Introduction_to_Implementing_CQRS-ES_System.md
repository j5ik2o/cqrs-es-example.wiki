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

- 書き込み命令を受け付けるAPIサーバ。ドメインオブジェクト(集約)を使ってドメインロジックを実行することが目的
    - Create GroupChat, Post Messageなど
- GraphQLサーバとしてMutationを実装
- ドメインオブジェクトはコマンドを受理すると、ドメインロジックを実行し、状態遷移します。その際にドメインイベントも生成します
- そのドメインイベントはDynamoDBに追加書き込みされます。ドメインイベントとは別に集約のスナップショットも定期的にDynamoDBに保存されます

### Read Model Updater

- Write API Serverが生成したドメインイベントをDynamoDBから読み出し、リードモデルをMySQL上に生成するコンポーネント
- MessagePostedイベントが発生すると、Read DB上のMessageｓテーブルにMessageリードモデルを構築します。
- 本番ではAWS Lambdaを想定しているが、ローカルではスタブ上から関数呼び出しする実装

### Read API Server

- 読み込み命令を受け付けるAPIサーバ。MySQL上にあるリードモデルを読み込んでレスポンスを返すことが目的
    - Get GroupChat, Get Messageなど
- GraphQLサーバとしてQueryを実装

# コードベースの概要

- レイヤー構造はクリーンアーキテクチャっぽいものです。
- 実行環境はDockerのみ

## レイヤー構造

### レイヤーの概要

- コマンド側
    - ドメイン層(command/domain)
    - コマンドプロセッサ(command/processor)
    - インターフェイスアダプタ
        - 契約（command/interface-adaptor-if)
        - 実装(command/interface-adaptor-impl)
- クエリ側
    - インターフェイスアダプタ(query/interface-adaptor)
- 中間
    - Read Model Updaterのリードモデル更新用関数(rmu)
    
### ドメイン層
### ユースケース層
### インターフェイスアダプタ層
### ブートスラップ


## 実行環境

### Docker

- Dockerfile
- Docker Compose構成

