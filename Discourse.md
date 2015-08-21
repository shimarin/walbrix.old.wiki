- ダウンロード用コード: fjMDCa
- デフォルトの管理者ID/Password: system/admin

参考記事: [モバイル対応が特徴のモダンなフォーラムプラットフォーム「Discourse 1.0」が登場 | OSDN Magazine](http://osdn.jp/magazine/14/09/03/062600)

## 設定ファイルについて

Walbrix版 discourseの設定ファイルは /home/discourse/default/config/discourse.conf となっている。

hostname= 行にはこのフォーラムを公開するホスト名をセットする。メールに記載されるURLなどに使用されるため正しいホスト名をセットする必要がある。

developer_emails= 行には、問答無用で管理者扱いにしたいメールアドレスをカンマ区切りで記入する。Walbrix版 discourseでは systemアカウントでログインが出来るようになっているが、実運用では systemアカウントでのログインは禁止して管理者のメールアドレスをここに書く方が好ましい。

### メール送信に関する設定

Walbrix版discourseはローカルのpostfixを使ってメールを外に出すように設定されているが、OP25Bの制約を受けている環境(法人向けの固定IPアドレス範囲提供型インターネット接続でない限り通常はそうである)ではこのままだとメールがインターネット側へ飛んでいかない。代わりに gmailの SMTPサーバを使うには下記のように設定する。

```
smtp_address = smtp.gmail.com
smtp_port = 587
smtp_user_name = **有効なgmailアドレス**
smtp_password = **gmailのパスワード**
```

Discourseはメール経由でユーザー登録を受け付けるため、この設定は必須である。

### 設定の反映

discourse.confを更新したら

```
/etc/init.d/discourse restart
```

としてサービスを再起動するか、仮想マシンをまるごと再起動する。

## 旧バージョンからのデータ移行

古いDiscourse仮想マシンから新しい Discourse仮想マシンへデータを移行するには、データベース(PostgreSQL,データベース名 discourse)と public/uploads ディレクトリと設定ファイルをコピーしてDBのバージョンアップコマンド(bundle rake db:migrate RAILS_ENV=production)を実行する。

### 作業例

旧バージョンの仮想マシンにて (/home/discourse/default は /var/www/localhost/htdocsの場合もあり)
```
pg_dump -U discourse discourse > discourse.sql
cd /home/discourse/default
tar zcf ~/discourse.tar.gz public/uploads config/discourse.conf
```

discourse.sql と discourse.tar.gz を新バージョンの仮想マシンの /tmp にコピー

新バージョンの仮想マシンにて
```
service discourse stop
dropdb discourse
createdb createdb discourse -E utf-8 -T template0 -O discourse -U postgres
psql -U discourse discourse -f /tmp/discourse.sql

su - discourse
cd ~/default
tar zxf /tmp/discourse.tar.gz
bundle exec rake db:migrate RAILS_ENV=production
exit

service discourse start
```
