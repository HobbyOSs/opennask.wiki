* [LGDT/LIDT命令（Load Global/Interrupt Descriptor Table Register）](http://softwaretechnique.jp/OS_Development/Tips/IA32_Instructions/LGDT.html)

```
0x0F 01 /2	LGDT m16& 32	mをGDTRにロードします
```

なんぞこれ

* 例
```

LGDT    [GDTR0]         ; 0f01162ac3

[mod] 00 :
[reg] 010: /2
[r/m] 110: 
```