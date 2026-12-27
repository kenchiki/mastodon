# Mastodon のローカル開発環境

## 起動

- Docker を起動し、ターミナルで Mastodonリポジトリのルートに移動します。以降のコマンドはここで実行します。
- mastodon_commandリポジトリをMastodonと同じ親ディレクトリに置きます。Compose が `/workspace/mastodon_command` に読み取り専用でマウントします。
- チェックアウト中の Mastodon を開発モードで起動します。

  ```sh
  docker compose -f local/docker-compose.yml up -d --build --wait
  ```

  - 初回は Ruby と JavaScript の依存関係をインストールし、データベースを初期化します。
  - 起動の進捗は `docker compose -f local/docker-compose.yml logs -f app` で確認できます。

- 起動コマンドが完了したら、[http://localhost:3000](http://localhost:3000) を開きます。

## ログイン
- 初期管理者のメールアドレス
  - admin@localhost
- パスワード
  - mastodonadmin

## カスタマイズ後の再起動

Mastodon のソースや `Gemfile` を編集したら、`app` を再起動します。起動時に `bin/setup` が依存関係をインストールし、必要なマイグレーションを実行します。

```sh
docker compose -f local/docker-compose.yml restart app
docker compose -f local/docker-compose.yml logs -f app
```

`local/Dockerfile` や `local/docker-compose.yml` を変更した場合は、起動時と同じ `up -d --build --wait` を実行します。Mastodon のバージョンを切り替える際は、`local/Dockerfile` の Ruby と Node.js のバージョンを `.ruby-version` と `.nvmrc` に合わせます。

## ローカルのおみくじGemを使う

- Mastodon の `Gemfile` に以下を追加します。`mastodon_command` がすでに宣言されている場合は、その行を置き換えます。

  ```ruby
  gem 'mastodon_command', path: '../mastodon_command'
  ```

- 再起動で反映します。

  ```sh
  docker compose -f local/docker-compose.yml restart app
  ```

## 停止

```sh
docker compose -f local/docker-compose.yml down
```

PostgreSQL と Redis のデータは Docker ボリュームに保存されます。
