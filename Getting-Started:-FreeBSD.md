Installing on FreeBSD is very similar to installing on [[Linux|Getting Started: Linux]] or [[MacOS|Getting Started: Mac OS]].

- Like MacOS, you need to explicitly use GNU tar (`pkg install gtar`).
- You need to update the FreeBSD system definition `m3-sys/cminstall/src/config-no-install/AMD64_FREEBSD` to not default to `g++`, as in the `sed` command below.
- You need to explicitly state the target (`--target AMD64_FREEBSD`) because it is not correctly detected.

With those changes, FreeBSD installs, runs, and (mostly) passes the compiler test suite.

```csh
wget https://github.com/modula3/cm3/releases/download/d5.11.4/cm3-dist-AMD64_LINUX-d5.11.4.tar.xz
gtar Jxf cm3-dist-AMD64_LINUX-d5.11.4.tar.xz
sed -i -e 's/^SYSTEM_CC.*/SYSTEM_CC = "c++ -fPIC"/' cm3-dist-AMD64_LINUX-d5.11.4/m3-sys/cminstall/src/config-no-install/AMD64_FREEBSD
mkdir build
cd build
../cm3-dist-AMD64_LINUX-d5.11.4/scripts/concierge.py install --prefix $HOME/cm3 --target AMD64_FREEBSD
set path = ($HOME/cm3/bin $path)
```
