* MinGWでのビルド方法

```
$ pacman -S git make mingw-w64-x86_64-cmake mingw-w64-x86_64-gcc
$ git clone https://github.com/HobbyOSs/opennask.git
$ mkdir build
$ cd build
$ cmake --debug-trycompile -DUSE_CPPUTEST=OFF -DCMAKE_INSTALL_PREFIX=/usr/x86_64-w64-mingw32 -G Ninja ..
$ make install
```