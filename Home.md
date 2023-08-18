Welcome to the opennask wiki!

# アセンブラ解析

それぞれのアセンブラをアセンブルしていく

* [２日目のアセンブラをダンプ](%EF%BC%92%E6%97%A5%E7%9B%AE%E3%81%AE%E3%82%A2%E3%82%BB%E3%83%B3%E3%83%96%E3%83%A9%E3%82%92%E3%83%80%E3%83%B3%E3%83%97)
* [３日目のアセンブラをダンプ（前編）](%EF%BC%93%E6%97%A5%E7%9B%AE%E3%81%AE%E3%82%A2%E3%82%BB%E3%83%B3%E3%83%96%E3%83%A9%E3%82%92%E3%83%80%E3%83%B3%E3%83%97%EF%BC%88%E5%89%8D%E7%B7%A8%EF%BC%89)
* [３日目のアセンブラをダンプ（後編）](%EF%BC%93%E6%97%A5%E7%9B%AE%E3%81%AE%E3%82%A2%E3%82%BB%E3%83%B3%E3%83%96%E3%83%A9%E3%82%92%E3%83%80%E3%83%B3%E3%83%97%EF%BC%88%E5%BE%8C%E7%B7%A8%EF%BC%89)

ここからアセンブル済みのimgファイルをリンクする

* [３日目 - harib00iのコンパイル](%EF%BC%93%E6%97%A5%E7%9B%AE---harib00i%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%91%E3%82%A4%E3%83%AB)
* [３日目 - harib00jのコンパイル](%EF%BC%93%E6%97%A5%E7%9B%AE-harib00j%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%91%E3%82%A4%E3%83%AB)
* [３日目 - リンク後のimgファイル比較](%EF%BC%93%E6%97%A5%E7%9B%AE---%E3%83%AA%E3%83%B3%E3%82%AF%E5%BE%8C%E3%81%AEimg%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E6%AF%94%E8%BC%83)
* [３日目 - bootpack.cをアセンブル](%EF%BC%93%E6%97%A5%E7%9B%AE---bootpack.c%E3%82%92%E3%82%A2%E3%82%BB%E3%83%B3%E3%83%96%E3%83%AB)
* [３日目 - .hrb形式をfdに書き込む](%EF%BC%93%E6%97%A5%E7%9B%AE---.hrb%E5%BD%A2%E5%BC%8F%E3%82%92fd%E3%81%AB%E6%9B%B8%E3%81%8D%E8%BE%BC%E3%82%80)

ここまででimgファイルをリンクする問題は解決したので、続けてアセンブラをアセンブルしていく

* [４日目のアセンブラをダンプ（前編）](%EF%BC%94%E6%97%A5%E7%9B%AE%E3%81%AE%E3%82%A2%E3%82%BB%E3%83%B3%E3%83%96%E3%83%A9%E3%82%92%E3%83%80%E3%83%B3%E3%83%97%EF%BC%88%E5%89%8D%E7%B7%A8%EF%BC%89)
* [４日目のアセンブラをダンプ（後編）](%EF%BC%94%E6%97%A5%E7%9B%AE%E3%81%AE%E3%82%A2%E3%82%BB%E3%83%B3%E3%83%96%E3%83%A9%E3%82%92%E3%83%80%E3%83%B3%E3%83%97%EF%BC%88%E5%BE%8C%E7%B7%A8%EF%BC%89)
* [５日目の解析](%EF%BC%95%E6%97%A5%E7%9B%AE%E3%81%AE%E8%A7%A3%E6%9E%90)
* [５日目の処理](%EF%BC%95%E6%97%A5%E7%9B%AE%E3%81%AE%E5%87%A6%E7%90%86)
* [６日目の解析](%EF%BC%96%E6%97%A5%E7%9B%AE%E3%81%AE%E8%A7%A3%E6%9E%90)
* [９日目の解析](%EF%BC%99%E6%97%A5%E7%9B%AE%E3%81%AE%E8%A7%A3%E6%9E%90)

# 資料

## x86の仕様

* [x86 Instruction Prefix Bytes](https://github.com/HobbyOSs/opennask/wiki/x86-Instruction-Prefix-Bytes)
* [命令セットの一覧と世代](https://github.com/HobbyOSs/opennask/wiki/%E5%91%BD%E4%BB%A4%E3%82%BB%E3%83%83%E3%83%88%E3%81%AE%E4%B8%80%E8%A6%A7%E3%81%A8%E4%B8%96%E4%BB%A3)
* [アセンブラと機械語の対応が分からないよ、でも知りたいよ！のときに読むページ](https://web.archive.org/web/20211127175518/http://hrb.osask.jp/wiki/?faq/asm)
* [naskについてのページ](https://web.archive.org/web/20211128211635/http://hrb.osask.jp/wiki/?tools/nask)

## 一般的なアセンブラ仕様

* [Pass1アセンブラ](https://github.com/HobbyOSs/opennask/wiki/Pass1%E3%82%A2%E3%82%BB%E3%83%B3%E3%83%96%E3%83%A9)
* [ラベルの判定など](https://github.com/HobbyOSs/opennask/wiki/%E3%83%A9%E3%83%99%E3%83%AB%E3%81%AE%E5%88%A4%E5%AE%9A%E3%81%AA%E3%81%A9)
* [JMP命令のセグメントとオフセット](https://github.com/HobbyOSs/opennask/wiki/JMP%E5%91%BD%E4%BB%A4%E3%81%AE%E3%82%BB%E3%82%B0%E3%83%A1%E3%83%B3%E3%83%88%E3%81%A8%E3%82%AA%E3%83%95%E3%82%BB%E3%83%83%E3%83%88)

## COFF

> WCOFFは win32-COFFの略
>
> [naskについてのページ](https://web.archive.org/web/20211128211635/http://hrb.osask.jp/wiki/?tools/nask) より
>

- ざっくり書くとPEは実行可能なファイルやDLLに使用され、WCOFFはリンク前のコンパイル済みオブジェクトファイルに使用される

* [COFF形式ファイルのいろいろ](COFF%E5%BD%A2%E5%BC%8F%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E3%81%84%E3%82%8D%E3%81%84%E3%82%8D)
* [DJGPP COFF Spec](http://www.delorie.com/djgpp/doc/coff/)

## FAT12

* [fatlib](https://github.com/HobbyOSs/opennask/wiki/fatlib)
* [ディスクイメージファイルの作成について FAT12](https://github.com/HobbyOSs/opennask/wiki/%E3%83%87%E3%82%A3%E3%82%B9%E3%82%AF%E3%82%A4%E3%83%A1%E3%83%BC%E3%82%B8%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E4%BD%9C%E6%88%90%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6---FAT12)

## Osask独自仕様関連

* [.hrbファイルの構造](https://github.com/HobbyOSs/opennask/wiki/hrb#hrb%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E6%A7%8B%E9%80%A0)
* [Osaskのメモリマップ](https://github.com/HobbyOSs/opennask/wiki/Osask%E3%81%AE%E3%83%A1%E3%83%A2%E3%83%AA%E3%83%9E%E3%83%83%E3%83%97)

## GUI

* [Microwindowsの実装と評価](http://www.embedded.jp/article/microwindows-2.html)

## 先人のページ
  * [1.NASK環境からの解脱](http://seesaawiki.jp/w/yamaneko1144/d/1.NASK%b4%c4%b6%ad%a4%ab%a4%e9%a4%ce%b2%f2%c3%a6?wiki_id=43738)
  * [Cyber Bird x86　OS自作入門](#cyber-bird-x86os%E8%87%AA%E4%BD%9C%E5%85%A5%E9%96%80)
  * [OSみたいなHello World(自作OS)](#os%E3%81%BF%E3%81%9F%E3%81%84%E3%81%AAhello-world%E8%87%AA%E4%BD%9Cos)
  * [『30日でできる！OS自作入門』のメモ](#30%E6%97%A5%E3%81%A7%E3%81%A7%E3%81%8D%E3%82%8Bos%E8%87%AA%E4%BD%9C%E5%85%A5%E9%96%80%E3%81%AE%E3%83%A1%E3%83%A2)

