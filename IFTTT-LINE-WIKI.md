# IFTTT-LINE(IFTTT2LINE)とは

![Title](https://raw.githubusercontent.com/wiki/MypaceEngine/ifttt-line/image/title.png)

IFTTTはあなたのスマートフォンのLINEとIFTTTをつなぎます。IFTTTのたくさんのChannelとつながることにより、LINE使い勝手が広がります。
IFTTT-LINEはIFTTTとの接続に[IFTTT Maker](https://ifttt.com/channels/maker)および[LINE BOT API](https://developers.line.me/bot-api/api-reference#sending_message)を使用しています。

#使用開始方法
1. LINEで友達追加でQRコードの読み込みを行って、IFTTT2LINEを友達に追加してください。
![Code](https://raw.githubusercontent.com/wiki/MypaceEngine/ifttt-line/image/line_code.png)
1. IFTTTにログインし、[IFTTT Maker](https://ifttt.com/channels/maker)のKeyを取得してください。
1. LINE上で　ifttt:reg:<YourKey> とメッセージを送信してください。<YourKey>はあなたのIFTTT MakerのKeyです。

<a href="https://ifttt.com/view_embed_recipe/413790-ifttt2line-test" target = "_blank" class="embed_recipe embed_recipe-l_15" id= "embed_recipe-413790"><img src= 'https://ifttt.com/recipe_embed_img/413790' alt="IFTTT Recipe: IFTTT2LINE-TEST connects maker to maker" width="370px" style="max-width:100%"/></a><script async type="text/javascript" src= "//ifttt.com/assets/embed_recipe.js"></script>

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

| 種別 | URL | Method | Content-Type | Body | JSONの説明 |
|------|:-----------------|:-------------|:-------------|:----------------------------------------------|:-------------|
| Text Message | https://ifttt-line.appspot.com/ifttt2line-text | POST | application/json | {"to":"{{YourMID}}",<BR>"text":"<<<{{BodyPlain}}>>>"}  |  {{YourMID}}:あなたのLINEのMID<BR>{{BodyPlain}}:テキストメッセージ |
| Text Message<BR>文字列に”や'が含まれている場合は<BR>この書式をお使いください。 | https://ifttt-line.appspot.com/ifttt2line-text | POST| text/plain | {{YourMID}}<BR>{{BodyPlain}} |  {{YourMID}}:あなたのLINEのMID<BR>{{BodyPlain}}:テキストメッセージ |
| Image Message | https://ifttt-line.appspot.com/ifttt2line-image | POST | application/json | {"to":"{{YourMID}}",<BR>"originalContentUrl":"{{PhotoUrl}}",<BR>"previewImageUrl":"{{PhotoPreviewUrl}}"}  |  {{YourMID}}:あなたのLINEのMID<BR>{{PhotoUrl}}:画像のURL <BR>{{PhotoPreviewUrl}}:サムネイル画像のURL(Option)<BR>サムネイル画像のURLを指定しなかった場合は自動的に生成します。|
| Video Message | https://ifttt-line.appspot.com/ifttt2line-video | POST | application/json | {"to":{{YourMID}}",<BR>"originalContentUrl":"{{VideoUrl}}",<BR>"previewImageUrl":"{{PreviewUrl}}"}  |  {{YourMID}}:あなたのLINEのMID<BR>{{VideoUrl}}:動画のURL<BR>{{PreviewUrl}}:サムネイル画像のURL(Option)<BR>サムネイルを指定しなかった場合は、下記になります。<BR>![](https://raw.githubusercontent.com/wiki/MypaceEngine/ifttt-line/image/preview_image.jpg)|
| Audio Message | https://ifttt-line.appspot.com/ifttt2line-audio | POST | application/json | {"to":"{{YourMID}}",<BR>"originalContentUrl":"{{FileUrl}}",<BR>"AUDLEN":"{{length}}"}  |  {{YourMID}}:あなたのLINEのMID<BR>{{FileUrl}}:音声ファイルのURL<BR>{{length}}:音声ファイルのミリ秒数(Option)<BR>指定しないと180000(3分)とLINEで表示されます。 |
| Location Message | https://ifttt-line.appspot.com/ifttt2line-location | POST | application/json | {"to":"{{YourMID}}",<BR>"title":"{{title}}",<BR>"LocationMapUrl":"{{LocationMapUrl}}"}  | {{YourMID}}:あなたのLINEのMID<BR>{{title}}:位置名称<BR>{{LocationMapUrl}}:GoogleMapのURL<BR>例:https://maps.google.com/?center=37.78308,-122.417236667<BR>例:https://maps.google.com/?ll=37.78308,-122.417236667<BR>例:https://maps.google.com/?q=37.78308,-122.417236667<BR>例:https://maps.google.com/maps/search/37.78308,-122.417236667 |
| Location Message | https://ifttt-line.appspot.com/ifttt2line-location | POST | application/json |  {"to":"{{YourMID}}",<BR>"title":"{{title}}",<BR>"latitude":"{{latitude}}",<BR>"longitude":"{{longitude}}"}  |  {{YourMID}}:あなたのLINEのMID<BR>{{title}}:位置名称<BR>{{latitude}}:緯度<BR>{{longitude}}:経度 |
| Sticker Message | https://ifttt-line.appspot.com/ifttt2line-sticker | POST | application/json | {"to":"{{YourMID}}",<BR>"ContentUrl":"{{contentUrl}}"}  |  {{YourMID}}:あなたのLINEのMID<BR>{{contentUrl}}:LINE STOREのスタンプのURL<BR>例：https://sdl-stickershop.line.naver.jp/products/0/0/100/4/android/stickers/265.png |
| Sticker Message | https://ifttt-line.appspot.com/ifttt2line-sticker | POST | application/json | {"to":"{{YourMID}}",<BR>"STKVER":"{{STKVER}}",<BR>"STKPKGID":"{{STKPKGID}}",<BR>"STKID":"{{STKID}}"}  |  {{YourMID}}:あなたのLINEのMID<BR>{{STKVER}}:Stickerのヴァージョン,{{STKPKGID}}:StickerのパッケージID<BR>{{STKID}}:StickerのID|



