http://www.omron.co.jp/ese/ups/support/download/soft/sss/sss.html

にて、Simple Shutdown Software 最新Linux 64bit版をダウンロードする(wget使用可)。

zipファイルを unzipし、

/usr/lib/ssd/master/BINARIES_TO_BE_PLACED_HERE

に書かれているバイナリファイルを SimpleSoftwareVer230_Linux_X64/Release/master からその場所に全てコピーし、

```chmod -R +x /usr/lib/ssd/master```

 する。

```/usr/lib/ssd/master/config.sh```

にて初期設定をし、

```service SimpleShutdown start```

でUPS監視サービス起動。

```rc-update add SimpleShutdown```

でサービスが自動起動になる。