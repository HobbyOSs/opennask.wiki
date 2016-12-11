# naskの最適化処理

## `PUSH EAX` はどう出すのが正しい？

naskの処理をよくよくみていると、通常でも `POP` や `PUSH` が `MOV`で代用されている。

```
PUSH EAX
```

これは普通に処理すれば

```
0x50+rd
```

[how does push and pop work in assembly](http://stackoverflow.com/a/26026415/2565527)