- Windows対応
  - 実行禁止ディレクトリの追加
  - 隠しファイルの判定 ("."から始まるファイルも現状通り無視する)
  - `start`, `end`, `patrol` (ヘルプメッセージも修正)
- 以下のようにうまくまとめたいが、lifetime問題が解決しない。`Box`使うしかないのか？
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
- [ココ](https://github.com/rust-lang/cargo/blob/master/src/doc/environment-variables.md)にある`"CARGO_PKG_NAME"`がなぜか使えない
- `OsStr`と`OsString`を直接ファイルに書き込めるようなら、全て`Path`と`PathBuf`で操作するようにしたい

