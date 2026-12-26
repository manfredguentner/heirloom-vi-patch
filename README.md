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

Build it (Testet only on x86_64 Debian/Devuan and arm64 NetBSD)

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

To get rid off the A,B,C,D by cursor keys in insert mode try this:
`printf 'set timeout\nmap! \033OA \033ka\nmap! \033OB \033ja\nmap! \033OC \033la\nmap! \033OD \033i\n' >> ~/.exrc`

or this

`printf 'set timeout\nmap! \033[A \033ka\nmap! \033[B \033ja\nmap! \033[C \033la\nmap! \033[D \033i\n' >> ~/.exrc`
