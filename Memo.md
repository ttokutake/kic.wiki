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
  - dry-run実装予定
- `$ kic burn`コマンドで期限切れのゴミ箱を削除
  - 期限をどうするかは`.kic/config.toml`に記述
  - dry-run実装予定
- 定期的な処理には cron を利用する予定
  - それぞれのユーザはホーム下に`.kicrc`的なファイル(or ディレクトリ)を持つ
  - `.kicrc`にはとりあえず`.kic`ディレクトリが存在するディレクトリをリストアップする予定
  - それぞれのユーザの cron に設定値にしたがって実行される`$ kic sweep`と一時間毎に実行される`$ kic burn`を記述
  - cronの記述は[ここから]と[ここまで]みたいに囲ってあげて、その中を編集する形にする
  - `.kic/warehouse/YYYY-MM-DD/{sweep,burn}.log`という感じでlog保存する予定
  - いざ実行して`.kic`が見つからなかった時は`.kicrc`を更新して、cronから記述を削除
- `$ kic status`コマンド必要？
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

# Dependency on OS

- 実行禁止ディレクトリはLinuxしか登録していない
- 隠しファイルの判定はいまのところWindows対応していない
- 定期実行の部分はcronが使える環境のみ

# Implementation

- オプション
  - `--version`
  - `--dry-run`
- blackboxテスト
  - Rustのintegration testは使えない(と思う)
  - rubyか？
- `sweep`
  - 作成時間を調べて、直近 1 時間で作成されていたら削除しない
  - 現実装ではディレクトリのパーミッションに差分が出てしまうため、なんとか維持したい
    - 思いついている有力そうな案は"自分の子供のディレクトリを消していくと自分も空ディレクトリになる"というディレクトリの最も浅いディレクトリをmoveするというもの
    - O(nlogn)のアルゴリズムは思いついていない
    - 結局moveできない親ディレクトリをどうするか解決していないので、`$ cp -p`を使うしかないかもしれない
    - OS依存になることは否めないか？
- `OsStr`と`OsString`を直接ファイルに書き込めるようなら、全て`Path`と`PathBuf`で操作するようにしたい
- `Error`について
  - `Error.cause()`を正しくセットした方が良いのかもしれないが、あんまり簡単にできなさそう + 有用性をわかっていないので保留中
  - 具体的には以下の箇所
    - https://github.com/ttokutake/kic/blob/master/src/lib/setting/config.rs#L189
    - https://github.com/ttokutake/kic/blob/master/src/lib/setting/config.rs#L241

# Soon

- `EssentialLark`時のメッセージで`$ kic init`コマンドを促すのはやめる
- `CannotHappenError`は消して、`unreachable!`を使うようにする
- `start`コマンドの実装
  - cronのライブラリがいくつかある？ => https://crates.io/keywords/cron
    - 使うなら[cronparse](https://github.com/kstep/cronparse.rs)が一番まともっぽいが、ドキュメントができていないようなので使うのは様子見か？
    - そもそもparseすることにはそこまで価値はない
  - crontabコマンドに標準入力受け付けがある模様。OS毎のファイルの位置とかは気にしなくてよさそう => https://hydrocul.github.io/wiki/commands/crontab.html
  - 現状の想定
    1. `$ crontab -l`で現在の設定取得
    2. 設定ファイルに従って内容の書き換え
    3. `$ cat << EOF | crontab`のノリでcronに保存(ちなみに左のコマンドは実際には使えないので注意)
  - `process::Command`で標準入力扱う時はこれ？ => https://www.reddit.com/r/rust/comments/38jhva/piping_string_to_child_process_stdin/
- `end`コマンドの実装
- `EssentialLack`エラーが返ってきた時は、関連するcronの記述を削除する所作

# Reference

- https://doc.rust-lang.org/std/
- http://doc.crates.io/crates-io.html