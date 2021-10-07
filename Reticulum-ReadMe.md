このドキュメントは原作 [Reticulum README](https://github.com/mozilla/reticulum/blob/master/README.md) を翻訳したものです。最新の情報は原作をご参照ください。  
This document is a translation of the original [Reticulum README](https://github.com/mozilla/reticulum/blob/master/README.md). Please refer to the original for the latest information.

# Reticulum
**Reticulum** は Social Mixed Reality に特化した、ゲームネットワーキングと Web API のハイブリッドサーバーです。
<!--Note: **Due to our small team size, we don't support setting up Reticulum locally due to restrictions on developer credentials. Although relatively difficult and new territory, you're welcome to set up this up yourself. In addition to running Reticulum locally, you'll need to also run [Hubs](https://github.com/mozilla/hubs) and [Dialog](https://github.com/mozilla/dialog) locally because the developer Dialog server is locked down and your local Reticulum will not connect properly)**-->

<!--Reference [this discussion thread](https://github.com/mozilla/hubs/discussions/3323) for more information. -->

>原作からの注： 開発チームの規模が小さく限界があるため、我々はローカルでの Reticulum のセットアップはサポートしません。それと同時に比較的難しく新しい分野ではありますので、ご自身でセットアップを行っていただくことは勉強になると思います。なお、 Reticulum をローカルで実行するには、[Hubs](https://github.com/mozilla/hubs) と [Dialog](https://github.com/mozilla/dialog) もローカルで実行する必要があります。なぜなら開発者用の Dialog サーバーはロックダウンされており、ローカルの Reticulum からは正しく接続できないためです。  
詳細は[このディスカッションスレッド](https://github.com/mozilla/hubs/discussions/3323)をご覧ください。

<!--A hybrid game networking and web API server, focused on Social Mixed Reality.-->

## Development

<!--### 1. Install Prerequisite Packages:-->
### 1. 前提条件となるパッケージのインストール

<!--#### PostgreSQL (recommended version 11.x):-->
### PostgreSQL (推奨バージョン 11.x):

Linux:

<!--On Ubuntu, you can use-->
Ubuntu であれば以下を実行します。
```
apt install postgresql
```

<!--Otherwise, consult your package manager of choice for other Linux distributions-->
他の Linux ディストリビューションの場合は、それぞれのパッケージマネージャに問い合わせてください。

Windows: https://www.postgresql.org/download/windows/

Windows WSL: https://github.com/michaeltreat/Windows-Subsystem-For-Linux-Setup-Guide/blob/master/readmes/installs/PostgreSQL.md

#### Erlang (v22) + Elixr(v1.8) + Phoenix

https://elixir-lang.org/install.html

<!--Note: On Linux, you may also have to install the erlang-src package for your distribution in order to compile dependencies successfully.-->
注：Linuxでは、依存関係を正しくコンパイルするために、お使いのディストリビューションで erlang-src パッケージをインストールする必要があるかもしれません。

https://hexdocs.pm/phoenix/installation.html

#### Ansible

https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html

<!-- ### 2. Setup Reticulum:-->
### 2. Reticulum のセットアップ

<!--Run the following commands at the root of the reticulum directory:-->
以下のコマンドを Reticulum ディレクトリのルートで実行してください。

1. `mix deps.get`
2. `mix ecto.create`
   <!--* If step 2 fails, you may need to change the password for the `postgres` role to match the password configured `dev.exs`.-->
   * step2で失敗した場合、`dev.exs` で設定されたパスワードと一致するように `postgres` のパスワードを変更する必要があります。
   <!--* From within the `psql` shell, enter `ALTER USER postgres WITH PASSWORD 'postgres';`-->
   * `psql` シェル上で、`ALTER USER postgres WITH PASSWORD 'postgres';` を実行してください。
   <!--* If you receive an error that the `ret_dev` database does not exist, (using psql again) enter `create database ret_dev;`-->
   * `ret_dev` データベースが存在しないという旨のエラーが発生した場合は、(`psql`シェル上で) `create database ret_dev`を実行してください。
<!--3. From the project directory `mkdir -p storage/dev`-->
3. プロジェクトディレクトリ下で `mkdir -p storage/dev` を実行します。

<!--### 3. Start Reticulum-->
### 3. Reticulum の起動

<!--Run `scripts/run.sh` if you have the hubs secret repo cloned. Otherwise `iex -S mix phx.server`-->
hubs の secret repo がクローンされている場合は、`scripts/run.sh` を実行し、それ以外の場合は `iex -S mix phx.server` を実行してください。

<!--## Run Hubs Against a Local Reticulum Instance-->
## Reticulum のローカルインスタンスに対する Hubs の実行

<!--### 1. Setup the `hubs.local` hostname-->
### 1. ホストネーム `hubs.local` のセットアップ

<!--When running the full stack for Hubs (which includes Reticulum) locally it is necessary to add a `hosts` entry pointing `hubs.local` to your local server's IP.
This will allow the CSP checks to pass that are served up by Reticulum so you can test the whole app. Note that you must also load hubs.local over https.-->
( Reticulum を含む) Hubs のフルスタックをローカルで実行する場合、`hubs.local`をローカルサーバ向けのIPである `hosts`エントリに追加する必要があります。

<!--On MacOS or Linux:-->
MacOS あるいは Linux では、

```bash
nano /etc/hosts
```

<!--From there, add a host alias-->
そこにホストのエイリアスを追加してください。

Example:
```bash
127.0.0.1   hubs.local
```

<!--### 2. Setting up the Hubs Repository-->
### 2. Hubs リポジトリのセットアップ

<!--Clone the Hubs repository and install the npm dependencies.-->
Hubs リポジトリをクローンし、npm の依存関係をインストールします。

```bash
git clone https://github.com/mozilla/hubs.git
cd hubs
npm ci
```

<!--### 3. Start the Hubs Webpack Dev Server-->
### 3. Hubs Webpack Dev Server の起動

<!--Because we are running Hubs against the local Reticulum client you'll need to use the `npm run local` command in the root of the `hubs` folder. This will start the development server on port 8080, but configure it to be accessed through Reticulum on port 4000.-->
Hubs をローカルの Reticrum クライアントに対して実行するためには、`hubs` ディレクトリのルートにある `npm run local` コマンドを使用します。これにより、開発サーバーではポート8080で起動しますが、Reticulum からはポート4000でアクセスされるように設定されます。

<!--### 4. Navigate To The Client Page-->
### 4. クライアントページへ移動

<!--Once both the Hubs Webpack Dev Server and Reticulum server are both running you can navigate to the client by opening up:-->
Hubs Webpack Dev Server と Reticulum server を起動したら、以下のURLを開くことでクライアントに移動できます。

https://hubs.local:4000?skipadmin

<!-- > The `skipadmin` is a temporary measure to bypass being redirected to the admin panel. Once you have logged in you will no longer need this.-->
> `skipadmin` は管理画面にリダイレクトされないようにするための一時的な措置です。一旦ログインしたら、必要なくなります。

<!--### 5. Logging In-->
### 5. ログイン

<!--To log into Hubs we use magic links that are sent to your email. When you are running Reticulum locally we do not send those emails. Instead, you'll find the contents of that email in the Reticulum console output.-->
Hubs へのログインには、あなたのメールに送られるマジックリンクを使用します。Reticulum をローカルで起動している場合は、これらのメールは送信されません。その代わり、Reticulum のコンソールにメールの内容が表示されます。

<!--With the Hubs landing page open click the Sign In button at the top of the page. Enter an email address and click send.-->
Hubs のランディングページを開いた状態で、ページ上部の「Sign In」ボタンをクリックします。メールアドレスを入力し、送信をクリックします。

<!--Go to the reticulum terminal session and find a url that looks like https://hubs.local:4000/?auth_origin=hubs&auth_payload=XXXXX&auth_token=XXXX-->
Reticulum を起動しているターミナルセッションに切り替え、https://hubs.local:4000/?auth_origin=hubs&auth_payload=XXXXX&auth_token=XXXX のようなURLを見つけます。

<!--Navigate to that url in your browser to finish signing in.-->
見つけたURLをブラウザで開くと、ログインが完了します。

<!--### 6. Creating an Admin User-->
### 6. 管理者ユーザーの作成

<!--After you've started Reticulum for the first time you'll likely want to create an admin user. Assuming you want to make the first account the admin, this can be done in the iex console using the following code:-->
Reticulum を初めて起動できた後は、管理者ユーザーを作成することになるでしょう。最初のアカウントを管理者に設定したい場合は、iex のコンソールで以下のコードを実行します。

```
Ret.Account |> Ret.Repo.all() |> Enum.at(0) |> Ecto.Changeset.change(is_admin: true) |> Ret.Repo.update!()
```

<!--### 7. Start the Admin Portal server in local development mode-->
### 7. Admin Portal サーバーをローカル開発モードで起動

<!--When running locally, you will need to also run the admin portal, which routes to hubs.local:8989
Using a separate terminal instance, navigate to the `hubs/admin` folder and use:-->
ローカルで起動している場合、hubs.local:8989 にルーティングされている Admin Portal も起動させる必要があります。
別のターミナルを使って、`hubs/admin` ディレクトリに移動し、以下のコマンドを実行します。
```
npm run local
```

<!--You can now navigate to https://hubs.local:4000/admin to access the admin control panel-->
これで https://hubs.local:4000/admin に移動すると、管理者用コントロールパネルにアクセスできるようになります。

<!--## Run Spoke Against a Local Reticulum Instance-->
## ローカル Reticulum インスタンスに対して Spoke の起動

<!--1. Follow the steps above to setup Hubs
2. Clone and start spoke by running `./scripts/run_local_reticulum.sh` in the root of the spoke project
3. Navigate to https://hubs.local:4000/spoke-->
1. 上記の手順でHubをセットアップします。
2. スポークプロジェクトをクローンし、そのルートで`./scripts/run_local_reticulum.sh`を実行し、起動します。
3. https://hubs.local:4000/spoke に移動します。

<!--## Run Reticulum against a local Dialog instance-->
## ローカルの Dialog インスタンスに対して Reticulum の起動

<!--1. Update the Janus host in `dev.exs`: 
```
dev_janus_host = "hubs.local"
```
1. Update the Janus port in `dev.exs`:
```
config :ret, Ret.JanusLoadStatus, default_janus_host: dev_janus_host, janus_port: 4443
```
3. Add the Dialog meta endpoint to the CSP rules in `add_csp.ex`:

4. Edit the Dialog configuration file *turnserver.conf* and update the PostgreSQL database connection string to use the *coturn* schema from the Reticulum database:
```
   psql-userdb="host=hubs.local dbname=ret_dev user=postgres password=postgres options='-c search_path=coturn' connect_timeout=30"
```-->
1. `dev.exs`内の Janus host を更新します。 
```
dev_janus_host = "hubs.local"
```
2. `dev.exs`内の Janus port を更新します。
```
config :ret, Ret.JanusLoadStatus, default_janus_host: dev_janus_host, janus_port: 4443
```
3. `add_csp.ex` の CSP ルールに Dialog meta endpoint を追加します。 

```
default_janus_csp_rule =
   if default_janus_host,
      do: "wss://#{default_janus_host}:#{janus_port} https://#{default_janus_host}:#{janus_port} https://#{default_janus_host}:#{janus_port}/meta",
      else: ""
```

4. ダイアログの設定ファイル *turnserver.conf* を編集し、PostgreSQL データベースの接続文字列を更新し、Reticulum データベースの *coturn* schema を使用するようにします。
```
   psql-userdb="host=hubs.local dbname=ret_dev user=postgres password=postgres options='-c search_path=coturn' connect_timeout=30"
```
