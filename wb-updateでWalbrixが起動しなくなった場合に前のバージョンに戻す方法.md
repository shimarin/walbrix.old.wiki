レスキューモードで起動

起動パーティションを書き込み可能にする
```
mount -o remount,rw /.overlay/boot
```

WalbrixのOSイメージファイル walbrix を walbrix.cur にリネーム
```
cd /.overlay/boot
mv walbrix walbrix.cur
```

旧バージョンのOSイメージファイルを walbrix にリネーム
```
mv walbrix.old walbrix
```

起動パーティションを書き込み不可に戻す
```
mount -o remount,rw /.overlay/boot
```

再起動
```
reboot
```