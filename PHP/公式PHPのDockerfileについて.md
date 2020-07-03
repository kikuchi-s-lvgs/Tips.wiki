# [PHP]公式のDockerコンテナにphp-redisをインストールする

## はじめに

php公式のDockerコンテナにphp-redisを入れようと思ったのですが、`apt-get install`でもダメ、`docker-php-ext-install`でもダメで、しばらくハマったのでやり方を書き残しておきます。

## 結論

先に結論です。

```dockerfile
RUN pecl install redis-5.1.1 \
    && docker-php-ext-enable redis
```

## php公式コンテナについて

https://hub.docker.com/_/php

いくつか種類がありますが、大きく分けて2つに分けられます。

- php-cli→cliのみ使用可能。サーバーで動かすことを目的とする人はこれじゃないです。
- php-fpm→サーバー上で動かす事が多いので基本はこっちを選ぶことになります。nginxのようなサーバーで動かせるようにCGIが含まれています。

## 拡張モジュールのインストール

### PHP拡張モジュール

PHPで作られている拡張モジュールの場合は、`docker-php-ext-installというコマンドがすでに用意されているのでこれでインストールできます。

コンテナの中は、初期だと拡張モジュールが圧縮されて以下のパスに配置されています。

ファイルパス→`/usr/src/php.tar.xz`

`docker-php-source extract`を実行すると、圧縮ファイルが解凍されます。

解凍後のフォルダパス→`/usr/src/php/ext/<モジュール名>`

以下のモジュールはデフォルトで圧縮されているので、ここにあるものであれば``docker-php-ext-install`でインストールできます。

※何がデフォルトで置かれているかはバージョンによって異なっていて[こちら](https://github.com/mlocati/docker-php-extension-installer)で確認できます。

```
bcmath      curl     exif          gd       imap       libxml    odbc     pdo           pdo_odbc    posix       session    soap     standard  tokenizer  xmlwriter　bz2         date     ext_skel.php  gettext  interbase  mbstring  opcache  pdo_dblib     pdo_pgsql   pspell      shmop      sockets  sysvmsg   wddx       xsl　calendar    dba      fileinfo      gmp      intl       mysqli    openssl  pdo_firebird  pdo_sqlite  readline    simplexml  sodium   sysvsem   xml        zend_test　com_dotnet  dom      filter        hash     json       mysqlnd   pcntl    pdo_mysql     pgsql       recode      skeleton   spl      sysvshm   xmlreader  zip　ctype       enchant  ftp           iconv    ldap       oci8      pcre     pdo_oci       phar        reflection  snmp       sqlite3  tidy      xmlrpc     zlib
```

ここにないPHP拡張モジュールをインストールしたい場合は、`docker-php-source extract`で解凍したフォルダ(`/usr/src/php/ext/`)に対して`git clone`や`curl`などでソースファイルを配置してあげる必要があります。その上で、`docker-php-ext-install`を実行すればインストールできます。

#### 注意点

フォルダを解凍した際は、同じRUNの中で`docker-php-source delete`をして解凍ファイルを削除しておきましょう。せっかく圧縮してイメージが小さくなっているのに無駄になってしまいます。

```dockerfile
FROM php:7.4-cli
RUN docker-php-source extract \
    # do important things \
    && docker-php-source delete
```



### C製の拡張モジュール

php-redisもCで書かれているのでこちらの部類に入ります。Cで書かれたモジュールをインストールするときは基本的にPECLを使用します。

PECLでインストールするRedis→https://pecl.php.net/package/redis

今回のphp-redisのようにPECLでインストールする必要があるモジュールをインストールするときは、`pecl install <モジュール名>`でOKです。

#### 注意点

ただし、peclインストールしたあとに`docker-php-ext-enable モジュール名`を実行しないと有効にならないので注意してください。


## まとめ

インストールしたいモジュールが、

- PHP製で公式コンテナにデフォルトで入っている
  - `docker-php-ext-install`
- PHP製だが、デフォルトで入っていない
  - `docker-php-source extract`
  - `git clone`や`curl`でソースをダウンロード
  - `/usr/src/php/ext/`に配置
  - `docker-php-source delete`
- C製
  - `pecl install`
  - `docker-php-ext-enable`

### 参考

https://hub.docker.com/_/php

http://dqn.sakusakutto.jp/2015/07/php_extension_pecl_phpize.html