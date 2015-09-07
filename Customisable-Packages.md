This is a "blueprint" of customisable packages feature in MXE. Suggestions and implementations welcome.

## Goals
- User-defined CFLAGS etc.
- Threading, exception, and debug variants
- Other toolchain features (i.e. libgomp)
- Optional non-free section (i.e. AAC codecs)
- Minimal builds (i.e. removing Qt features, optimising for small size)
- Customisations to be persistent and kept under user's own version control
- Selection of alternate implementations (i.e. jpeg/libjpeg-turbo or lua/luajit)

## Related tickets:
See a list [here](https://github.com/mxe/mxe/issues?labels=package+customization&state=open)