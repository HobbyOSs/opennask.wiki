* [OUT命令（Output to Port）](https://web.archive.org/web/20200129075932/http://softwaretechnique.jp/OS_Development/Tips/IA32_Instructions/OUT.html)

まだ簡単なほう

```
0xE6 ib	OUT imm8, AL	ALのバイト値をI/Oポートアドレスimm8に出力します
0xE7 ib	OUT imm8, AX	AXのワード値をI/Oポートアドレスimm8に出力します
0xE7 ib	OUT imm8, EAX	EAXのダブルワード値をI/Oポートアドレスimm8に出力します
0xEE	OUT DX, AL	ALのバイト値をDXの値にあるI/Oポートアドレスに出力します
0xEF	OUT DX, AX	AXのワード値をDXの値にあるI/Oポートアドレスに出力します
0xEF	OUT DX, EAX	EAXのダブルワード値をDXの値にあるI/Oポートアドレスに出力します
```