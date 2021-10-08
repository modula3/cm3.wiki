A few notes on how to prepare a release for distribution.

## Binary releases

Starting from a complete install (i.e., `do-cm3-all.py buildship`), in `scripts/python` run

```shell
./make-dist.py
```

This will produce "min" and "all" tarballs in a temp directory, and on Debian based systems will also yield a DEB.  (On Windows with WiX, it should also produce an MSI, but I haven't tested.)  The DEB is more of a proof-of-concept at the moment, and not really of interest for distributing.

The binary releases are picky about using their specific version of GLIBC (on Linux), and are only usable on systems very similar to the build system.

N.B., it doesn't seem like starting from a "buildship" should matter, but in practice it seems to be required to produce a working distribution.  It's not a big hurdle, so I haven't really looked into it.

## Bootstrap releases

In `scripts/python` run

```shell
./boot1.py
```

This will produce a "boot" tarball in the current directory.  This bootstrap should build on any similar platform having the same tools that are available on the build system.

## C-only bootstrap releases

In `scripts/python` run

```shell
./boot1.py c
```

Then ignore the tarball.  Concatenate the generated files (from `boot1c.txt`) as

```shell
cat cm3-boot*/m3core.h cm3-boot*/*.cpp cm3-boot*/*.c cm3-boot*/cm3.d/*.cpp > cm3-boot-unix64le.cpp
```

Because some idiot [015d905](https://github.com/modula3/cm3/commit/015d90508b9f727ac58324f9a24be8059622e17c) injected C++ templates into the generated code, it is now necessary to edit `cm3-boot-unix64le.cpp` to remove duplicate definitions.  After this edit, the concatenated file should be usable on any system with the same architecture.

## Bootstrap (general)

The bootstrap process for new systems has two parts.

1. On the host system, `boot1.py` compiles the compiler to an intermediate representation that can be moved to the target system.
2. On the target system:
   1. the intermediate representation compiles (using `make` or the platform equivalent) to a standalone cm3 compiler with no supporting configuration or library files, then
   2. `boot2min.py` uses the standalone compiler to generate the necessary support files for a normally functioning compiler.

The bootstrap scripts both take an optional argument `c` to disable building the GCC backend.  This is useful both for reducing the size of the bootstrap and for allowing the bootstrap to run on systems not supported by the GCC backend.
