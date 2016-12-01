# [x86 Instruction Prefix Bytes](http://www.c-jump.com/CIS77/CPU/x86/X77_0240_prefix.htm)  
## [Google Group - 66H and 67H override prefixes.](https://groups.google.com/forum/#!topic/comp.lang.asm.x86/aBvKeXE3cfA)

さらっと紹介されているけどわからんので、特に `0x66`, `0x67` について

32bitモードの最初の２バイトは**Override prefixes**と呼ばれる。なぜならそれらは常に存在するとは限らないからだ。
最初の１バイトは命令に使われるオペランドのアドレスのサイズを変更する。
次の２バイトはレジスタのサイズを変更する。

つまり、Pentium IIで80386が16bit命令モードとして（リアルモードもしくはプロテクトモード）動き
32bitレジスタが使われていれば、**Override prefixes(0x66)**が命令の前に付加される。

もし、CPUが16bit命令モードとして（プロテクトモードのみ）動き、32bitレジスタが使われていれば
**Register-size prefix**は無視される。もし、16bit命令が32bit命令モードで現れるのであれば、
16bitレジスタを選択するために**Register-size prefix**が現れる。

## 0x66

* Operand override, 66h. Changes size of data expected by default mode of the instruction e.g. 16-bit to 32-bit and vice versa.

## 0x67

* Address override, 67h. Changes size of address expected by the instruction. 32-bit address could switch to 16-bit and vice versa.

```
(a) 16-bit instruction mode
 _________  ___________  ____________  _________
| Opcode  ||MOD-REG-R/M||Displacement||Immediate|
|         ||           ||            ||0-4 bytes|
|1-2 bytes|| 0-1 bytes ||            ||         |
|         ||           ||            ||         |
|         ||           ||            ||         |
 ---------  -----------  ------------  ---------

(b) 32-bit instruction mode (80386 through Pentium 4 only)
 ........  ........  _________  ___________  .........  __________________
:Address ::Operand :| Opcode  ||MOD-REG-R/M|:Scaled   :|Displace-||Immediate|
:size    ::size    :|         ||           |:Index    :|ment     ||0-4bytes |
:0-1bytes::0-1bytes:|1-2 bytes|| 0-1 bytes |:0-1 bytes:|         ||         |
:Prefix  ::        :|         ||           |:         :|         ||         |
:67H     ::66H     :|         ||           |:         :|         ||         |
 ''''''''  ''''''''  ---------  -----------  '''''''''  ------------------
```

## 実例

### `asmhead.nas`

* `[BITS 32]`を宣言してないので32bitモードではない

```
; プロテクトモード移行
[INSTRSET "i486p"]              ; 486の命令まで使いたいという記述
MOV     ECX,[EBX+16]            ; 0x67 0x66 0x8b 0x4b 0x10
```

* `0x67`
    * `16bit命令モード` かつ `32bitレジスタが使われている` よって `0x67` を付加