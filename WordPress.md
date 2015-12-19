WordPressは、最初にセットアップした時のURLがデータベースに記録され、以降のサイト表示にはそれが使われ続けるため、URLのホスト名部分が変わる（仮想マシン名の変更や、LAN内・LAN外からのアクセスでそれぞれホスト名が異なる場合など）と正常に表示できなくなります。

そのような場合は、WordPressの仮想マシンにログインしてデータベースを直接書き換えて下さい。

MySQLへの接続

```mysql wordpress```

データの書き換え

```
update wp_options set option_value='/' where option_name in ('siteurl','home');
```

```
Query OK, 2 rows affected (0.01 sec)
Rows matched: 2  Changed: 2  Warnings: 0
```

というメッセージが出たら書き換えできています。

データベースからの切断

```
exit
```

上記が完了したら、ブラウザでアクセスして表示を確認してください。