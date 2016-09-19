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
		MOV		SI,msg    ; be747c    ; 実装中…

putloop:
		MOV		AL,[SI]   ; 8a04      ;
		ADD		SI,1      ; 83c601    ; SIに1を足す
		CMP		AL,0      ; 3c00      ; 0x3C ib   | CMP AL, imm8 | imm8をALと比較します
		JE		fin       ; 7409      ; 0x74 0xCB | JE rel8      | 等しい場合ショートジャンプします
		MOV		AH,0x0e	  ; b40e      ;
		MOV		BX,15     ; bb0f00    ;
		INT		0x10      ; cd10      ; ビデオBIOS呼び出し
		JMP		putloop   ; eb...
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

* offsetのMOV

これだけかなり特殊
[FASM vc MASM trasnlation problem in mov si, offset msg](http://stackoverflow.com/questions/2978998/fasm-vc-masm-trasnlation-problem-in-mov-si-offset-msg)

```
; be: SIに対してMOVするニーモニック
; 74: このMOV命令からラベルまでの距離
; 7c: 一番上で定めたこのプログラムのロードポイント
MOV		SI,msg    ; be747c
```

* MOV（Move to/from Control Registers）命令

なんか特殊な命令を実行するのに必要

```
0x0F 0x22 /r	MOV CR0, r32	r32をCR0に転送します
0x0F 0x22 /r	MOV CR2, r32	r32をCR2に転送します
0x0F 0x22 /r	MOV CR3, r32	r32をCR3に転送します
0x0F 0x22 /r	MOV CR4, r32	r32をCR4に転送します
0x0F 0x20 /r	MOV r32, CR0	CR0をr32に転送します
0x0F 0x20 /r	MOV r32, CR2	CR2をr32に転送します
0x0F 0x20 /r	MOV r32, CR3	CR3をr32に転送します
0x0F 0x20 /r	MOV r32, CR4	CR4をr32に転送します
```


