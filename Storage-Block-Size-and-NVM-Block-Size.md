CannyLS内には互いに関係はしているが、役割が異なる二種類の[[アライメント|Terminology#アライメント]]が存在する:
- [[NVM|Terminology#NVM]]が要求するアライメント (ダイレクトI/O起因の制約)
- [[ストレージ|Terminology#ストレージ]]が使用するアライメント (I/O効率向上とメモリ節約目的)

### NVMが要求するアライメント

CannyLSでは、原則として[[ダイレクトI/O|Terminology#ダイレクトio]]が使用されているため、ファイルに読み書きする際には、以下のアライメントが揃っている必要がある（さもなければエラーとなる）:
- ファイルの読み書き開始位置および終了位置
- 読み書きに使用されるメモリ範囲の開始位置および終了位置

Linuxの場合には、ダイレクトI/O時に要求されるアライメント幅は、大抵のケースで`512`ではあるが、具体的な要求サイズは[`NonVolatileMemory`]の実装(あるいは、そのインスタンス)によって変わる可能性があるため[`NonVolatileMemory::alignment`]というメソッドで、NVM側が自分が要求するアライメント幅を利用側（主に[`Storage`]）に伝えられるようになっている。

NVMが要求するアライメントを意識した読み書き自体は、crateの内部実装に閉じた話であるため、通常はCannyLSの利用者が意識する必要はない（ただし、後述するように現状の実装では、NVMのアライメント幅、ストレージのアライメント幅の下限となっているので、もし利用者が後者の値を明示的に指定したくなった場合には、前者の値を意識する必要が出てくる）。

参考: [Man page of OPEN#O_DIRECT](https://linuxjm.osdn.jp/html/LDP_man-pages/man2/open.2.html#lbAQ)

[`NonVolatileMemory`]: https://docs.rs/cannyls/1/cannyls/nvm/trait.NonVolatileMemory.html
[`NonVolatileMemory::alignment`]: https://docs.rs/cannyls/1/cannyls/nvm/trait.NonVolatileMemory.html#tymethod.alignment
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