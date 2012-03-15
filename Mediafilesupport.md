**メディアファイルのサポート**

アノテーションの一種として扱う。<BR>

`
[
{"region":{"height":0.249,"width":0.466,"x":0.022,"y":0.757},
"action":{"target":"http://hoge.com/book/sample.mp4","protocol":"progressive",
"useDRM":false,"action":"Movie","provider":"custom"}}
]
`


region  位置情報 <BR>
height 　範囲の大きさ高さ 0-1 <BR>
width  　範囲の大きさ幅　0-1 <BR>
x  xポジション0-1 <BR>
y  yポジション0-1 <BR>

action　実行する動き <BR>
target リンク先や、映像のURL <BR>
protocol 通信方法 <BR>
useDRM DRMを使うか <BR>
action 実行タイプ<BR>
provider 配信タイプ<BR>

対応している動画 mp4<BR>

モバイル向け動画の参考<BR>
[http://goo.gl/lB3hF](http://goo.gl/lB3hF)
