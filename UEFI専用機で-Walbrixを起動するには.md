BIOSを持たずUEFIにしか対応しないコンピュータでは、そのままでは Walbrixを起動出来ない場合があります。
具体的には、インストールまでは普通にできるものの起動直後に画面が真っ暗になり何も表示されない現象です。そういう場合は起動時のメニューで

```
Walbrix X.Y.Z(EFI Xen)
```

を選択することで UEFI専用版の Xenを使って Walbrixを起動してください。

### 関連情報

http://wiki.xenproject.org/wiki/Xen_EFI