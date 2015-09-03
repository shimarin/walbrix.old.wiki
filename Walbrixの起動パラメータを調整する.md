Walbrixはユーザーがなるべく設定ファイルに触らなくても良いように気配りして作られていますが、OS起動時のパラメータを調整するには手動で設定ファイルを書き換える必要があります。

起動時にブートローダーから読み込まれる設定ファイルは /.overlay/boot/boot/grub/walbrix.cfg です。
/.overlay/boot パーティションは通常読み込み専用でマウントされていますので、中のファイルを書き換えるにはまず書き込み可能に切り替える必要があります。

```
mount -o remount,rw /.overlay/boot
```

walbrix.cfgは grub(ブートローダー)によって読み込まれるので、grubが理解できる書式で書く必要があります。下記のように、一行にひとつの"set 変数名=値"が書かれます。

```
set WALBRIX_BOOT=UUID=XXXX-YYYY
```

この WALBRIX_BOOTは起動パーティションを特定するための値なので、（自分が何をしているかよくわかっているのでない限り）この行は決して書き換えないでください。書き換えると Walbrixはもうレスキューモードすら起動できなくなります。

### 変数

#### WALBRIX_DOM0_MEM

イニシャルドメイン (dom0) に割り当てるメモリ容量です。デフォルトは WALBRIX_DOM0_MEM=512M です。少ないのでdom0でバックアップなど重い処理をするなら増やしてください

#### WALBRIX_GRUB_DEFAULT

起動時に表示される選択肢のどれをデフォルトにするか指定できます。デフォルトは WALBRIX_GRUB_DEFAULT=0 で、つまり最初の選択肢がデフォルトです。

#### WALBRIX_GRUB_TIMEOUT

起動時のメニューがタイムアウトするまでの秒数です。デフォルトは 3だったり5だったりです。

### 後片付け

用事が済んだら /.overlay/boot を読み込み専用に戻しておいてください。（この操作を忘れると、せっかく変更した内容が失われてしまうかもしれません）

```
mount -o remount,ro /.overlay/boot
```

### 注意事項

/.overlay/boot/boot/grub/walbrix.cfg の内容は EFI版 Xenを起動するときには効きません。WALBRIX_GRUB_DEFAULTで EFI版のXenをデフォルトにすることだけは出来ますが、その後の動作に関わる変数（例えばWALBRIX_DOM0_MEM）は無視されます。これは、EFI版 Xenの起動パラメータを grubから与えることは出来ないためです。EFI版 Xenで起動する時の各種パラメータを調整したい場合は /.overlay/boot/EFI/Walbrix/xen.cfg を変更してください。