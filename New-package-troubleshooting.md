So you wrote your new `foo.mk` but discovered that it isn't working. This page will help you track down the causes of the problem and help you fix it.

## `undefined reference to '_imp__*'`

If your log shows **linking failures with undefined reference to `_imp__*` on static builds,** then you've come to the right place.

The log usually shows something like:

```
'i686-pc-mingw32.static-gcc' -W -Wall -Werror -std=c99 -pedantic './src/libmikmod-test.c' -o '/mxe/usr/i686-pc-mingw32.static/bin/test-libmikmod.exe' -lmikmod
/tmp/cckad1Ds.o:libmikmod-test.c:(.text+0xf): undefined reference to `_imp__MikMod_RegisterAllDrivers'
/tmp/cckad1Ds.o:libmikmod-test.c:(.text+0x1d): undefined reference to `_imp__MikMod_Init'
/tmp/cckad1Ds.o:libmikmod-test.c:(.text+0x24): undefined reference to `_imp__MikMod_Exit'
/mxe/usr/bin/i686-pc-mingw32.static-ld: /tmp/cckad1Ds.o: bad reloc address 0x20 in section `.eh_frame'
/mxe/usr/bin/i686-pc-mingw32.static-ld: final link failed: Invalid operation
```

Short answer: you have to get rid of the `__declspec(dllimport)` in the headers of the package somehow, either through a `sed` command or with a patch. See [a3b505c](https://github.com/mxe/mxe/commit/a3b505cc355af975c4c38704c6f0222b5d6569f9#commitcomment-7793749) for a milder approach of the problem, and 