Some temporary workarounds until proper fixes or support for features are implemented. Add these to existing `make` invocations or place them in `settings.mk` (removing quotes and adding newlines as appropriate).

**N.B.** disabling builds with `foo_BUILD=` only works from the command line

### Qt5
#### Debug Builds
Creates *d suffixed libs and pkg-config files.
> `qtbase_CONFIGURE_OPTS=[-debug-and-release | -debug]`

#### Windows XP Support
MySQL no longer supports WinXP (uses features not present in `msvcrt`)
> `qtbase_CONFIGURE_OPTS=-no-sql-mysql`

### Win32 Secure API
> `mingw-w64-headers_CONFIGURE_OPTS=--enable-secure-api`
