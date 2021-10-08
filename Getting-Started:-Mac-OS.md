MacOS releases are available in binary form for MacOS 11 and in bootstrap form for MacOS 10.

## Prerequisites

For a full system you will need to install [X11](https://www.xquartz.org/).  Using [Homebrew](https://brew.sh/):

```shell
brew install xquartz libxaw libxft
```

It is also possible to install a minimal system without X11.

To install a bootstrap or source release, you will need [Xcode](https://developer.apple.com/xcode/), available through the App store, and the command-line developer tools

```shell
xcode-select --install
```

The [MacPorts project](https://www.macports.org/install.php) has good instructions for setting up a development environment on MacOS.

## Binary installation

The binary install is fully self-contained, and can be used in-place.

```shell
cd $HOME
# For a full system, assuming X11.
wget https://github.com/modula3/cm3/releases/download/d5.11.3/cm3-all-AMD64_DARWIN-d5.11.3-Darwin20.6.0-20211007.tar.gz
# For a minimal system, without X11.
# wget https://github.com/modula3/cm3/releases/download/d5.11.3/cm3-min-AMD64_LINUX-d5.11.3-Linux4.15.0-20211008.tar.gz
tar xvf cm3-all-AMD64_DARWIN-d5.11.3-Darwin20.6.0-20211007.tar.gz
ln -s cm3-all-AMD64_DARWIN-d5.11.3-Darwin20.6.0-20211007 cm3
PATH=$HOME/cm3/bin:$PATH
```

## Bootstrap installation

Bootstrap builds a minimal compiler from an intermediate form, then builds a full system from source.

```shell
cd $HOME
mkdir -p cm3/bin
mkdir work
cd work
wget https://github.com/modula3/cm3/releases/download/d5.11.3/cm3-boot-AMD64_DARWIN-d5.11.3-20211007.tgz
tar zxf cm3-boot-AMD64_DARWIN-d5.11.3-20211007.tgz
cd cm3-boot-AMD64_DARWIN-d5.11.3-20211007
make
cp cm3 $HOME/cm3/bin
PATH=$HOME/cm3/bin:$PATH
cd $HOME/work
wget https://github.com/modula3/cm3/archive/refs/tags/d5.11.3.tar.gz
tar zxf d5.11.3.tar.gz
cd d5.11.3/scripts/python
./boot2min.py
./do-cm3-all.py buildship  # or ./do-cm3-min.py buildship
```
