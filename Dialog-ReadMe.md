このドキュメントは原作 [Dialog README](https://github.com/mozilla/dialog/blob/master/README.md) を翻訳したものです。  
This document is a translation of the original [Dialog README](https://github.com/mozilla/dialog/blob/master/README.md). Please refer to the original for the latest information.

# dialog
<!--Mediasoup based WebRTC SFU for Mozilla Hubs.-->
Mozilla Hubs のための Mediasoup ベースのWebRTC SFU

## Development
<!-- 1. Clone repo -->
1. リポジトリをクローンします。

<!-- 2. In root project folder, `npm ci` (this may take a while). -->
2. プロジェクトのルートフォルダで、`npm ci` を実行します。(時間がかかるかもしれません。)

<!--3. Create a folder in the root project folder called `certs` if needed (see steps 4 & 5).-->
3. 必要に応じて、プロジェクトのルートフォルダ内に「certs」という名前のフォルダを作成します。  
（ステップ4,5を参照してください。）

<!-- 4. Add the ssl cert and key to the `certs` folder as `fullchain.pem` and `privkey.pem`, or set the path to these in your shell via `HTTPS_CERT_FULLCHAIN` and `HTTPS_CERT_PRIVKEY` respectively. You can provide these certs yourself or use the ones available in https://github.com/mozilla/reticulum/tree/master/priv (`dev-ssl.cert` and `dev-ssl.key`). -->
4. ssl cert と key を `certs` フォルダに `fullchain.pem` と `privkey.pem` というファイル名で追加するか、シェルでそれぞれ `HTTPS_CERT_FULLCHAIN` と `HTTPS_CERT_PRIVKEY` を使ってこれらのパスを設定します。これらの証明書は自分で用意することもできますし、https://github.com/mozilla/reticulum/tree/master/priv (`dev-ssl.cert` と `dev-ssl.key`)で利用可能なものを使用することもできます。

<!-- 5. Add the reticulum permissions public key to the `certs` folder as `perms.pub.pem`, or set the path to the file in your shell via `AUTH_KEY`. -->

  <!-- * If using one of the public keys from hubs-ops (located in https://github.com/mozilla/hubs-ops/tree/master/ansible/roles/janus/files), you will need to convert it to standard pem format.    
    * e.g. for use with dev.reticulum.io:  `openssl rsa -in perms.pub.der.dev -inform DER -RSAPublicKey_in -out perms.pub.pem` -->
5. Reticulum permissions の公開鍵を `certs` フォルダに `perms.pub.pem` として追加するか、シェルの `AUTH_KEY` でファイルのパスを設定します。

* hubs-ops (https://github.com/mozilla/hubs-ops/tree/master/ansible/roles/janus/files にある) の公開鍵の1つを使用する場合は、それを標準のpemフォーマットに変換する必要があります。   
    * 例：dev.reticulum.io で使用する場合： `openssl rsa -in perms.pub.der.dev -inform DER -RSAPublicKey_in -out perms.pub.pem`

<!-- 6. Start dialog with `MEDIASOUP_LISTEN_IP=XXX.XXX.XXX.XXX MEDIASOUP_ANNOUNCED_IP=XXX.XXX.XXX.XXX npm start` where `XXX.XXX.XXX.XXX` is the local IP address of the machine running the server. (In the case of a VM, this should be the internal IP address of the VM).
  * If you choose to set the paths for `HTTPS_CERT_FULLCHAIN`, `HTTPS_CERT_PRIVKEY` and/or `AUTH_KEY` you may also define them inline here as well. e.g.  -->
6. `MEDIASOUP_LISTEN_IP=XXX.XXX.XXX.XXX.XXX MEDIASOUP_ANNOUNCED_IP=XXX.XXX.XXX.XXX npm start` を実行します。この`XXX.XXX.XXX.XXX.XXX` は、サーバーを起動しているマシンのローカルIPアドレスです。(VMの場合は、VMの内部IPアドレスになります。）
  * `HTTPS_CERT_FULLCHAIN`, `HTTPS_CERT_PRIVKEY`, `AUTH_KEY` のパスを設定する場合は、ここでインラインで定義することもできます。
  ```
  HTTPS_CERT_FULLCHAIN=/path/to/cert.file HTTPS_CERT_PRIVKEY=/path/to/key.file AUTH_KEY=/path/to/auth.key MEDIASOUP_LISTEN_IP=XXX.XXX.XXX.XXX MEDIASOUP_ANNOUNCED_IP=XXX.XXX.XXX.XXX npm start
  ```
   
<!-- 7. Navigate to https://localhost:4443/ in your browser, and accept the self-signed cert. -->
7. ブラウザで https://localhost:4443/ にアクセスして、自己署名証明書を受け入れます。

<!-- 8. You may now point Hubs/Reticulum to use `localhost:4443` as the WebRTC host/port.` -->
8. これで Hubs/Reticulum が WebRTC のホスト/ポートとして `localhost:4443` を使うように設定できます。

<!-- See `config.js` for all available configuration options. -->
すべての利用可能な設定オプションについては、`config.js`を参照してください。