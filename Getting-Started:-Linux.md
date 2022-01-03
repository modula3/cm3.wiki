Download the [latest release](https://github.com/modula3/cm3/releases/download/d5.11.4/cm3-dist-AMD64_LINUX-d5.11.4.tar.xz).  The `AMD64_LINUX` installer works for any 64-bit little-endian Unix.

See [[Getting Started]] for context and background information.

## Prerequisites

The installer requires Python 3, CMake, and a C++ compiler.

```shell
# Arch
sudo pacman -S base-devel cmake

# Debian
sudo apt-get install build-essential cmake python3

# Fedora
sudo dnf group install "Development Libraries" "Development Tools"
sudo dnf install cmake

# Gentoo
sudo emerge cmake
```


## Optional prerequisites

To build a full system including the UI libraries, you must install X11 and OpenGL.

```shell
# Arch
sudo pacman -S glu mesa xorg-server-devel

# Debian
sudo apt-get install libglu1-mesa-dev xorg-dev

# Fedora
sudo dnf install libXaw-devel libXft-devel mesa-libGLU-devel

# Gentoo
sudo emerge mesa
```

## AARCH64

The installer sometimes fails to correctly identify AARCH64 systems.  If this is causing you problems, try adding `--target ARM64_LINUX` to the install command.  For more information see https://github.com/modula3/cm3/wiki/Getting-Started#targets


## Headless install

The default install doesn't try to build the UI libraries.

```shell
curl -LO https://github.com/modula3/cm3/releases/download/d5.11.4/cm3-dist-AMD64_LINUX-d5.11.4.tar.xz
tar xf cm3-dist-AMD64_LINUX-d5.11.4.tar.xz
mkdir build
cd build
../cm3-dist-AMD64_LINUX-d5.11.4/scripts/concierge.py install --prefix $HOME/cm3
PATH=$HOME/cm3/bin:$PATH
```


## Full install

Specify "all" to build the UI libraries.

```shell
curl -LO https://github.com/modula3/cm3/releases/download/d5.11.4/cm3-dist-AMD64_LINUX-d5.11.4.tar.xz
tar xf cm3-dist-AMD64_LINUX-d5.11.4.tar.xz
mkdir build
cd build
../cm3-dist-AMD64_LINUX-d5.11.4/scripts/concierge.py install --prefix $HOME/cm3 all
PATH=$HOME/cm3/bin:$PATH
```


## Next Steps

- Try the [tutorial](https://modula3.github.io/cm3/tutorial/m3/m3_toc.html).
- There is a directory of examples included in the download.  Also available [online](https://github.com/modula3/cm3/tree/master/examples).
- Review the CM3 [documentation](https://modula3.github.io/cm3/), in particular:
  - [interface documentation](https://modula3.github.io/cm3/help/interfaces.html) for the included libraries, and
  - historical Modula-3 [books and papers](https://modula3.github.io/cm3/help/bib.html).
- Visit the Modula-3 [homepage](https://modula3.github.io/).
