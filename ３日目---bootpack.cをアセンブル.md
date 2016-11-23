* `bootpack.c`をコンパイルしてオブジェクトファイルへ、そこから`objconv`でアセンブラ化
* アセンブラをもう一度`opennask`でオブジェクトファイルへ…

## 概要

<a href="http://f.hatena.ne.jp/panzer-jagdironscrap1/20161123124357"><img src="http://img.f.hatena.ne.jp/images/fotolife/p/panzer-jagdironscrap1/20161123/20161123124357.png" alt="20161123124357"></a>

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
	GLOBAL	_HariMain   ; 
_HariMain:              ; 
	PUSH	EBP         ; 55 (→ 0x50+rd)
	MOV	EBP,ESP         ; 89e5
L2:                     ; 
	JMP	L2              ; ebfe
                        ; 残り 55 89e5 5de9 f2ff は？
```

### bootpack.bim
```
00000000: 0e00 0000 2400 0000 2400 0000 0000 0000  ....$...$.......
00000010: 3400 0000 0000 3100 2900 0000 0000 0000  4.....1.).......
00000020: 0000 0000 5589 e5eb fe55 89e5 5de9 f2ff  ....U....U..]...
00000030: ffff 0000                                ....
```

### bootpack.hrb

* 最初〜3100までが書き換わり、5589から後は明確なアセンブラ
```
00000000: 0000 3100 4861 7269 0000 0000 0000 3100  ..1.Hari......1.
00000010: 0000 0000 3400 0000 0000 00e9 0900 0000  ....4...........
00000020: 0000 3100 5589 e5eb fe55 89e5 5de9 f2ff  ..1.U....U..]...
00000030: ffff 0000                                ....
```

## 変換過程(不正規版osask)

### bootpack.nasm

```
global HariMain: function
SECTION .text   align=1 execute                         ; section number 1, code

HariMain:; Function begin
        push    ebp                                     ; 0000 _ 55
        mov     ebp, esp                                ; 0001 _ 89. E5
?_001:  jmp     ?_001                                   ; 0003 _ EB, FE
; HariMain End of function

SECTION .data   align=1 noexecute                       ; section number 2, data
SECTION .bss    align=1 noexecute                       ; section number 3, bss
```