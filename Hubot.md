ダウンロード用コード: MSRJ2F

Webブラウザでアクセスすると、デフォルトの hubotが接続されたチャットサービスに参加できる。
接続に使用する nickname と channel はデフォルトのままで良い。

```
hubot ping
hubot time
hubot translate 翻訳したい文章
```

などとして話しかけることで反応を確認することができる。

## hubotのカスタマイズ

デフォルトの hubotをカスタマイズすることで、外部のチャットサービスを利用しなくてもボットの実装をテストすることができる。
但しデフォルトの hubotは 内部チャットサービス(IRC)向けに生成されているので、SlackなどIRC以外のチャットサービスに接続させるにはデフォルトの hubotをカスタマイズするのではなく別のhubotを新規に作成（後述）する必要がある。

hubotをカスタマイズするにはまず rootでsshログインし、su - hubot でユーザーをスイッチする。

### 変数の追加

追加したい機能のために必要な変数を/etc/conf.d/hubot に挿入する。例えば変数 HUBOT_XXXX_YYYY を 0123456789abcdef に設定するのであれば

```
export HUBOT_XXXX_YYYY=0123456789abcdef
```

のような行を /etc/conf.d/hubot に挿入する。

### スクリプトの設置

デフォルトの hubot は default サブディレクトリに作成されているので、追加のスクリプトは  default/scripts ディレクトリに設置する。

### hubotの再起動

設定やスクリプトの追加・変更を行ったら、hubotを再起動する。exitで一旦 rootユーザーに戻り、

```
service hubot restart
```

で hubotを再起動する。再起動に成功すれば、チャットサービス上でhubotが一度切断され再度接続される様子が確認できる。問題がある場合はログファイル /var/log/hubot/hubot.log を確認する。

### カスタマイズ例: Trello連携

http://qiita.com/musclemikiya/items/38586a08df799f6069bf

のようにして Trelloと連携するには、/etc/conf.d/hubot に

```
export HUBOT_TRELLO_TOKEN=cafebabedeadbeefcafebabedeadbeefcafebabedeadbeef
export HUBOT_TRELLO_KEY=cafebabedeadbeefcafebabedeadbeef
export HUBOT_TRELLO_TODO=cafebabedeadbeefcafebabedeadbeef
```

を挿入したうえで trello.coffee を default/scripts/ に設置し、service trello restartする。なお node-trelloモジュールはシステムに既にインストール済みのため、改めてnpm installする必要はない

## hubotの新規追加

デフォルトで存在しているhubotの他に、新しく別のhubotを作成することもできる。ここでは、チャットサービスとしてSlackを使用する新しい hubotを作成する例を示す。

```
su - hubot
mkdir myhubot
cd myhubot
```

yo hubot コマンドで hubotを生成する。そのさい Bot Adapter: の質問には slack と答える（他は適当で良い）

```
yo hubot
```

環境変数 HUBOT_SLACK_TOKEN に、slackから発行されたhubot用のキー(slackへの接続情報はこのキーに関連付けられている)を設定

```
export HUBOT_SLACK_TOKEN=xxxx-1234567890-yyyyyyyyyyyyyyyyyyyyyyyy
```

botを起動 (停止は Ctrl+C)

```
./bin/hubot --adapter slack
```

slackのチャンネルにhubotを引っ張りこみ、myhubot ping と話しかけると PONG と返答がかえる

### Slack側でhubot連携を有効にしてキーを生成する方法

チャンネルの + Add a service integration をクリックして、たくさんある連携可能サービスの中から hubotを選択して有効にする。するとhubot用のキー(API Token)が発行される。

### 新規作成したhubotの自動起動化

rootで作業を行う。

新しいhubotの名前をmyhubot、ディレクトリを /home/hubot/myhubot とした場合、

```
ln -s hubot /etc/init.d/myhubot
rc-update add myhubot
```
として myhubotを自動起動サービス化する。また、

```
cp -a /etc/conf.d/hubot /etc/conf.d/myhubot
```

としてサービスの起動設定ファイルを複製し、

- 必要な変数の挿入(外部サービスのキーなど)
- HUBOT_DIRの書き換え (例:"/home/hubot/default" → "/home/hubot/myhubot")
- HUBOT_OPTSの書き換え (例:"-a irc" → "-a slack")

を行う。

自動起動設定を行っただけではサービスは起動されないので、すぐに起動するには service myhubot startとして手動で起動するか、システム自体を再起動すること。

## うまくいかない場合

/var/log/hubot 以下にエラーログが出ている可能性がある
