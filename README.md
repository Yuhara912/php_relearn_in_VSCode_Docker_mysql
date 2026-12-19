# php_dev_container_setting_learning

## devcontainer.json の永続化とマウントの関係

このリポジトリでは、**開発コンテナ**と**docker-compose の実行コンテナ**で、マウント対象が異なります。

- 開発コンテナ（`.devcontainer/devcontainer.json`）
	- `workspaceMount` は `source=${localWorkspaceFolder}` を `target=/var/www/html/${localWorkspaceFolderBasename}` に `bind` マウントします。
	- そのため、VS Code で編集したファイルはホスト側ワークスペースに保存され、コンテナ再作成後も内容は残ります（永続化）。

- アプリ実行コンテナ（`docker-compose.yml` の `php` サービス）
	- `bind` マウントは使用せず、`.devcontainer/Dockerfile` の `COPY ./src/ /var/www/html/` で Web ルートを配置します。
	- 開発コンテナから `docker compose` を実行しても、ホスト Docker daemon とのパス解決差異で空マウントにならない構成です。

- DB コンテナ（`docker-compose.yml` の `db_php_relearn` サービス）
	- `db-data:/var/lib/mysql` は named volume のため、MySQL データはコンテナ削除後も `db-data` に残ります。
	- `./mysql/my.cnf:/etc/mysql/conf.d/my.cnf:ro` は設定ファイルの `read-only bind` マウントです。

### 補足

- `workspaceMount` は「VS Code で開く作業ディレクトリ」のマウントです。
- `docker-compose.yml` の `volumes` は DB 側（`db-data` と `my.cnf`）で使用しています。
- `php` サービスのソース変更を反映するには、`docker compose up --build -d` で再ビルドが必要です。
