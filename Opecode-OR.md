[OR命令（Logical Inclusive OR）](https://web.archive.org/web/20191230113032/http://softwaretechnique.jp/OS_Development/Tips/IA32_Instructions/OR.html)

* ここでは、`EAX`がアキュムレータなので、
  * `0x0C ib`, `0x0D iw`, `0x0D id`のどれかになりそうなのだが
  * 実際naskを動かしてみるとそうではない…
  * 何らかの理由で`0x83 /1 ib`が優先されている

```
OR      EAX,0x00000001  ; 6683c801
```