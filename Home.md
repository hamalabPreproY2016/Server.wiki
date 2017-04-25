Welcome to the Server wiki!

# サーバの立ち上げかた
まずはvirtualenvを使う必要があるの下のコマンドを実行してね。  
`workon preproY`  
サーバ本体のディレクトリまで移動するよ  
`cd preproY/Server/server`  
**実行方法は2種類あるよ本番運用の時はバックグラウンド実行にしてね 
必ずバックグラウンド実行を終了してからテスト実行してね**
## テスト実行
`python server.py`  
だけでいいよ。  
終了するときは `Ctrl+C`ね  
## バックグラウンド実行
実行  
`sh server-up.sh`  
抜ける  
`Ctrl+D + A`  
入る  
`screen -r prepro`
終了
入った状態で
`Ctrl+C`
