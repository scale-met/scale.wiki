Tarball作成
Web公開用のtarballの作成手順を記す。

1.  git clone し、ディレクトリ名を変更する
   * レポジトリの clone

     $ git clone git@github.com:scale-met/scale.git -b master

   * ディレクトリ名を変更(バージョン番号のサフィックスを付ける)
     
     $ mv scale scale-X.X.X

2. git 関連ファイルの削除

   $ rm -f scale-X.X.X/.gitignore  
   $ rm -f scale-X.X.X/.gitmodules  
   $ rm -f scale-X.X.X/.gitlab-ci.yml  
   $ rm -rf scale-X.X.X/.github  
   $ rm -rf scale-X.X.X/.git  

3. ドキュメントの作成
   * make の実行

     $ make -C scale-X.X.X/doc/descriptions

   * 生成されたドキュメントをリネームしつつカレントにコピー (後ほどWebにアップするためのファイル)

     $ cp scale-X.X.X/doc/descriptions/scale_rm_description.pdf ./scale_rm_description-X.X.X.pdf

   * 不要なファイル(PDF以外)を削除
     
     $ find scale-X.X.X/doc/descriptions -mindepth 1 -not -name '*.pdf' | xargs rm -rf

4. ユーザーガイドの作成
   * make の実行

     $ make -C scale-X.X.X/doc/users-guide/jp  
     $ make -C scale-X.X.X/doc/users-guide/en  
     $ make -C scale-X.X.X/doc/users-guide/gm  
     $ make -C scale-X.X.X/doc/users-guide/gm_jp  

   * 生成されたドキュメントをリネームしつつカレントにコピー (後ほどWebにアップロードするためのファイル)

     $ cp scale-X.X.X/doc/users-guide/jp/scale_users_guide.pdf    ./scale_users_guide.vX.X.X.pdf  
     $ cp scale-X.X.X/doc/users-guide/en/scale_users_guide_En.pdf ./scale_users_guide_En.vX.X.X.pdf  

   * 不要なファイル(PDF以外)を削除

     $ find scale-X.X.X/doc/users-guide/jp -mindepth 1 -not -name '*.pdf' | xargs rm -rf  
     $ find scale-X.X.X/doc/users-guide/en -mindepth 1 -not -name '*.pdf' | xargs rm -rf  
     $ find scale-X.X.X/doc/users-guide/gm -mindepth 1 -not -name '*.pdf' | xargs rm -rf  
     $ find scale-X.X.X/doc/users-guide/gm_jo -mindepth 1 -not -name '*.pdf' | xargs rm -rf  

5. リファレンスマニュアルの生成
   * Doxygenの実行

     $  make -C scale-X.X.X/doc/reference 

   * 不要なファイルの削除

     $ rm -rf scale-X.X.X/doc/reference/latex

   * 生成されたファイルを(バージョン番号に)リネームしつつカレントに移動 (後ほどWebにアップするためのディレクトリ)

     $ mv scale-X.X.X/doc/reference/html ./X.X.X

5. tarballにする。

   $ tar cvfz scale-X.X.X.tar.gz scale-X.X.X  
   $ md5sum scale-X.X.X.tar.gz > scale-X.X.X.tar.gz.md5  
  
6. web server へアップする。
   * Box の r-ccs_climate_ext/Projects/SCALE/Web/download/archives に配置する
   * 自動で、web server と同期される

7. アップした後、ファイルサイズやmd5-checksumなどを含め更新情報をhtmlに記載する。
   * web ページの更新は、scale-met/scale-web レポジトリを clone して行う(XX を参照)

下記に示す英語版と日本語版の両方を記述することを忘れないようにすること。

[English]　download/index.html

[Japanese]　ja/download/index.html