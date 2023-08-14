* [IN命令（Input from Port）](https://web.archive.org/web/20200128134146/http://softwaretechnique.jp/OS_Development/Tips/IA32_Instructions/IN.html)

```
0xE4 ib | IN AL, imm8 | I/Oポートアドレスimm8からALにバイトを入力します
0xE5 ib | IN AX, imm8 | I/Oポートアドレスimm8からAXにワードを入力します
0xE5 ib | IN EAX, imm8 | I/Oポートアドレスimm8からEAXにダブルワードを入力します
0xEC | IN AL, DX | DXで指定するI/OポートアドレスからALにバイトを入力します
0xED | IN AX, DX | DXで指定するI/OポートアドレスからAXにワードを入力します
0xED | IN EAX, DX | DXで指定するI/OポートアドレスからEAXにダブルワードを入力します
```