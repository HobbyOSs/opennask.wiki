## How to use fatlib

See: [fatlib &ndash; standalone FAT filesystem library](http://wizard.ae.krakow.pl/~jb/fatlib/)

* fat_open_virt
```
DRIVE *fat_open_virt(struct fat_dops *dops, void *priv, int rw)
```
仮想のimgファイルを作ってそこにデータを書き込める（はず）。


* fat_open_image
```
DRIVE *fat_open_image(const char *path, int rw)
```
実際のimgファイルを読んでそこにデータを書き込める（はず）。

* fat_drive_close
```
void fat_drive_close(DRIVE*)
```
`DRIVE*` をクローズする