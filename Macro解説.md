# Macroとは
テキストファイルに専用言語を書くと、Displayに書いた内容が映し出されます。
# Macro作成方法
プラグインを自鯖で動かしている場合は、/plugins/Man10Display/macro/に<macro名>.txtという名前のファイルを作成しましょう
# Macroの書き方
テキストベースで書きやすいです
複数パラメーターを使用する際は、,で区切れます(x=0,y=0など)
## text
`text "内容" "パラメーター"
### pos
`pos=<位置>`で、テキストを出す位置を変えられます
↓posで指定できる位置一覧
`topLeft`
`topCenter`
`topRight`
`bottomLeft`
`bottomRight`
`bottomRight`
`bottom`
`center`
`left`
`right`
### x
`x=<x座標>`で、テキストのx座標を指定できます
### y
`y=<y座標>`で、テキストのy座標を指定できます
### size
`size=<テキストのサイズ>`で、テキストのサイズを指定できます
### {$変数}
`内容{$変数}`と書くことで、変数をテキストに出せます
## image
`image "<画像のURL>" "パラメーター"`
### x
`x=<x座標>`で、画像のx座標を指定できます
### y
`y=<y座標>`で、画像のy座標を指定できます
### w
`w=<横の大きさ>`で、画像の横の大きさを指定できます
### h
`h=<縦の大きさ>`で、画像の縦の大きさを指定できます
### stretch
`stretch`で、画像を端まで引き伸ばせます
### dithering
`dithering`???
## wait
`wait <秒数>`
### $変数
`wait $変数`と書くことで、変数の数字秒待てます
## loop
`loop (回数)`
`endloop`
endloopを必ず書きましょう!
### 回数
`loop 30`で30回ループできます。指定しないとずっとループします。
## clear
`clear “パラメーター”`
### noupdate
`clear “noupdate”`???
## polygon?
## circle?