* [LGDT/LIDT命令（Load Global/Interrupt Descriptor Table Register）](https://web.archive.org/web/20200121024638/http://softwaretechnique.jp/OS_Development/Tips/IA32_Instructions/LGDT.html)

```
0x0F 01 /2	LGDT m16& 32	mをGDTRにロードします
```

なんだこれ

* 例
```
0x0f01: ニーモニック
0x16  : Mod/RM
0x2ac3: [GDTR0]
---
LGDT    [GDTR0]

[mod] 00 :
[reg] 010: /2
[r/m] 110: 
```