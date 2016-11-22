* `bootpack.c`をコンパイルしてオブジェクトファイルへ、そこから`objconv`でアセンブラ化
* アセンブラをもう一度`opennask`でオブジェクトファイルへ…

### 右が正規なosaskツールで出力したバイナリ

## 差異のある箇所

* [対象のdiff](http://mergely.com/R63EmhpK/)

<a href="http://f.hatena.ne.jp/panzer-jagdironscrap1/20161123001256"><img src="http://img.f.hatena.ne.jp/images/fotolife/p/panzer-jagdironscrap1/20161123/20161123001256.png" alt="20161123001256"></a>

## 変換過程

### bootpack.c

```
void HariMain(void)
{

fin:
	/* ここにHLTを入れたいのだが、C言語ではHLTが使えない！ */
	goto fin;

}
```