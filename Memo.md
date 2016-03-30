# Initiative

- 対象となるディレクトリまで移動して`kic`コマンドを使ってもらうことを想定
- 対象となるディレクトリで`kic init`を実行すると、`.kic`ディレクトリと`.kic/config.toml`、`.kic/ingnore`ファイルを作成
  - `.kic/config.toml`には「自動削除をする周期」や「隠しファイルを対象とするかどうか」、「空ディレクトリを削除するかどうか」などの設定を書く
  - `.kic/ignore`ファイルには削除をしないファイルを書く。`git init`の時にはその時存在するファイルを丸々`.kic/ignore`に登録している。まずファイルを羅列するつもりでいるが、後々は glob 記法にも対応する予定
  - `.kic/ignore`楽々作り直しコマンドを提供するか？
- `status`コマンド
  - 誰によって使用されているかを表示
  - 現在のパラメータを表示
  - `cron`にセットされているかどうかを表示
  - `.kic/warehouse`の中身を表示
- `kic sweep`は、設定に沿ってファイルの削除を行う
  - 作成から(例えば)1分経過していないファイルに関してはゴミ箱に移動させない
  - `.kic` or `.kickeep`という名前のファイル・ディレクトリは削除しない
- `kic sweep`コマンドでファイルを移動させる先(ゴミ箱)について
  - `"YYYY-MM-DD"`の名前で保存していく。`.kic/warehouse/YYYY-MM-DD/dust`
- 定期的な処理には cron を利用する
  - それぞれのユーザはホーム下に`.kicrc`的なファイル(or ディレクトリ)を持つ
  - `.kicrc`にはとりあえず`.kic`ディレクトリが存在するディレクトリをリストアップする予定
  - それぞれのユーザの cron に設定値にしたがって実行される`kic sweep`と一時間毎に実行される`kic burn`を記述
  - cron の記述は[ここから]と[ここまで]みたいに囲ってあげて、その中を編集する形にする
  - `.kic`を持つディレクトリがない時には cron の記述を削除したい (`kic sweep`と`kic burn`がそれを担当するのは微妙か？コマンド増やすか？)
  - cron が実行された時のログについては、それぞれの`.kic`下に保存してあげるのがわかりやすそう。`.kic/warehouse/YYYY-MM-DD/{sweep,burn}.log`
- `sweep`と`burn`コマンドは dry-run を実装
- `restore`コマンドの実現
- UTF-8で認識できないファイル・ディレクトリは基本的に無視される(`kic`に干渉されない)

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
- `match {}`について`return`しない場合は必ず`;`をつける
```rust
fn hoge() {
    let hoge: Option<int> = Some(1);
    match {
        Some(i) => println!("Just({})", i),
        None    => println!("Nothing"),
    };
}
```
- `match`の各パターンに対して、複数行で中括弧を使う場合も最後はカンマをつける
```rust
match hoge {
  Some(_) => {
    ...
  },
  None => (),
}
```
- `macro_rule!`のパターンマッチの`;`は必ずつける
- `return`
  - 使うときは必ず`;` or `,`をつける
  - `return` + "メッセージ出力などの値を返さない関数・マクロ" を用いるのであれば、1 行にまとめて良い
  ```rust
  return println!("error!");
  ```
- `use`
  - `extern`とその`use`は最初に書く
  - `*`は極力使わない
  - 勘違いを起こしやすい名前の`item`はaliasを使う
  ```rust
  use std::io::Error as IoError
  ```

# Implementation

- black box なテスト(Rustのintegration testではない)
- Travis CI と Coverall を使いたい
- `--version`に対応
- `sweep`
  - 現実装ではディレクトリのパーミッションなどに差分が出てしまうため、なんとか維持したい
  - 作成時間を調べて、直近 1 時間で作成されていたら削除しない
- newtype patternが使えそうなところは使ってみたい
- `OsStr`と`OsString`を直接ファイルに書き込めるようなら、全て`Path`と`PathBuf`で操作するようにしたい
- binaryの場合はdocumantationをどうすれば良いのかわからない

# Soon

- `iter().find(|_| true)`よりは`iter().next()`の方がシンプル
- `lib::ignore::Ignore`の作成
  - `lib::setting`にあるファイル作成などの処理も全てこちらに担当させる
  - `lib::config::Config`も同様に修正していく
  - `lib::setting`の下に`lib::config`と`lib::ignore`を移した方が良いかも
- `str`・`Path`の`.as_ref()`はガンガン使って良い気がしてきたので、関数の引数を修正していく
- 初期に実装していたように、すでに存在する設定ファイルは`init`コマンドでいじらない方が良さそう
- testを順次作成する
- オプションをもう少し丁寧に扱うようにする
  - `git`などを参考にする
  - `crate getops`はこちらのスタイルには合わないため使用しない予定
- 必要そうな標準出力メッセージを追加していく
  - `destroy`とかその辺に`OK`メッセージがほしいか？
  - たぶん今のエラー表示だけでは何に失敗したのかわからないものが出るはずなので、何をしようとしているかの表示くらいは出すべきか？
- `start`コマンドの実装
- `end`コマンドの実装

# Reference

- https://doc.rust-lang.org/std/
- http://doc.crates.io/crates-io.html