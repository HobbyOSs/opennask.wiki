# 手順

参考のため、二つのプロジェクトのコンパイル済みバイナリを配置
* [harib00i.zip](https://trello-attachments.s3.amazonaws.com/5820750c31ee6d42cb756e46/58207577423ecd3f30ebb3fb/5c830d62e08e530fb5e5675d88635e20/harib00i.zip)
* [harib01a.zip](https://trello-attachments.s3.amazonaws.com/5820750c31ee6d42cb756e46/58207577423ecd3f30ebb3fb/fa008b382730e1d4dfb457c028ed8050/harib01a.zip)

* `!cons_nt.bat` をダブルクリック

<a href="http://f.hatena.ne.jp/panzer-jagdironscrap1/20161107204743"><img src="http://img.f.hatena.ne.jp/images/fotolife/p/panzer-jagdironscrap1/20161107/20161107204743.png" alt="20161107204743"></a>

* おもむろに `make` を実行

エラーになる。`make.bat`のパス指定がまずい。
<a href="http://f.hatena.ne.jp/panzer-jagdironscrap1/20161107205539"><img src="http://img.f.hatena.ne.jp/images/fotolife/p/panzer-jagdironscrap1/20161107/20161107205539.png" alt="20161107205539"></a>

* `make.bat` の修正

```
--- a/make.bat
+++ b/make.bat
@@ -1 +1 @@
-..\z_tools\make.exe %1 %2 %3 %4 %5 %6 %7 %8 %9
\ No newline at end of file
+..\..\..\tolset\z_tools\make.exe %1 %2 %3 %4 %5 %6 %7 %8 %9
\ No newline at end of file
```

* `Makefile` を以下のように置換

```
--- a/Makefile
+++ b/Makefile
@@ -1,5 +1,5 @@
-TOOLPATH = ../z_tools/
-INCPATH  = ../z_tools/haribote/
+TOOLPATH = ../../../tolset/z_tools/
+INCPATH  = ../../../tolset/z_tools/haribote/

 MAKE     = $(TOOLPATH)make.exe -r
 NASK     = $(TOOLPATH)nask.exe
@@ -47,7 +47,7 @@ haribote.sys : asmhead.bin bootpack.hrb Makefile
        copy /B asmhead.bin+bootpack.hrb haribote.sys

 haribote.img : ipl10.bin haribote.sys Makefile
-       $(EDIMG)   imgin:../z_tools/fdimg0at.tek \
+       $(EDIMG)   imgin:../../../tolset/z_tools/fdimg0at.tek \
                wbinimg src:ipl10.bin len:512 from:0 to:0 \
                copy from:haribote.sys to:@: \
                imgout:haribote.img
```

* 以下のようなエラーになる。次はruleファイルの修正

<a href="http://f.hatena.ne.jp/panzer-jagdironscrap1/20161107211722"><img src="http://img.f.hatena.ne.jp/images/fotolife/p/panzer-jagdironscrap1/20161107/20161107211722.png" alt="20161107211722"></a>

* `tolset\z_tools\haribote\haribote.rul` に同じようなやつがあるので同様に修正しておく