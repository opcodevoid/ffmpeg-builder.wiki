This page documents the instructions for setting up a Windows build using [MSYS2](http://msys2.github.io). First, you have to download and install MSYS2. Then run `msys2_shell.cmd` from your installation folder.

### Update the package database
```
pacman -Sy pacman
pacman -Syu
```
If needed, close the MSYS2 command prompt, and run it again to update the rest.
```
pacman -Su
```

### Install required tools
```
pacman -S yasm
pacman -S make
pacman -S autoconf automake
pacman -S diffutils
pacman -S patch
pacman -S git
pacman -S svn
pacman -S tar
pacman -S pkg-config
```

## Building with [MinGW-w64](http://mingw-w64.org) toolchain

If you plan to create a Windows build with a `mingw-msys` profile, you have to install the corresponding toolchain. `CMake` is only required for compiling the `x265` encoder.

### Install 32-bit toolchain
```
pacman -S mingw-w64-i686-gcc
pacman -S mingw-w64-i686-libtool
pacman -S mingw-w64-i686-cmake
```

### Install 64-bit toolchain
```
pacman -S mingw-w64-x86_64-gcc
pacman -S mingw-w64-x86_64-libtool
pacman -S mingw-w64-x86_64-cmake
```

## Building with [Visual Studio](https://www.visualstudio.com) toolchain

Download and install Visual Studio, preferably the newest version. Open the MSYS2 command prompt `msys2_shell.cmd` and run
```
which link.exe
```
If you see `/usr/bin/link.exe`, then you have either to remove or rename the link binary provided by MSYS2. To remove simply run
```
rm /usr/bin/link.exe
```
or rename by
```
mv /usr/bin/link.exe /usr/bin/link.exe.bak
```
