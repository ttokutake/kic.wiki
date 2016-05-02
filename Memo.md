# Initiative

- 対象となるディレクトリまで移動して`$ kic`コマンドを使ってもらうことを想定
- 対象となるディレクトリで`$ kic init`を実行すると、`.kic`・`.kic/warehouse`ディレクトリと`.kic/config.toml`・`.kic/ingnore`ファイルを作成
  - `.kic/config.toml`には「自動削除をする周期」などの設定を書く
    - `$ kic config init`と初期化
    - `$ kic conig set <key> <value>`で設定可能(直接ファイル編集も可)
  - `.kic/ignore`ファイルには削除をしないファイルを書く(今更ながら"必要"というニュアンスの単語を採用した方が良かった気がしている)
    - `$ kic init`の時にはその時存在するファイルを丸々`.kic/ignore`に登録している
    - glob記法に対応させるかどうかは悩み中
    - `$ kic ignore current`で現在存在するファイルの一覧で作り直し
    - `$ kic ignore clear`で中身削除(危険)
    - `$ kic ignore add <file> ...`でファイル追加
    - `$ kic ignore remove <file> ...`でファイル削除
- `$ kic sweep`は、設定に沿ってファイルの移動を行う
  - 作成から(例えば)1分経過していないファイルに関してはゴミ箱に移動させない
  - 隠しファイル・ディレクトリは削除しない(Windows未対応)
  - UTF-8で認識できない文字列を含む場合
    - ファイルは基本的に無視される
    - 空ディレクトリは削除される(はず)
  - `$ kic sweep`コマンドでファイルを移動させる先(ゴミ箱)について
    - `"YYYY-MM-DD"`の名前で保存していく。`.kic/warehouse/YYYY-MM-DD/dust`
  - 削除するディレクトリはゴミ箱に移動ではなく、再作成されるのでパーミッションが変わる可能性がある
  - 実行した日付のディレクトリに`sweep.log`を保存。ただし正常系のログのみ
  - dry-run完備
- `$ kic burn`コマンドで期限切れのゴミ箱を削除
  - 期限をどうするかは`.kic/config.toml`に記述
  - 実行した日付のディレクトリに`burn.log`を保存。ただし正常系のログのみ
  - dry-run完備
- `$ kic start`コマンドで定期実行開始
- `$ kic end`コマンドで定期実行終了
- 定期的な処理には cron を利用する
  - `crontab`コマンドを通す
  - それぞれのユーザの cron に設定値にしたがって実行される`$ kic sweep`と一日毎に実行される`$ kic burn`を記述
  - cronの記述は[ここから]と[ここまで]みたいに囲ってあげて、その中を編集する形にしている
- `$ kic patrol`コマンドで`.kic`ディレクトリ自体が削除されている場合に対処
  - cronのゴミ記述が残っているかチェック&削除
- `$ kic restore`コマンド必要？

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
- `match`
  - `return`しない場合は必ず`;`をつける
  ```rust
  fn hoge() {
      let hoge: Option<int> = Some(1);
      match {
          Some(i) => println!("Just({})", i),
          None    => println!("Nothing"),
      };
  }
  ```
  - 中身の各パターンに対して、複数行で中括弧を使う場合も最後はカンマをつける
  ```rust
  match hoge {
    Some(_) => {
      ...
    },
    None => (),
  }
  ```
- `macro_rule!`
  - 各パターンマッチの最後の`;`は必ずつける
- `return`
  - 使うときは必ず`;` or `,`をつける
- `use`
  - `extern`とその`use`は原則最初に書く
  - (自分のコードの中でも)あまりにも当たり前なものは`extern`より上に書いて良い
  - `*`は極力使わない
  - 勘違いを起こしやすい名前の`item`はaliasを使う
  ```rust
  use std::io::Error as IoError
  ```
- attribute
  - `struct`や`enum`には必ず`Debug`をderive
  - `Error`を実装するものは必ず`PartialEq`をderive

# Implementation

- 以下のようにうまくまとめたいが、lifetime問題が解決しない
```rust
trait DirEntryExt {
  fn file_name_str(&self) -> Option<&str>;

  fn is_hidden(&self) -> bool {
    self.file_name_str().map_or(false, is_hidden_name)
  }
}
impl DirEntryExt for DirEntry {
  fn file_name_str(&self) -> Option<&str> {
    self.file_name().to_str()
  }
}
impl DirEntryExt for WalkDirEntry {
  fn file_name_str(&self) -> Option<&str> {
    self.file_name().to_str()
  }
}
```
- `trait`化してみたものの、使い方がよくわからなかった
```rust
trait PathExt {
  fn is_recently_accessed<D: Borrow<Duration>>(&self, moratorium: D) -> bool;
}
impl PathExt for AsRef<Path> {
  fn is_recently_accessed<D: Borrow<Duration>>(&self, moratorium: D) -> bool {
    ...
  }
}
```
- [ココ](https://github.com/rust-lang/cargo/blob/master/src/doc/environment-variables.md)にある`"CARGO_PKG_NAME"`がなぜか使えない
- `OsStr`と`OsString`を直接ファイルに書き込めるようなら、全て`Path`と`PathBuf`で操作するようにしたい

# Soon

- rubyでblackboxテスト作成
  - gemはscriptディレクトリに保存するようにして、`$ bundle exec`を通して実行するようにする
- `$ kic ignore {add,remove}`でディレクトリの指定を可能にする
- 実行禁止ディレクトリにMacとWindowsのものを追加
- Windows対応
  - 隠しファイルの判定 ("."から始まるファイルも現状通り無視する)
  - `start`, `end`, `patrol` (ヘルプメッセージも修正)

# Reference

- https://doc.rust-lang.org/std/
- http://doc.crates.io/crates-io.html