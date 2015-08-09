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

rootでsshログインし、hubotユーザーにsu -し、適当なbotのディレクトリを作成しそこに移動

```
su - hubot
mkdir myhubot
cd myhubot
```

yo hubot コマンドで hubotを生成、そのさい Bot Adapter: の質問には slack と答える（他は適当で良い）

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

### trello

node-trello を npm install済みなので多分 Trello = require("node-trello") して使えるのではないかと（未テスト）