光学ドライブの代わりにUSBメモリなど(1GB以上)を使用して Walbrixのインストールをするには下記のスクリプトを使用してUSBメモリにインストーラを書き込み、それを用いてコンピュータを起動する。

https://raw.githubusercontent.com/wbrxcorp/walbrix/master/wbui/src/cli2/create_install_disk.py

短縮版: https://goo.gl/GR75Ry

Python 2.7を利用できる適当な Linux環境(Walbrixでももちろん構わない)にて root権限で上記 Pythonスクリプトを実行すると、指定のUSBメモリに Walbrixのインストーラを書き込むことが出来る（USBメモリの内容は全て失われるので、誤ってUSBメモリ以外のディスクを指定してしまわないよう注意）

いくつかの外部プログラムに依存しており、足りない場合はスクリプトの実行時に警告が出る(Walbrixであれば足りている)。