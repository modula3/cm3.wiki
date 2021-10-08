cm3 is a self-hosted compiler for Modula-3.  This means that you generally need cm3 to build cm3, so we make an effort to provide cm3 in a variety of forms.  The binary releases are fully-compiled and ready-to-use, so that is your best choice for getting started when one is available for your platform.  We also provide bootstrap releases that have been compiled to an intermediate form such as C or assembly, and these can be used to get started on platforms that do not have a binary release.  Finally, source releases can be used to upgrade an existing cm3 install.

## Prerequisites

The binary releases come in two flavors, a bare-bones system ("min") and a fully-featured system ("all").  "Min" does not have special requirements aside from the standard C library.  "All" can use X11 and OpenGL if they are available.  On Debian-derived systems, you will need to install `xorg` and `libglu1-mesa`.  On MacOS with Homebrew, install `xquartz`, `libxaw`, and `libxft`.

### Debian

```shell
sudo apt install xorg libglu1-mesa
```

### MacOS

```shell
brew install xquartz libxaw libxft
```

For bootstrap or source releases, you will need the corresponding development libraries only if you choose to build those features.

### Debian

```shell
sudo apt install xorg-dev libglu1-mesa-dev
```

## Binary releases

Binary releases are just tarballs, so they can be extracted anywhere and used in-place after being added to your path.  As an example (this example installs the latest binary release on Ubuntu-20.04, see the releases page for an appropriate binary for your platform):

```shell
cd $HOME
wget https://github.com/modula3/cm3/releases/download/d5.11.3/cm3-all-AMD64_LINUX-d5.11.3-Linux5.4.0-20211008.tar.gz
tar zxf cm3-all-AMD64_LINUX-d5.11.3-Linux5.4.0-20211008.tar.gz
ln -s cm3-all-AMD64_LINUX-d5.11.3-Linux5.4.0-20211008 cm3
PATH=$HOME/cm3/bin:$PATH
```

## Bootstrap releases

The bootstrap releases ("boot") come in two flavors.  Some are compiled to assembly (or mixed assembly and C), which are easier to use but more limited in their platform support, and there is also a bootstrap compiled only to C, which is harder to use but works on more platforms.  The bootstrap only installs a minimal compiler, so after installing the bootstrap you will need to install a source release to get a functioning system.

### Mixed assembly/C releases

These provide a tarball containing sources and a makefile.  You will need GNU make and your platform's native compiler.  Extract, make, and copy the resulting executable to the desired location.  Then proceed with a source release.  An example:

```shell
cd $HOME
mkdir -p cm3/bin
mkdir work
cd work
wget https://github.com/modula3/cm3/releases/download/d5.11.3/cm3-boot-AMD64_LINUX-d5.11.3-20211008.tgz
tar zxf cm3-boot-AMD64_LINUX-d5.11.3-20211008.tgz
cd cm3-boot-AMD64_LINUX-d5.11.3-20211008
make
cp cm3 $HOME/cm3/bin
PATH=$HOME/cm3/bin:$PATH
```

### C-only releases

```shell
cd $HOME
mkdir -p cm3/bin
mkdir work
cd work
wget https://github.com/modula3/cm3/releases/download/d5.11.3/cm3-boot-unix64le-d5.11.3-20211007.cpp.gz
gunzip cm3-boot-unix64le-d5.11.3-20211007.cpp.gz
g++ -g -pthread -o $HOME/cm3/bin/cm3 cm3-boot-unix64le-d5.11.3-20211007.cpp
PATH=$HOME/cm3/bin:$PATH
```

## Source releases

Source releases can be used to upgrade an existing system, or to install a new system after setting up a bootstrap compiler.  In addition to the earlier requirements, you will need python2 to run the build scripts.  Using the source distribution, you can produce systems that include the integrated GCC backend (this is the most mature compiler, for supported platforms) or you can produce systems that only use the C backend (less mature, but more widely applicable).  You can also choose between a full ("all") or minimal ("min") system.

Some notes:

* `boot2min.py` constructs a minimal system, assuming nothing but a bootstrap compiler.  Use `boot2min.py c` to build a system excluding the GCC backend.
* `do-cm3-all.py buildship` installs (builds and ships) a full system including all libraries, and will require the X11 development libraries described in the prerequisites.  `do-cm3-all.py buildship c` is the same, excluding the GCC backend.
* `do-cm3-min.py buildship` installs a smaller set of libraries, excluding those that depend on X11.  You can also run `do-cm3-min.py buildship c`.

### GCC systems

```shell
PATH=$HOME/cm3/bin:$PATH
mkdir work
cd work
wget https://github.com/modula3/cm3/archive/refs/tags/d5.11.3.tar.gz
tar zxf d5.11.3.tar.gz
cd d5.11.3/scripts/python
./boot2min.py
./do-cm3-all.py buildship  # or ./do-cm3-min.py buildship
```

### C-only systems

```shell
PATH=$HOME/cm3/bin:$PATH
mkdir work
cd work
wget https://github.com/modula3/cm3/archive/refs/tags/d5.11.3.tar.gz
tar zxf d5.11.3.tar.gz
cd d5.11.3/scripts/python
./boot2min.py c
./do-cm3-all.py buildship c  # or ./do-cm3-min.py buildship c
```

As a last step when installing a C-only system, you need to configure cm3 to prefer the C backend as a default.  Do this by adding the line `readonly M3_BACKEND_MODE = "C"` to the beginning your `cm3.cfg` (installed in the same `bin` directory as your compiler).

```shell
sed -e '1i/readonly M3_BACKEND_MODE = "C"/' -i $HOME/cm3/bin/cm3.cfg
```