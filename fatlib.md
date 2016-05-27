## How to use fatlib

See: [fatlib &ndash; standalone FAT filesystem library](http://wizard.ae.krakow.pl/~jb/fatlib/)

* fat_open_virt
```
DRIVE *fat_open_virt(struct fat_dops *dops, void *priv, int rw)
```
仮想のimgファイルを作ってそこにデータを書き込める（はず）。

例) fat_open_virtの使用
```
static int im_read(void *priv, char *buf, long pos, int *len);

struct fat_dops dops = {
	read: im_read,
};

...

fat_open_virt(&dops, 0, 0);

static int im_read(void *priv, char *buf, long pos, int *len) {
  // 実装
}
```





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