以下は全てEFIシステムパーティション(ESP)ないしはISO9660ファイルシステム上に存在する。

- walbrix  ([squashfs](https://ja.wikipedia.org/wiki/SquashFS)イメージファイル。xzはメモリを多く消費しそうなのでgz)
    - [background.png](https://github.com/wbrxcorp/walbrix/blob/master/files/walbrix/background.png) (ブートメニューの背景画像)
    - [grub.cfg](https://github.com/wbrxcorp/walbrix/blob/master/files/walbrix/grub.cfg)  (ブートメニューのメイン定義ファイル)
    - grubvars.cfg (WALBRIX_VERSION,WALBRIX_BUILD_IDなど、このイメージに関する各種メタデータ)
    - [install.cfg](https://github.com/wbrxcorp/walbrix/blob/master/files/walbrix/install.cfg) (インストーラのためのブートメニュー定義ファイル)
    - x86_64|i686/ (各アーキテクチャのOSイメージ本体)
        - boot/
            - kernel
            - initramfs (cpio.xz)
                - [init](https://github.com/wbrxcorp/walbrix/blob/master/files/walbrix/init) (Walbrixに特化されたinitスクリプト)
                - [init.gentoo](https://gitweb.gentoo.org/proj/genkernel.git/tree/defaults/linuxrc) (オリジナルのinitスクリプト) 
            - memtest86plus/memtest (i686のみ。[memtest86+](http://www.memtest.org/))
        - bin/ dev/ etc/ home/ lib32/ lib64/ mnt/ proc/ root/ run/ sbin/ sys/ tmp/ usr/ var/
    - wbui/ (ブートスプラッシュとUIのためのオーバーレイ)
        - [etc/splash/wb](https://github.com/wbrxcorp/walbrix/tree/master/files/splash) （スプラッシュ画面のリソース）
        - [usr/sbin/wb](https://github.com/wbrxcorp/walbrix/blob/master/files/walbrix/wb)
        - [usr/share/wbui/](https://github.com/wbrxcorp/walbrix/tree/master/wbui/src)
    - locale/ (ロケールごとのオーバーレイ)
- boot/
    - boot.img (CDのみ。BIOSでCDブートするのに必要な El Toritoイメージ。grub2-mkimageで生成)
    - [efiboot.img](https://wiki.freebsd.org/UEFI#CD.2FDVD_Boot_under_UEFI) (CDのみ。UEFIでCDブートするのに必要なFATのイメージファイル)
    - grub/
        - grub.cfg ([CDブートの場合](https://github.com/wbrxcorp/walbrix/blob/master/files/iso9660/grub.cfg)を除き、squashfsの中の grub.cfg又はinstall.cfgにまるごと制御を移すだけのスタブ)
        - walbrix.cfg (Xenや Linuxの起動パラメータに影響を与える各種変数。インストール時に生成）
        - fonts/unicode.pf2 (メニュー表示に使用されるフォント)
- EFI/
    - Boot/
        - bootx64.efi (EFI版 grub。grub2-mkimageで生成)
    - Walbrix/
        - [xen.efi](http://wiki.xenproject.org/wiki/Xen_EFI) (EFI版Xen本体。UEFI専用機ではBIOS用のXenを起動できないためこちらを使用)
        - xen.cfg (EFI版Xenの起動設定ファイル。grubから値を引き回せないためこちらにはこちらで必要な設定を書いておく必要がある)
        - kernel (squashfs内の /x86_64/boot/kernelと同一。UEFI版Xenを起動する際にはgrubの機能を使えず、squashfs内のファイルを読めないため同じものをここに配置)
        - initramfs (同上)

(以下、インストールCDのみ)

- kernel.32 (CDからのインストーラ起動のために使用されるカーネル)
- install.32 (CD起動用にカスタマイズされたインストーラを固めた initramfs)
- wbui (install.32と一緒に読み込まれる initramfs)