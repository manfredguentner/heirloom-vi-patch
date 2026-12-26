# Heirloom vi - Path and build hints

web:    https://ex-vi.sourceforge.net/

source: http://prdownloads.sourceforge.net/ex-vi/ex-050325.tar.bz2?download


```
bunzip ex-050325.tar.bz2
tar zvxf ex-050325.tar

cd ex-050325/
```

Test and the apply patch

```
patch -l -p1 --dry-run < expandtab.patch
patch -l -p1 < expandtab.patch
```

Build it (Testet only on x86_64 Debian/Devuan ans arm64 NetBSD)

On Debian/Devuan
```
make TERMLIB=ncurses CPPFLAGS="-D_XOPEN_SOURCE=700 -D_DEFAULT_SOURCE"
```

On NetBSD
```
make TERMLIB=curses CPPFLAGS="-D_XOPEN_SOURCE=700 -D_DEFAULT_SOURCE"
```


strip ex and test:

```
strip ex

ex -v

or

cp ex vi

vi

:set all 
```

Add `set expandtab` to your .exrc
