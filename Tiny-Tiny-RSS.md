- ダウンロード用コード: tfuzM9
- デフォルトのユーザー名・パスワードは admin/password

## 移行方法

古いバージョンの tt-rss仮想アプライアンスから新しいバージョンの tt-rss仮想アプライアンスへデータを移行する方法

移行元で

```
mysqldump tt-rss > tt-rss.sql
```

を実行し、tt-rss.sql を新しい仮想マシンに何とかしてコピー

移行先で

```
mysql -u tt-rss tt-rss < tt-rss.sql
```

としてデータベースをリストアし、ブラウザで tt-rssにログインするとアップグレード処理が行われる。