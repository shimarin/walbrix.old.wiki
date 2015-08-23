### PAM認証(システムのログイン名とパスワードでの認証)

gateoneの仮想マシンにrootでログインして

```
useradd -m myuser
passwd myuser
```

でユーザー名とパスワードをシステムセットし、/etc/gateone/conf.d/20authentication.conf で "auth" を "pam" に書き換え、 service gateone restartで GateOneを再起動する。

### Google認証
