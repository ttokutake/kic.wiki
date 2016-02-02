# Initiative

- 対象となるディレクトリまで移動して`kic`コマンドを使ってもらうことを想定
- 対象となるディレクトリで`kic init`を実行すると、`.kic`ディレクトリと`.kic/config.toml`、`.kic/ingnore`ファイルを作成
  - `.kic/config.toml`には「自動削除をする周期」や「隠しファイルを対象とするかどうか」、「空ディレクトリを削除するかどうか」などの設定を書く
  - `.kic/ignore`ファイルには削除をしないファイルを書く。`git init`の時にはその時存在するファイルを丸々`.kic/ignore`に登録している。まずファイルを羅列するつもりでいるが、後々は glob 記法にも対応する予定
  - `.kic/ignore`楽々作り直しコマンドを提供するか？
- `kic sweep`は、設定に沿ってファイルの削除を行うが、作成から(例えば)1分経過していないファイルに関してはゴミ箱に移動させない
- 定期的な処理には cron を利用する。以下 2 パターンのどちらかの利用法を想定
  - (有力) cron.hourly に設定をして、登録されたディレクトリの設定した時間を迎えていたら`sweep`を走らせる
    - `kic sweep`と`kic burn`は時間と関係なく削除を行うようなコマンドに留めておきたいので、cron が実行するためのコマンド追加が必要？
      さらに言えば、cron の対象を記しておくファイルが必要で、
      `kic start`や`kic end`、`kic destroy`した時にはそのファイルを修正する必要がある
  - ユーザの cron に`.kic/config.toml`を元に`kic sweep`と`kic burn`の設定をする

# Implementation

- WebFramework のように、各コマンド用関数の最初に`.kic/config.toml`や`.kic/ignore`の存在を確認する validate 機能をもう少し簡潔にしたい
  - `src/lib/cmd_helper.rs`ではなく`src/lib/validate.rs`みたいなファイル名にして、`Ok(())`と`Err(why)`を返すようなものにしたい
  - `Struct`をうまく使えば、`validate.rs`も不要か？(Controller に近いイメージ)
- `panic!`を多用しているが、将来的には OS の返すエラーコードによってメッセージや処理を分けるようにしたい
- `fs_helper.rs`は削除したい。`crate walkdir`を使ったら解決か？
- コーディングスタイルを確立したい
  - メソッドチェーンの書き方(短ければ一列？`iter()`だけは改行しない？)
  - `Err(why)`の`why`よりも良い名前
  - doc(コメント) と test が一切出来ていない
  - Travis CI と Coverall を使いたい

# Reference

- https://doc.rust-lang.org
- http://doc.crates.io/crates-io.html