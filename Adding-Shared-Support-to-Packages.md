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

Before you commit the changes, always use these steps to check if the conversion process is correct. Here, I will use package libwebp as an example. Package libwebp contains four libraries: libwebp, libwebpdecoder, libwebpdemux, and libwebpmux.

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
./i686-w64-mingw32.static/lib/libwebp.a         <--- static
./i686-w64-mingw32.static/lib/libwebpdecoder.a  <--- static
./i686-w64-mingw32.static/lib/libwebpmux.a      <--- static
./i686-w64-mingw32.static/lib/libwebpdemux.a    <--- static
./i686-w64-mingw32.static/lib/libwebp.la
./i686-w64-mingw32.static/installed/libwebp
   ```

   Wrong build:
   ```
timothy_gu@ubuntu-lenovo:~/mxe/usr$ find -name *libwebp*
./i686-w64-mingw32.static/bin/libwebp-5.dll        <--- shared, WRONG
./i686-w64-mingw32.static/bin/libwebpdecoder-1.dll <--- shared, WRONG
./i686-w64-mingw32.static/bin/libwebpmux-1.dll     <--- shared, WRONG
./i686-w64-mingw32.static/bin/libwebpdemux-1.dll   <--- shared, WRONG
./i686-w64-mingw32.static/lib/libwebpdemux.la
./i686-w64-mingw32.static/lib/libwebpdecoder.la
./i686-w64-mingw32.static/lib/libwebpmux.la
./i686-w64-mingw32.static/lib/pkgconfig/libwebp.pc
./i686-w64-mingw32.static/lib/pkgconfig/libwebpdecoder.pc
./i686-w64-mingw32.static/lib/pkgconfig/libwebpmux.pc
./i686-w64-mingw32.static/lib/pkgconfig/libwebpdemux.pc
./i686-w64-mingw32.static/lib/libwebp.a         <--- static
./i686-w64-mingw32.static/lib/libwebpdecoder.a  <--- static
./i686-w64-mingw32.static/lib/libwebpmux.a      <--- static
./i686-w64-mingw32.static/lib/libwebpdemux.a    <--- static
./i686-w64-mingw32.static/lib/libwebp.dll.a         <--- shared import lib, WRONG
./i686-w64-mingw32.static/lib/libwebpdecoder.dll.a  <--- shared import lib, WRONG
./i686-w64-mingw32.static/lib/libwebpmux.dll.a      <--- shared import lib, WRONG
./i686-w64-mingw32.static/lib/libwebpdemux.dll.a    <--- shared import lib, WRONG
./i686-w64-mingw32.static/lib/libwebp.la
./i686-w64-mingw32.static/installed/libwebp
   ```

3. Make sure an import library (`.dll.a`) is built and installed to `lib/` in shared mode:

   E.g. correct build:

   ```
timothy_gu@ubuntu-lenovo:~/mxe/usr$ find -name *libwebp*
./i686-pc-mingw32.shared/lib/libwebpdemux.la
./i686-pc-mingw32.shared/lib/libwebpmux.dll.a      <--- import lib
./i686-pc-mingw32.shared/lib/libwebpdecoder.la
./i686-pc-mingw32.shared/lib/libwebpdecoder.dll.a  <--- import lib
./i686-pc-mingw32.shared/lib/libwebpmux.la
./i686-pc-mingw32.shared/lib/libwebpdemux.dll.a    <--- import lib
./i686-pc-mingw32.shared/lib/pkgconfig/libwebp.pc
./i686-pc-mingw32.shared/lib/pkgconfig/libwebpdecoder.pc
./i686-pc-mingw32.shared/lib/pkgconfig/libwebpmux.pc
./i686-pc-mingw32.shared/lib/pkgconfig/libwebpdemux.pc
./i686-pc-mingw32.shared/lib/libwebp.dll.a         <--- import lib
./i686-pc-mingw32.shared/lib/libwebp.la
./i686-pc-mingw32.shared/installed/libwebp
./i686-pc-mingw32.shared/bin/libwebpmux-1.dll
./i686-pc-mingw32.shared/bin/libwebpdemux-1.dll
./i686-pc-mingw32.shared/bin/libwebp-5.dll
./i686-pc-mingw32.shared/bin/libwebpdecoder-1.dll
   ```

   Wrong build:

   ```
timothy_gu@ubuntu-lenovo:~/mxe/usr$ find -name *libwebp*
./i686-pc-mingw32.shared/lib/libwebpdemux.la
./i686-pc-mingw32.shared/lib/libwebpdecoder.la
./i686-pc-mingw32.shared/lib/libwebpmux.la
./i686-pc-mingw32.shared/lib/pkgconfig/libwebp.pc
./i686-pc-mingw32.shared/lib/pkgconfig/libwebpdecoder.pc
./i686-pc-mingw32.shared/lib/pkgconfig/libwebpmux.pc
./i686-pc-mingw32.shared/lib/pkgconfig/libwebpdemux.pc
./i686-pc-mingw32.shared/lib/libwebp.la
./i686-pc-mingw32.shared/installed/libwebp
./i686-pc-mingw32.shared/bin/libwebpmux-1.dll     <--- only dll is there, no .dll.a in lib/
./i686-pc-mingw32.shared/bin/libwebpdemux-1.dll   <--- only dll is there, no .dll.a in lib/
./i686-pc-mingw32.shared/bin/libwebp-5.dll        <--- only dll is there, no .dll.a in lib/
./i686-pc-mingw32.shared/bin/libwebpdecoder-1.dll <--- only dll is there, no .dll.a in lib/
   ```

4. In share mode, check the dll's are installed to the standard directory (usr/TARGET/bin), and not lib/.

   E.g. correct build:

   ```
timothy_gu@ubuntu-lenovo:~/mxe/usr$ find -name *libwebp*
./i686-pc-mingw32.shared/lib/libwebpdemux.la
./i686-pc-mingw32.shared/lib/libwebpmux.dll.a      <--- import lib
./i686-pc-mingw32.shared/lib/libwebpdecoder.la
./i686-pc-mingw32.shared/lib/libwebpdecoder.dll.a  <--- import lib
./i686-pc-mingw32.shared/lib/libwebpmux.la
./i686-pc-mingw32.shared/lib/libwebpdemux.dll.a    <--- import lib
./i686-pc-mingw32.shared/lib/pkgconfig/libwebp.pc
./i686-pc-mingw32.shared/lib/pkgconfig/libwebpdecoder.pc
./i686-pc-mingw32.shared/lib/pkgconfig/libwebpmux.pc
./i686-pc-mingw32.shared/lib/pkgconfig/libwebpdemux.pc
./i686-pc-mingw32.shared/lib/libwebp.dll.a         <--- import lib
./i686-pc-mingw32.shared/lib/libwebp.la
./i686-pc-mingw32.shared/installed/libwebp
./i686-pc-mingw32.shared/bin/libwebpmux-1.dll      <--- DLL in bin/
./i686-pc-mingw32.shared/bin/libwebpdemux-1.dll    <--- DLL in bin/
./i686-pc-mingw32.shared/bin/libwebp-5.dll         <--- DLL in bin/
./i686-pc-mingw32.shared/bin/libwebpdecoder-1.dll  <--- DLL in bin/
   ```

   Wrong build:

   ```
timothy_gu@ubuntu-lenovo:~/mxe/usr$ find -name *libwebp*
./i686-pc-mingw32.shared/lib/libwebpdemux.la
./i686-pc-mingw32.shared/lib/libwebpmux.dll.a      <--- import lib
./i686-pc-mingw32.shared/lib/libwebpmux-1.dll      <--- DLL in lib/, WRONG
./i686-pc-mingw32.shared/lib/libwebpdecoder.la
./i686-pc-mingw32.shared/lib/libwebpdecoder.dll.a  <--- import lib
./i686-pc-mingw32.shared/lib/libwebpdecoder-1.dll  <--- DLL in lib/, WRONG
./i686-pc-mingw32.shared/lib/libwebpmux.la
./i686-pc-mingw32.shared/lib/libwebpdemux.dll.a    <--- import lib
./i686-pc-mingw32.shared/lib/libwebpdemux-1.dll    <--- DLL in lib/, WRONG
./i686-pc-mingw32.shared/lib/pkgconfig/libwebp.pc
./i686-pc-mingw32.shared/lib/pkgconfig/libwebpdecoder.pc
./i686-pc-mingw32.shared/lib/pkgconfig/libwebpmux.pc
./i686-pc-mingw32.shared/lib/pkgconfig/libwebpdemux.pc
./i686-pc-mingw32.shared/lib/libwebp.dll.a         <--- import lib
./i686-pc-mingw32.shared/lib/libwebp.la
./i686-pc-mingw32.shared/lib/libwebp-1.dll         <--- DLL in lib/, WRONG
./i686-pc-mingw32.shared/installed/libwebp
   ```