組み込みKVSであるCannyLSを実際にRustから呼び出して使っていきます。

# とにかく使ってみる
## 準備
CannyLSは[cratesで公開済み](https://crates.io/crates/cannyls)なので、cargoを経由して簡単に利用できます。
まず次のように作業用ディレクトリを作成し
```
$ cargo new cannyls_wks
$ cd cannyls_wks
cannyls_wks$ ls .
Cargo.toml	src
```
`Cargo.toml`の`[dependencies]`に`cannyls = "0.9.0"`を追加してください。
例えば次のようになります:
```
[package]
name = "cannyls_wks"
version = "0.1.0"
authors = ["yuuya uezato <yuuya_uezato@dwango.co.jp>"]

[dependencies]
cannyls = "0.9.0" # <-- この行を追加
```

## Hello, CannyLS
`src/main.rs`を以下のように書き換えます:
```rust
extern crate cannyls;

use cannyls::lump::{LumpData, LumpId};
use cannyls::nvm::FileNvm;
use cannyls::storage::Storage;

fn main() {
    // Storageモジュールが利用するファイルを demo.lusf という名前で作成する
    // このファイルは最大で 1MB を利用する
    // cf. https://docs.rs/cannyls/0.9.0/cannyls/nvm/struct.FileNvm.html
    let file: FileNvm = FileNvm::create("demo.lusf", 1_000_000).unwrap();

    // 作成したファイル `file` をCannyLSのストレージとして使えるようにする
    // cf. https://docs.rs/cannyls/0.9.0/cannyls/storage/struct.Storage.html
    let mut storage: Storage<FileNvm> = Storage::create(file).unwrap();

    // CannyLSでは、keyは `LumpId` と呼ばれる構造体
    // cf. https://docs.rs/cannyls/0.9.0/cannyls/lump/struct.LumpId.html
    // ここでは数0からLumpIdを一つ作成する
    let lump_id: LumpId = LumpId::new(0);

    // CannyLSでは、valueは `LumpData` と呼ばれる構造体
    // cf. https://docs.rs/cannyls/0.9.0/cannyls/lump/struct.LumpData.html
    // ここでは文字列 `"Hello, CannyLS"` からLumpDataを一つ作成する
    let lump_data: LumpData = LumpData::new(Vec::from("Hello, CannyLS")).unwrap();

    // 作ったLumpIdとLumpDataを作成したストレージにputする
    let result: bool = storage.put(&lump_id, &lump_data).unwrap();

    if !result {
        // データのputに成功したならば、`result==true`なのでここには来ないハズ
        panic!("put failed for some reason...");
    }

    println!("Put succeeded!");

    // key=`lump_id`を用いてputしたLumpDataを取得する
    let stored_data: Option<LumpData> = storage.get(&lump_id).unwrap();

    if let Some(data) = stored_data {
        // keyに対応するデータが存在した場合の処理
        println!("Dumping the obtained data:\n {:?}", data);

        let byte_data: &[u8] = data.as_bytes();
        let string_data: &str = std::str::from_utf8(byte_data).unwrap();

        println!("{}", string_data);
        assert_eq!(string_data, "Hello, CannyLS");
    } else {
        // keyに対応するデータが存在しない場合の処理
        panic!("CannyLS failed to find your data");
    }
}
```

## 実行
```
cannyls_wks$ cargo run
Put succeeded!
Dumping the obtained data:
 LumpData { block_size: Some(BlockSize(512)), bytes: [72, 101, 108, 108, 111, 44, 32, 67, 97, 110, 110, 121, 76, 83] }
Hello, CannyLS
```
実行すると `cannyls_wks/demo.lusf` ファイルが出来ます。

CannyLSの実装上の中心的な構造体として、上でも用いた`Storage`構造体があります。  
この構造体については、[Storage構造体のドキュメント](https://docs.rs/cannyls/0.9.0/cannyls/storage/struct.Storage.html)が参考になります。  
上で用いなかったうちでも分かりやすいメソッドとして、ストレージのメタ情報を取得するための
[`Storage::header`](https://docs.rs/cannyls/0.9.0/cannyls/storage/struct.Storage.html#method.header)
や、ストレージに入っているデータ一覧を返す
[`Storage::list`](https://docs.rs/cannyls/0.9.0/cannyls/storage/struct.Storage.html#method.list)
などもあります。

# もう少し複雑な例
[KaNiLS](https://github.com/frugalos/kanils)という、
CannyLSの[Storageモジュール](https://docs.rs/cannyls/0.9.0/cannyls/storage/index.html)の公開メソッドを組み合わせたコマンドラインツールが参考になるかもしれません。