# 手順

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
../z_tools/
../../../tolset/z_tools/
```