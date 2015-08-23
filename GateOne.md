ダウンロード用コード: AiV9Ar

参考記事: [Webブラウザ上で動作するターミナルエミュレータ「Gate One 1.1」リリース | OSDN Magazine](http://osdn.jp/magazine/12/11/07/0857206)

GateOneへインターネットからアクセス可能にする場合、必ず下記のいずれかの認証方法でアクセス制限を設けること。

### PAM認証

システムのログイン名とパスワードで GateOneへのアクセスを制限する方式。設定が最も簡単。

gateoneの仮想マシンにrootでログインして

```
useradd -m myuser
passwd myuser
```

でシステムユーザーの作成とパスワードのセットを行い、/etc/gateone/conf.d/20authentication.conf 内の "auth" プロパティを "pam" に書き換え、 service gateone restartで GateOneを再起動する。

### Google認証

[Googleデベロッパーコンソール](https://console.developers.google.com) でアプリ登録(Web Application) を行い、クライアントID と クライアントシークレットを取得する。

アプリの承認済みの JavaScript 生成元として GateOneのURLを、承認済みのリダイレクトURIとして GateOneのURLに /auth を追加したものを登録する。

/etc/gateone/conf.d/20authentication.conf の "gateone" オブジェクトにて "auth" プロパティを "google" にセットしたうえで、下記のように "google_oauth" プロパティを追加

```
"google_oauth": {"key": "クライアントID", "secret": "クライアントシークレット"}
```

上記までで Google認証による GateOneへのアクセス制限を行うことができるが、このままではGoogleのIDを持っている者全てのアクセスを許してしまうため /etc/gateone/conf.d/50terminal.conf にも変更を行う。

```
"*":{
    ...
    "allow": false
},
"user.upn=(test@gmail.com|example@gmail.com)": {"terminal": { "commands":{}, "allow": true } }
```

この設定を行うと、user.upn=で指定されたGoogleアカウント以外のアクセスに対して一切のアプリケーションが表示されなくなる。

必要な設定ファイルの書き換えを行ったら service gateone restart で反映させる。jsonファイルにエラーがあると gateoneは起動しないので、そのような疑いのある場合はコマンドラインから直接 gateone を起動してみるとエラーが表示される。