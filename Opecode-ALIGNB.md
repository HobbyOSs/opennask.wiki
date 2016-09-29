* ALIGNB

  * [tools/nask - hrb-wiki](http://hrb.osask.jp/wiki/?tools/nask)
```
ALIGNB ? は、 ALIGN ?, RESB 1 の省略形
```

* [ALIGN](https://stackoverflow.com/questions/11277652/what-is-the-meaning-of-align-an-the-start-of-a-section/11277804#11277804)

```
The ALIGN directive is accompanied by a number (X).
This number (X) must be a power of 2. That is 2, 4, 8, 16, and so on...

The directive allows you to enforce alignment of the instruction or data immediately after the directive, on a memory address that is a multiple of the value X.

The extra space, between the previous instruction/data and the one after the ALIGN directive, is padded with NULL instructions (or equivalent, such as MOV EAX,EAX) in the case of code segments, and NULLs in the case of data segments.

The number X, cannot not be greater than the default alignment of the segment in which the ALIGN directive is referenced. It must be less or equal to the default alignment of the segment. More on this to follow...
```