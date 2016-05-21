* バイナリをダンプして腑分けしてみる
[X86 Opcode and Instruction Reference Home](http://ref.x86asm.net/coder32.html)

```
; アセンブラと機械語へ変換後のバイナリを示す
entry:
		MOV		AX,0      ; b80000    ; opennask実装済み
		MOV		SS,AX     ; 8ed0      ; opennask実装済み
		MOV		SP,0x7c00 ; bc007c    ; opennask実装済み
		MOV		DS,AX     ; 8ed8      ; opennask実装済み
		MOV		ES,AX     ; 8ec0      ; opennask実装済み
		MOV		SI,msg    ; 
```

```
// MOV SS,AX
// 8E /r | MOV Sreg,r/m16** | Move r/m16 to segment register
8e00

// MOV SP,0x7c00
// B8+r ??? 7c00はわかるんだが
bcd0 7c00

// MOV DS,AX
// 8E /r | MOV Sreg,r/m16** | Move r/m16 to segment register
// [d8 = 11011000]
d88e
// MOV ES,AX
// 8E /r | MOV Sreg,r/m16** | Move r/m16 to segment register
// [c0 = 11000000]
c08e
```

* ModR/Mバイトの解釈

[ModR/M](http://www.wdic.org/w/SCI/ModR/M)
[80x86 Opcodes](https://courses.engr.illinois.edu/ece390/resources/opcodes.html)

* modは、次のようにr/mの用途を切り替える。
```
mod=00: [レジスター+レジスター]
mod=01: [レジスター+disp8]
mod=10: [レジスター+disp16/32]
mod=11: レジスター
```

```
; ModR/Mバイトの解釈のしかた
; [xx,xxx,xxx] -> mod,reg&opecode,r/m

今回はすべて
☆ mod=11: レジスター指定
☆ r/m=000: AL/AX/EAXを指定されたとCPUに解釈させる
☆ opecode: 以下のように定められているらしい（誰が決めた？）
sss : Segment Register 
000 : ES 
001 : CS 
010 : SS 
011 : DS 
100 : FS (Only 386+)
101 : GS (Only 386+)

rrr : W=0 : W=1 : reg32 
000 : AL : AX : EAX 
001 : CL : CX : ECX 
010 : DL : DX : EDX 
011 : BL : BX : EBX 
100 : AH : SP : ESP 
101 : CH : BP : EBP 
110 : DH : SI : ESI 
111 : BH : DI : EDI 

; MOV SS,AX
; [d0 = 11/010/000] ... 010 => 
d08e
; MOV CS,AX
; [c8 = 11/001/000] ... 001 => 
c88e
; MOV DS,AX
; [d8 = 11/011/000] ... 011 => 
d88e
; MOV ES,AX
; [c0 = 11/000/000] ... 000 => 
c08e
; MOV SP,0x7c00 ; d0bc 007c
; c4, cc, dc, ec, fc
; [?? = 11/xxx/100]

; MOV SP,0x7c00
; MOV Reg,Imm
; 1011wrrr
```