[OS Wiki](https://web.archive.org/web/20150218010620/http://community.osdev.info/index.php?FrontPage) からいろいろ情報を発掘する。OS Wikiはスパムとかでいろいろ情報が歯抜けになっている。
見たい場合は [web.archive.org](web.archive.org) で何年か前のものを探れば良い。

さて、ここで情報が必要な理由はosaskのブートシーケンスをわかりやすく図示するためだ。やっていることは [NASK環境からの解脱](http://seesaawiki.jp/w/yamaneko1144/d/1.NASK%b4%c4%b6%ad%a4%ab%a4%e9%a4%ce%b2%f2%c3%a6?wiki_id=43738) でやられていたことの延長に過ぎない。まあ他の人が同じことを気にしているかもしれないので。

# メモリマップ情報

* 参考とした情報
    * [NASK環境からの解脱 - 1.1 ブートシーケンス](http://seesaawiki.jp/w/yamaneko1144/d/1.NASK%b4%c4%b6%ad%a4%ab%a4%e9%a4%ce%b2%f2%c3%a6?wiki_id=43738)
    * [AT互換機でのメモリマップ](https://web.archive.org/web/20150318004457/http://community.osdev.info/index.php?%28AT%29memorymap)

* osask上で使われているメモリマップ情報(NASK環境からの解脱より)

<a href="http://f.hatena.ne.jp/panzer-jagdironscrap1/20060923214028"><img src="http://img.f.hatena.ne.jp/images/fotolife/p/panzer-jagdironscrap1/20060923/20060923214028.jpg" alt="20060923214028"></a>

* AT互換機でのメモリマップ

| メモリ空間                       | コメント                                                    |  
| -------------------------------- | ------------------------------------------------------------|  
| 0x00000000 - 0x0009ffff          | RAM							 |  
| 0x000a0000 - 0x000bffff          | ビデオアクセス用アドレス空間				 |  
| 0x000c0000 - 0x000c7fff          | ビデオBIOS？						 |  
| 0x000c8000 - 0x000dffff          | 各種カードのROMがあったりなかったり？			 |  
| 0x000d0000 - 0x000dffff          | 								 |  
| 0x000e0000 - 0x000effff          | 拡張BIOS（ここが空いている場合もある？）			 |  
| 0x000f0000 - 0x000fffff          | BIOS							 |  
| 0x00100000 - 0x00efffff          | RAM （これに満たない可能性もある）				 |  
| 0x00f00000 - 0x00ffffff          | RAMもしくはISAホール（どちらになるかはBIOSの設定などによる）|  
| 0x01000000 - メモリが尽きるまで  | RAM							 |  
|メモリが尽きたところ - 0xffffffef | PCIデバイスなどのメモリマップトI/Oに利用可能な領域		 |  

* ソフトウェア的用途区分

| メモリ空間               | コメント                                                           |  
| ------------------------ | ------------------------------------------------------------------ | 
| 0x00000000 - 0x000003ff  | リアルモード用INTベクタ(0x00000300 - 0x000003ffはBIOS用スタック？)	|  
| 0x00000400 - 0x000004ff  | BIOS用ワークエリア？						|  
| 0x00007c00 - 0x00007dff  | ブートセクタが読み込まれるアドレス					|  
| 0x0009fc00 - 0x0009ffff  | ACPI用ワークエリア（の場合がある）					| 
