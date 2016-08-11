### Qt5
Debug Builds
> `qtbase_CONFIGURE_OPTS=[-release | -debug-and-release | -debug]`

Toolchains with C++11 features (i.e. `*-w64-mingw32.static.posix`)
> `qtbase_CONFIGURE_OPTS='-no-sql-psql -no-sql-mysql'`

Windows XP Support
> `qtbase_CONFIGURE_OPTS='-no-sql-mysql'`

### Win32 Secure API
> `mingw-w64-headers_CONFIGURE_OPTS=--enable-secure-api`
