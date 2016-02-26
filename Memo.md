# Initiative

- 対象となるディレクトリまで移動して`kic`コマンドを使ってもらうことを想定
- 対象となるディレクトリで`kic init`を実行すると、`.kic`ディレクトリと`.kic/config.toml`、`.kic/ingnore`ファイルを作成
  - `.kic/config.toml`には「自動削除をする周期」や「隠しファイルを対象とするかどうか」、「空ディレクトリを削除するかどうか」などの設定を書く
  - `.kic/ignore`ファイルには削除をしないファイルを書く。`git init`の時にはその時存在するファイルを丸々`.kic/ignore`に登録している。まずファイルを羅列するつもりでいるが、後々は glob 記法にも対応する予定
  - `.kic/ignore`楽々作り直しコマンドを提供するか？
- `kic sweep`は、設定に沿ってファイルの削除を行う
  - 作成から(例えば)1分経過していないファイルに関してはゴミ箱に移動させない
  - `.kic` or `.kickeep`という名前のファイル・ディレクトリは削除しない
- `kic sweep`コマンドでファイルを移動させる先(ゴミ箱)について
  - `"YYYY-MM-DD"`の名前で保存していく。`.kic/warehouse/YYYY-MM-DD/dust`
- 定期的な処理には cron を利用する
  - それぞれのユーザはホーム下に`.kicrc`的なファイル(or ディレクトリ)を持つ
  - `.kicrc`にはとりあえず`.kic`ディレクトリが存在するディレクトリをリストアップする予定
  - それぞれのユーザの cron に一時間毎に実行される`kic sweep`と`kic burn`を記述
  - `.kic`を持つディレクトリがない時には cron の記述を削除したい (`kic sweep`と`kic burn`がそれを担当するのは微妙か？コマンド増やすか？)
  - cron が実行された時のログについては、それぞれの`.kic`下に保存してあげるのがわかりやすそう。`.kic/warehouse/YYYY-MM-DD/{sweep,burn}.log`
- `sweep`と`burn`コマンドは dry-run を実装
- `restore`コマンドの実現
- `status`コマンド

# CodingStyle

- メソッドチェーン
  - 短ければ 1 行
  - 複数行の場合は 1 行 1 メソッド。最初のメソッドも必ず改行
  ```rust
  let vector = vec![1, 2, 3]
      .iter()
      .map(|e| e + 1)
      .collect::<Vec<int>>();
  ```
- `macro_rule!`のパターンマッチの`;`は必ずつける
- `match`の各パターンに対して、複数行で中括弧を使う場合も最後はカンマをつける
```rust
match hoge {
  Some(_) => {
    ...
  },
  None => (),
}
```
- `return`
  - 使うときは必ず`;` or `,`をつける
  - `return` + "メッセージ出力などの値を返さない関数・マクロ" を用いるのであれば、1 行にまとめて良い
  ```rust
  return println!("error!");
  ```
- `use`
  - 自分で作成した`fn`・`trait`・`struct`を除いて、`*`は使わない
  - 自分で作成したものを除いて、`fn`を直接インポートしない

# Implementation

- `panic!`を多用しているが、将来的には OS の返すエラーコードによってメッセージや処理を分けるようにしたい
  - `enum CliError`の作成、`impl {Display,Debug,Error,From} for CliError`の実装
  - `std::io::error::ErrorKind`は rust 1.6.0 だと残念ながら private なので使えない
  - 最新の master を見ても、「ディレクトリが空でない」というエラーコード(39)は`ErrorKind::Other`に分類されている模様
- `sweep`
  - 現実装ではディレクトリのパーミッションなどに差分が出てしまうため、なんとか維持したい
  - 作成時間を調べて、直近 1 時間で作成されていたら削除しない
- crate `getops`が使えるかどうか調査
- 各コマンドのヘルプメッセージ
- doc(コメント) と test が一切出来ていない
- white box よりは black box なテストの方が有効そう
- Travis CI と Coverall を使いたい

# Soon

- `lib::fs::ls()`の作成
- `lib::setting.rs`以外のファイルでは、メッセージ出力をしないようにする。`Result`を返すようにする
  - `lib::fs::extract_base()`は削除 (Done)
  - `lib::fs::extract_file_name()`は変更 (Errorを作成してそれを返すように変更する)
  - `lib::io::read_line_from_stdin()`は変更 (Done)
- `Tag::Warning`は削除して、`Tag::Error`を使う
- under choice

# Reference

- https://doc.rust-lang.org/std/
- http://doc.crates.io/crates-io.html