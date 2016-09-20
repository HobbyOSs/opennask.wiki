[OR命令（Logical Inclusive OR）](http://softwaretechnique.jp/OS_Development/Tips/IA32_Instructions/OR.html)

* ここでは、`EAX`がアキュムレータなので、
  * `0x0C ib`, `0x0D iw`, `0x0D id`のどれかになりそうなのだが実際naskを動かしてみるとそうではない…

```
OR      EAX,0x00000001  ; 6683c801
```