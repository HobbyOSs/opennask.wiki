* `bootpack.c`をコンパイルしてオブジェクトファイルへ、そこから`objconv`でアセンブラ化
* アセンブラをもう一度`opennask`でオブジェクトファイルへ…

### 右が正規なosaskツールで出力したバイナリ

## 差異のある箇所

* [対象のdiff](http://mergely.com/R63EmhpK/)

<a href="http://f.hatena.ne.jp/panzer-jagdironscrap1/20161123001256"><img src="http://img.f.hatena.ne.jp/images/fotolife/p/panzer-jagdironscrap1/20161123/20161123001256.png" alt="20161123001256"></a>

### bootpack.c

```
void HariMain(void)
{

fin:
	/* ここにHLTを入れたいのだが、C言語ではHLTが使えない！ */
	goto fin;

}
```

## 変換過程(正規版osask)

### bootpack.gas
```
	.file	"bootpack.c"
	.text
	.balign 2
.globl _HariMain
	.def	_HariMain;	.scl	2;	.type	32;	.endef
_HariMain:
	pushl	%ebp
	movl	%esp, %ebp
L2:
	jmp	L2
```

### bootpack.nas
```
[FORMAT "WCOFF"]
[INSTRSET "i486p"]
[OPTIMIZE 1]
[OPTION 1]
[BITS 32]
[FILE "bootpack.c"]
[SECTION .text]
	GLOBAL	_HariMain
_HariMain:
	PUSH	EBP
	MOV	EBP,ESP
L2:
	JMP	L2
```