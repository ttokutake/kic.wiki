# Initiative

- 対象となるディレクトリまで移動して`kic`コマンドを使ってもらうことを想定
- 対象となるディレクトリで`kic init`を実行すると、`.kic`ディレクトリと`.kic/config.toml`、`.kic/ingnore`ファイルを作成
  - `.kic/config.toml`には「自動削除をする周期」や「隠しファイルを対象とするかどうか」、「空ディレクトリを削除するかどうか」などの設定を書く
  - `.kic/ignore`ファイルには削除をしないファイルを書く。`git init`の時にはその時存在するファイルを丸々`.kic/ignore`に登録している。まずファイルを羅列するつもりでいるが、後々は glob 記法にも対応する予定
  - `.kic/ignore`楽々作り直しコマンドを提供するか？
- `kic sweep`は、設定に沿ってファイルの削除を行うが、作成から(例えば)1分経過していないファイルに関してはゴミ箱に移動させない
- 定期的な処理には cron を利用する
  - それぞれのユーザはホーム下に`.kicrc`的なファイル(or ディレクトリ)を持つ
  - `.kicrc`にはとりあえず`.kic`ディレクトリが存在するディレクトリをリストアップする予定
  - それぞれのユーザの cron に一時間毎に実行される`kic sweep`と`kic burn`を記述
  - `.kic`を持つディレクトリがない時には cron の記述を削除したい (`kic sweep`と`kic burn`がそれを担当するのは微妙か？コマンド増やすか？)
  - cron が実行した時のログについては、それぞれの`.kic`下に保存してあげるのがわかりやすそう
- `restore`コマンドの実現

# Implementation

- `Result`から`Ok`だけ取り出すメソッドチェーンの部分は`flat_map()`の中で`Result.iter()`を使うと実現可能？
- `fs_helper.rs`は削除したい。`crate walkdir`を使ったら解決か？
- 設定ファイルに対する`Struct`の作成すると良さそう。存在チェックや read/write 処理を持たせるイメージ
- `panic!`を多用しているが、将来的には OS の返すエラーコードによってメッセージや処理を分けるようにしたい
- コーディングスタイルを確立したい
  - メソッドチェーンの書き方(短ければ一列？`iter()`だけは改行しない？)
  - `Err(why)`の`why`よりも良い名前
- doc(コメント) と test が一切出来ていない
- white box よりは black box なテストの方が有効そう
- Travis CI と Coverall を使いたい
- `create_path!`というマクロを作ったら便利かも

# Soon

- `Trait Command`と`Struct Init`、`Struct Set` ... を作成
  - ディレクトリ構成が変わる
```
src --- main.rs
     |
     +- constants.rs
     |
     +- lib          --- *_helper.rs
     |
     +- command      --- command.rs
                      |
                      +- init.rs
                      |
                      +- set.rs
                      |
                     ...
```
- コマンドから`help`を削除。ヘルプだけはオプション形式`kic {-h,--help}`で出力するスタイルに転換
- `is_file()`と`is_dir()`だけで十分。`exitsts()`は不要
- `filter()` + `map()` => `filter_map()`

# Reference

- https://doc.rust-lang.org/std/
- http://doc.crates.io/crates-io.html