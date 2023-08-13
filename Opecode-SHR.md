* [SAL/SAR/SHL/SHR命令（Shift）](https://web.archive.org/web/20200927184401/http://softwaretechnique.jp/OS_Development/Tips/IA32_Instructions/SAL.html)


  * SHR

```
0xD0 /5	SHR r/m8		r/m8を2で1回符号なし除算します※
0xD2 /5	SHR r/m8, CL		r/m8を2でCL回符号なし除算します※
0xC0 /5 ib	SHR r/m8, imm8	r/m8を2でimm8回符号なし除算します※
0xD1 /5	SHR r/m16		r/m16を2で1回符号なし除算します※
0xD3 /5	SHR r/m16, CL		r/m16を2でCL回符号なし除算します※
0xC1 /5 ib	SHR r/m16, imm8	r/m16を2でimm8回符号なし除算します※
0xD1 /5	SHR r/m32		r/m32を2で1回符号なし除算します※
0xD3 /5	SHR r/m32, CL		r/m32を2でCL回符号なし除算します※
0xC1 /5 ib	SHR r/m32, imm8	r/m32を2でimm8回符号なし除算します※
```