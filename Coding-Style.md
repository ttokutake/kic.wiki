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
