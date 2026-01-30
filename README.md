# 概要
Nginx をリバースプロキシとして利用し、異なるポートで稼働する複数の Rails アプリケーション（Puma）へリクエストを振り分ける構成を構築する。<br>
**構築詳細** : [ローカル環にて、Docker Compose で単一のNginx から複数の Ruby on Rails を公開する環境を構築](https://qiita.com/kengo-sk8/items/e3a1ab9a88bffebe29c2)

# 前提条件
- [Docker Desktop](https://formulae.brew.sh/cask/docker)がインストールされている
- 2台以上のRailsサーバーを用意する


# コンテナー起動コマンド一覧
```sh
# イメージ作成
docker compose build --no-cache

# 起動
docker compose up -d

# 停止
docker compose down
```

# 疎通テスト
以下のコマンド実行する事でそれぞれのコンテナーにアクセス可能
（`Nginx`経由で`Rails`にアクセスできる事を確認できる）
```sh
# web1
curl http://localhost:81/

# web2
curl http://localhost:82/

# web3
curl http://localhost:83/
```


# 補足コマンド一覧
**※ トラブルシューティングや開発環境の初期化時などに使用する**

### コンテナに入るコマンド
各コンテナ内に入ってコマンド操作を行う。
（Rails環境用、nginx用、DB用）
```sh
# Rails (web1) 環境
docker exec -it web1 /bin/bash

# Nginx環境
docker exec -it nginx /bin/bash

# db環境
docker exec -it db /bin/bash
```

### Docker環境を初期化するコマンド
-使用中のコンテナ・ネットワーク・イメージ・ボリューム・孤立コンテナをすべて削除し、完全にクリーンな状態に戻すコマンド。
```sh
docker-compose down --rmi all --volumes  --remove-orphans && docker volume prune -f
```

未使用のコンテナ・ネットワーク・イメージ・キャッシュなどを一括で削除して、Docker環境を軽量化するコマンド。
```sh
docker system prune -f
```
