MXE is trying to support as many shared packages as possible. For well-packaged upstream tarballs, this task is very easy; for more exotic build systems or those with bugs, you'll have to figure something out yourself.

Always try to build and see if the results are indeed shared.

## Autotools package with libtool

In most cases, you can simply change this (or something close to this):

```
--host='$(TARGET)' \
--build='$(BUILD)'
--prefix='$(PREFIX)/$(TARGET)' \
--disable-shared \
--enable-static
```

to

```
$(MXE_CONFIGURE_OPTS)
```

and you'll be fine.

## Pre-commit checklist

Before you commit the changes, always use these steps to check if the conversion process is correct.

1. Try building both shared and static to make sure no FTBFS occurs.
2. Make sure static build only has static libraries.
   E.g. correct build:

   ```
timothy_gu@ubuntu-lenovo:~/mxe/usr$ find -name *libwebp*
./i686-w64-mingw32.static/lib/libwebpdemux.la
./i686-w64-mingw32.static/lib/libwebpdecoder.la
./i686-w64-mingw32.static/lib/libwebpmux.la
./i686-w64-mingw32.static/lib/pkgconfig/libwebp.pc
./i686-w64-mingw32.static/lib/pkgconfig/libwebpdecoder.pc
./i686-w64-mingw32.static/lib/pkgconfig/libwebpmux.pc
./i686-w64-mingw32.static/lib/pkgconfig/libwebpdemux.pc
./i686-w64-mingw32.static/lib/libwebp.a
./i686-w64-mingw32.static/lib/libwebpdecoder.a
./i686-w64-mingw32.static/lib/libwebpmux.a
./i686-w64-mingw32.static/lib/libwebpdemux.a
./i686-w64-mingw32.static/lib/libwebp.la
./i686-w64-mingw32.static/installed/libwebp
   ```

3. Make sure an import library (.dll.a) is built:

   ```
   ```