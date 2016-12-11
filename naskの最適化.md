# naskの最適化処理

## `PUSH EAX` はどう出すのが正しい？

naskの処理をよくよくみていると、通常でも `POP` や `PUSH` が `MOV`で代用されている。

```
MOV  EAX,[ESP+4]
PUSH EAX
```

これは普通に処理すれば

```
0x50+rd
```

なのだが、実際出てくるバイナリは

```
0x66 0x89 0x44 0x24 0x06
```

どうも、最適化のために`PUSH`を`MOV`に変換しているくさい

## [how does push and pop work in assembly](http://stackoverflow.com/a/26026415/2565527)

PUSH:
```
 ESP := ESP-4  ; for x86; -8 for x64
 MEMORY[ESP]:=<operandvalue>
```

POP:
```
 <operandtarget>:=MEMORY[ESP];
 ESP:=ESP+4    ; for x86; +8 for x64
```