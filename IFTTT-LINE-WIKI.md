# IFTTT-LINE(IFTTT2LINE)とは

![Title](https://raw.githubusercontent.com/wiki/MypaceEngine/ifttt-line/image/title.png)

IFTTTはあなたのスマートフォンのLINEとIFTTTをつなぎます。IFTTTのたくさんのChannelとつながることにより、LINE使い勝手が広がります。
IFTTT-LINEはIFTTTとの接続にIFTTT Makerを使用しています。

#LINEからIFTTTへ送信
IFTTTの受信内容に関しては　[IFTTT Maker Receive a web request](https://ifttt.com/channels/maker/triggers/1636368624-receive-a-web-request)をご参照ください。

| 種別 | MakerのEvent Name | リクエスト情報 |
|------|:-----------------:|:-------------|
| Text Message |  LINE-TEXT | Value1:送信者名 <br> Value2:LINEでの入力時の時刻 <br> Value3:メッセージ |
| Image Message | LINE-IMAGE | Value1:送信者名 <br> Value2:LINEでの入力時の時刻 <br> Value3:画像ファイルのURL <br> Google App Engineで24時間保持されます。|
| Video Message |  LINE-Video | Value1:送信者名 <br> Value2:LINEでの入力時の時刻 <br> Value3:動画ファイルのURL <br> Google App Engineで24時間保持されます。|
| Audio Message |  LINE-Video | Value1:送信者名 <br> Value2:LINEでの入力時の時刻 <br> Value3:音声ファイルのURL <br> Google App Engineで24時間保持されます。|
| Location Message |  LINE-Video | Value1:送信者名 <br> Value2:LINEでの入力時の時刻 <br> Value3:Google MapのURL <br>例：https://maps.google.com/?z=18&q=37.78308,-122.417236667 |
| Sticker Message |  LINE-Video | Value1:送信者名 <br> Value2:LINEでの入力時の時刻 <br> Value3:Google MapのURL <br>例：https://sdl-stickershop.line.naver.jp/products/0/0/100/4/android/stickers/265.png |

#IFTTTからLINEへ送信
LINEへの送信の内容に関しては　[IFTTT Maker Make a web request](https://ifttt.com/channels/maker/actions/1600703425-make-a-web-request)をご参照ください。

| 種別 | URL | Method | Content-Type | Body |
|------|:-----------------|:-------------|:-------------|:-------------|
| Text Message | https://ifttt-line.appspot.com/ifttt2line-text | POST | application/json | {"to":"{{YourMID}}","text":"<<<{{BodyPlain}}>>>"} <BR> {{YourMID}}:あなたのLINEのMID<BR>{{BodyPlain}}:テキストメッセージ |
| Text Message | https://ifttt-line.appspot.com/ifttt2line-text | POST| text/plain | {{YourMID}}<BR>{{BodyPlain}}<BR> {{YourMID}}:あなたのLINEのMID<BR>{{BodyPlain}}:テキストメッセージ<BR>文字に”や'が含まれている場合はこの書式をお使いください。 |
| Image Message | https://ifttt-line.appspot.com/ifttt2line-image | POST | application/json | {"to":"{{YourMID}}","originalContentUrl":"{{PhotoUrl}}","previewImageUrl":"{{PhotoPreviewUrl}}"} <BR> {{YourMID}}:あなたのLINEのMID<BR>{{PhotoUrl}}:画像のURL <BR>{{PhotoPreviewUrl}}:サムネイル画像のURL(Option)<BR>サムネイル画像のURLを指定しなかった場合は自動的に生成します。|
| Video Message | https://ifttt-line.appspot.com/ifttt2line-video | POST | application/json | {"to":{{YourMID}}","originalContentUrl":"{{VideoUrl}}","previewImageUrl":"{{PreviewUrl}}"} <BR> {{YourMID}}:あなたのLINEのMID<BR>{{VideoUrl}}:動画のURL<BR>{{PreviewUrl}}:サムネイル画像のURL(Option)<BR>サムネイルを指定しなかった場合は、下記になります。<BR>![](https://ifttt-line.appspot.com/images/preview_image.jpg)|



