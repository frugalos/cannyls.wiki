CannyLS内には互いに関係はしているが、役割が異なる二種類の[[ブロックサイズ|Terminology#ブロックサイズ]]というものが存在する:
- [[NVM|Terminology#NVM]]が要求するブロックのサイズ(ダイレクトI/O起因の制約)
- [[ストレージ|Terminology#ストレージ]]が使用するブロックのサイズ(I/O効率向上とメモリ節約目的)

### NVMが要求するブロックのサイズ

CannyLSでは、原則として[[ダイレクトI/O|Terminology#ダイレクトio]]が使用されているため、ファイルに読み書きする際には（特にLinuxの場合には）以下の値として、OSが要求する物理ブロックの境界にアライメントされているものを渡す必要がある（さもなければエラーとなる）:
- ファイルの読み書き開始位置および終了位置
- 読み書きに使用されるメモリ範囲の開始アドレスおよび終了アドレス

Linuxの場合には、この物理ブロックサイズは、大抵のケースで`512`となるが、具体的なサイズは[`NonVolatileMemory`]の実装(あるいは、そのインスタンス)によって変わる可能性があるため[`NonVolatileMemory::block_size`]というメソッドで、NVM側が自分で、I/O時に要求されるブロックサイズを利用側（主に[`Storage`]）に伝えられるようになっている。

なお、NVMのブロックサイズを意識した読み書き自体は、crate内部に閉じた話であるため、通常はCannyLSの利用者が気を払う必要はない（ただし、後述するように現状の実装では、NVMのブロックサイズがストレージのブロックサイズの下限となっているので、もし利用者が後者の値を明示的に指定したくなった場合には、前者の値を意識する必要が出てくる）。

参考: [Man page of OPEN#O_DIRECT](https://linuxjm.osdn.jp/html/LDP_man-pages/man2/open.2.html#lbAQ)

[`NonVolatileMemory`]: https://docs.rs/cannyls/1/cannyls/nvm/trait.NonVolatileMemory.html
[`NonVolatileMemory::block_size`]: https://docs.rs/cannyls/1/cannyls/nvm/trait.NonVolatileMemory.html#tymethod.block_size
[`Storage`]: https://docs.rs/cannyls/1/cannyls/storage/struct.Storage.html

### ストレージが使用するアライメント

#### アライメント幅の下限が`512`である理由

---

NVMの主たる利用者である[`Storage`]は、その要求を満たすために、（後述の）自分が使用するアライメントが
todo というメソッドで云々。後述のストレージのアライメントはxxxという制約が。技術的には必須では無いが、実装の容易さや効率を考えて云々。

TODO: テストコードへのリンクを貼る

NVMのアライメント幅:
- `O_DIRECT`等により実装が要求する制約

ストレージのアライメント幅:
- lusfの各領域のアライメント
  - ヘッダ、ジャーナル、データ
- データ領域内の各エントリのアライメントでもある
  - 帰結として、アロケータのアロケーション単位(ブロックサイズ)でもある
  - => アドレス表現に用いるビット数が節約可能

ストレージのアライメント幅はNVMのアライメント幅を包含している必要がある。

メモ:
- 両者の違い
- ストレージの方は、どういった時に変更すると良いのか