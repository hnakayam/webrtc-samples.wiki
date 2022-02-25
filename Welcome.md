Welcome to the webrtc-samples wiki!

このサイトは WebRTC Samples

https://webrtc.github.io/samples/

にあるコンテンツを改変し、インターネットに接続していないローカル環境で動かすことのできるサンプルスクリプトとして公開しています。
(元のコンテンツはインターネット上のCSSへの参照やアクセス解析用のコードも含まれており、ローカル環境ではロードエラーになる気持ち悪さがあります)

検証用のWebサーバーとしては node.js + node-static の利用を想定しており、動作は主にWindows 10 PCとChromeブラウザで確認しています。

唯一、adapter.jsに関しては現在インターネットからダウンロードするコードになっていますが、あらかじめその時点でのadapter.jsをダウンロードしておき.htmlの参照パスをローカルにしておけば (自動更新はされないけど)運用可能と思います。

***

## 準備

install node.js then add node static using npm.

https://nodejs.org/en/download/

https://www.npmjs.com/package/node-static

start "static" web service by

static .

or

static -c 0 .

to start local web server.

## サンプル一覧

we have several projects in sub directories.

audio-only : local version of WebRTC official "Audio-only peer connection demo" sample (with graph display).

audio-nograph : local version of WebRTC official "Audio-only peer connection demo" sample, graphs removed.

change-codecs : local version of WebRTC official "Change codecs before the call" sample.

input-output : local version of WebRTC official "Choose camera, microphone and speaker" sample.

static : static web page of basic media stream demo.

photobooth : static web page of simple photobooth demo.

client_old : simple WebRTC peer to peer demo client. (video only)

client : simple WebRTC peer to peer demo client. (audio only)

all sub directory demo can be used with node.js "static" web service. change current directory to each sub directory and start

static -c 0 .

to start web server, then open http://localhost:8080/ by WebRTC enabled Web browser (chrome recommended).

## 補足

最後の2つのデモ ("client" と "client_old") は、WebRTC サンプルからのものではなく、2015年発行の書籍「Learning WebRTC」で公開されていたサンプルを改変したものです。

https://www.packtpub.com/product/learning-webrtc/9781783983667

このデモを使用するには、簡易なシグナリングサーバーが必要です。

start signaling server by

node signaling.js

then open above URL like other demos. You can open 2 browser tabs to access signaling server locally and connect between these 2 tabs. Or you can use 2 separate PCs and 1 signaling server in local net. modify one top line of client/client.js like below.

var connection = new WebSocket('ws://localhost:8888'),

to

var connection = new WebSocket('ws://192.168.5.20:8888'),

or other actual signaling server IP address. login using 2 different user name then specify other side username in text field and press "call" button will connect 2 clients.
