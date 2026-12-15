### `readeld -d hello`:

An `RPATH` with a value of `ORIGIN` is present here, which instructs the dynamic linker to look for libraries in the same directory. Also my `libmessage.so` is labled as `(NEEDED)`

```Bash
Dynamic section at offset 0xd70 contains 30 entries:
  Tag        Type                         Name/Value
 0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
 0x000000000000000f (RPATH)              Library rpath: [$ORIGIN]

...

```

### `readelf -s hello`:

Here we can see that `print_message` is undefined 

```Bash
Symbol table '.dynsym' contains 10 entries:
   Num:    Value          Size Type    Bind   Vis      Ndx Name
     0: 0000000000000000     0 NOTYPE  LOCAL  DEFAULT  UND 
     1: 00000000000005d8     0 SECTION LOCAL  DEFAULT   10 .init
     2: 0000000000002000     0 SECTION LOCAL  DEFAULT   22 .data
     3: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND _[...]@GLIBC_2.34 (2)
     4: 0000000000000000     0 NOTYPE  WEAK   DEFAULT  UND _ITM_deregisterT[...]
     5: 0000000000000000     0 FUNC    WEAK   DEFAULT  UND _[...]@GLIBC_2.17 (3)
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
     7: 0000000000000000     0 NOTYPE  WEAK   DEFAULT  UND __gmon_start__
     8: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND abort@GLIBC_2.17 (3)
     9: 0000000000000000     0 NOTYPE  WEAK   DEFAULT  UND _ITM_registerTMC[...]

    ...

```

### `readelf -d libmessage.so`

`libc.so.6` is needed and `SONAME` of our library is also defined

```Bash
Dynamic section at offset 0xda8 contains 28 entries:
  Tag        Type                         Name/Value
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
 0x000000000000000e (SONAME)             Library soname: [libmessage.so]
 0x000000000000000c (INIT)               0x478
 0x000000000000000d (FINI)               0x5ec
 0x0000000000000019 (INIT_ARRAY)         0x1d98
 0x000000000000001b (INIT_ARRAYSZ)       8 (bytes)

```

### `readelf -s libmessage.so`

Here, the `print_message` is defined, whereas the `puts` (from `libc`) isn`t

```Bash
Symbol table '.dynsym' contains 9 entries:
   Num:    Value          Size Type    Bind   Vis      Ndx Name
     0: 0000000000000000     0 NOTYPE  LOCAL  DEFAULT  UND 
     1: 0000000000000478     0 SECTION LOCAL  DEFAULT    9 .init
     2: 0000000000002000     0 SECTION LOCAL  DEFAULT   20 .data
     3: 0000000000000000     0 NOTYPE  WEAK   DEFAULT  UND _ITM_deregisterT[...]
     4: 0000000000000000     0 FUNC    WEAK   DEFAULT  UND _[...]@GLIBC_2.17 (2)
     5: 0000000000000000     0 NOTYPE  WEAK   DEFAULT  UND __gmon_start__
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND puts@GLIBC_2.17 (2)
     7: 0000000000000000     0 NOTYPE  WEAK   DEFAULT  UND _ITM_registerTMC[...]
     8: 00000000000005e0    12 FUNC    GLOBAL DEFAULT   11 print_message

```