SCALE Webページを修正するための手順

**方法1:**

gitlab 上で編集

**方法2:**

1. ローカルの作業環境に jekyll (ジキル) をインストール．

2. ローカルに、scale-met/scale-web を git clone する．
```
% git clone git@gitlab.com:scale-met/scale-web -b master
% cd scale-web
```

3. 必要に応じて、 `hogehoge.md` ファイルを編集する．

4. 編集した Jekyll サイトをローカルで実行して確認する場合には、
```
% jekyll serve

...

>    Server address: http://127.0.0.1:4000/
>  Server running... press ctrl-c to stop.
```

5. サイトをプレビューするには、`http://localhost:4000` をウェブブラウザで開く．

6. ファイル類は、R-CCS cloudサーバー の該当ディレクトリの下に置く．

- 参考ページ：
https://kramdown.gettalong.org/quickref.html

- SCALEのWeb更新の仕組み
![SCALE_Web](https://user-images.githubusercontent.com/710079/212581556-0e466681-75af-4fd5-b648-ff0e59f4c11e.jpg)
