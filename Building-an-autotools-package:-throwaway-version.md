Throwaway build to see how MXE works before setting up permanently

### Fetch MXE
```
export MXE_DIR=~/tmp/mxe
rm -rf $MXE_DIR
git clone --depth 1 --branch master https://github.com/mxe/mxe.git $MXE_DIR
```
**Optional** build set of native tools that sometimes have version issues (i.e. autotools)
```
make -C $MXE_DIR build-requirements
```
### Build cross compiler and required libraries
```
export MXE_TARGETS='i686-pc-mingw32.static i686-pc-mingw32.shared'
make -C $MXE_DIR MXE_TARGETS="$MXE_TARGETS" curl pthreads
```
### [Read the docs while you wait](http://htmlpreview.github.io/?https://raw.github.com/mxe/mxe/master/index.html#tutorial)
There is also a copy in `$MXE_DIR/index.html`

### Create repeatable environment
```
unset `env | \
    grep -vi '^EDITOR=\|^HOME=\|^LANG=\|MXE\|^PATH=' | \
    grep -vi 'PKG_CONFIG\|PROXY\|^PS1=\|^TERM=' | \
    cut -d '=' -f1 | tr '\n' ' '`
```
### Fetch and build cgminer
```
export PATH=$MXE_DIR/usr/bin:$PATH
export CGMINER_DIR=~/tmp/cgminer
rm -rf $CGMINER_DIR
git clone --depth 1 --branch master https://github.com/ckolivas/cgminer.git $CGMINER_DIR
cd $CGMINER_DIR && autoreconf -fi

for tgt in $MXE_TARGETS; do \
    rm -rf $CGMINER_DIR.$tgt && \
    mkdir $CGMINER_DIR.$tgt && \
    cd $CGMINER_DIR.$tgt && \
    $CGMINER_DIR/configure \
    --host=$tgt \
    --enable-avalon \
    `[[ $tgt =~ static ]] && echo CFLAGS=-DCURL_STATICLIB` && \
    make; \
done
```
**Confirm the newly built executables**
```
file $CGMINER_DIR*/cgminer.exe | sed "s,$CGMINER_DIR\.,,"
```