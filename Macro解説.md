# Macroとは
テキストファイルに専用言語を書くと、Displayに書いた内容が映し出されます。
# Macro作成方法
プラグインを自鯖で動かしている場合は、/plugins/Man10Display/macro/に<macro名>.txtという名前のファイルを作成しましょう
# Macroの書き方
テキストベースで書きやすいです<br>
複数パラメーターを使用する際は、,で区切れます(x=0,y=0など)
# Macroの実行方法
`/md run <Display名> <Macro名>`で、書いたMacroを実行できます
`/md stop <Display名>`で、実行中のMacroを停止できます
## text
`text "内容(日本語不可)" "パラメーター"
### pos
`pos=<位置>`で、テキストを出す位置を変えられます<br>
↓posで指定できる位置一覧<br>
`topLeft`
`topCenter`
`topRight`
`bottomLeft`
`bottomCenter`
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
### color
`color=#000000`で、色を変えられます?
### {$変数}
`内容{$変数}`と書くことで、変数をテキストに出せます
### nocache?
???
### noupdate
`noupdate`パケットを送らない?
### update?
???
## image
`image "<画像のURL>" "パラメーター"`
### イメージフィルター
[ここ](https://github.com/takatronix/Man10Display/wiki/%E7%94%BB%E5%83%8F%E3%83%95%E3%82%A3%E3%83%AB%E3%82%BF%E3%83%BC%E8%A7%A3%E8%AA%AC)を参照してください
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
### transparent?
???
### nocache?
???
### noupdate
`noupdate`パケットを送らない?
### noclear?
???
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
## line
`line <1つ目の点のx> <1つ目の点のy> <2つ目の点のx> <2つ目の点のy>`
## fill
`fill <カラーコード(#000000)>`
### カラーコード
`fill “#000000”`と書くことで、白色でDisplayを塗りつぶせます(カラーコードは[ここ](https://www.google.com/search?q=%E3%82%AB%E3%83%A9%E3%83%BC%E3%83%94%E3%83%83%E3%82%AB%E3%83%BC&rlz=1C9BKJA_enJP1055JP1055&oq=&gs_lcrp=EgZjaHJvbWUqCQgBECMYJxjqAjIHCAAQRRiwATIJCAEQIxgnGOoCMgkIAhAjGCcY6gIyCQgDECMYJxjqAjIJCAQQIxgnGOoCMgkIBRAjGCcY6gIyCQgGECMYJxjqAjIJCAcQIxgnGOoCMgkICBAjGCcY6gIyCQgJECMYJxjqAtIBCjM2OTY3MGowajeoAgmwAgE&hl=ja&sourceid=chrome-mobile&ie=UTF-8)で簡単に作れます
## $(変数)
`$<変数名> = <値>`
## polygon
`polygon “1つ目の点のx座標:1つ目の点のy座標,2つ目の点のx座標:2つ目の点のy座標,3つ目の点のx座標:3つ目の点のy座標" "パラメーター"
### fill
`fill`と書くことで、三角形を塗りつぶせます
### color
`color=#000000`で、色を変えられます
### noupdate
`noupdate`パケットを送らない?
### update?
## circle
`circle “パラメーター”`
### x
`x=<x座標>`で、円のx座標を指定できます
### y
`y=<y座標>`で、円のy座標を指定できます
### r
`r=<直径?>`で、円の大きさを指定できます
### fill
`fill`で、円を塗りつぶせます
### color
`color=#000000`で、色を変えられます
### noupdate
`noupdate`パケットを送らない?
### update?
## rect
`rect "パラメーター"`
### x
`x=<x座標>`で、四角形のx座標を指定できます
### y
`y=<y座標>`で、四角形のx座標を指定できます
### w
`w=<横の長さ>`で、四角形の横の長さを指定できます
### h
`h=<縦の長さ>`で、四角形の縦の長さを指定できます
### fill
`fill`で、四角形を塗りつぶせます
### color
`color=#000000`で、色を指定できます
## message
`message "内容"`
### カラーコード
`§a`や`§1`などと書くことで、文字に色をつけれます。&だとダメっぽいです(§x§0§0§0§0§0§0とやると、カラーコード指定もできます)
## refresh
`refresh`
