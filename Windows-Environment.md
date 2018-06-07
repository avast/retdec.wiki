## Introduction

This page shows how to set up an environment needed to build, install, and run RetDec or related projects on Microsoft Windows.

We use [MSYS2](http://www.msys2.org/) to provide Windows with necessary tools and libraries.

Notes:
* This is not the only way of setting up the environment. However, it is the only way that we have actually tested and used ourselves.
* At the moment, use of [Windows Subsystem for Linux](https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux) on Windows 10 to run RetDec is not supported (see [#85](https://github.com/avast-tl/retdec/issues/85)). You will have to uses MSYS2 or a similar environment.

## MSYS2 Installation and Configuration

* Download an MSYS2 installer according to your system:
  * 32-bit Windows: http://sourceforge.net/projects/msys2/files/Base/i686/msys2-i686-20150916.exe/download
  * 64-bit Windows: http://sourceforge.net/projects/msys2/files/Base/x86_64/msys2-x86_64-20150916.exe/download
* Run it.
* Do not change the default settings.
* Add the following paths to the system `Path` ([HOWTO](https://www.computerhope.com/issues/ch000549.htm)). If you already have Python installed, add the paths after the path to Python:
  * 32-bit MSYS2: `C:\msys32\usr\bin;C:\msys32\mingw32\bin`
  * 64-bit MSYS2: `C:\msys64\usr\bin;C:\msys64\mingw64\bin`
* If you are running Windows 10 with [Windows Subsystem for Linux](https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux) (WSL), ensure that you put the above path **before** the path to programs from WSL. Otherwise, you will get errors when running decompilations (see [#18](https://github.com/avast-tl/retdec/issues/18)).

## MSYS2 Update

After the installation, we recommend updating all MSYS2 packages.
* Open an MSYS2 terminal -- a shortcut should appear on your desktop after the installation.
* Run: `pacman --needed -Sy bash pacman pacman-mirrors msys2-runtime`
* Run: `pacman -Syu`

## Installation of Needed Packages

Open an MSYS2 terminal and according to the project's requirements, install all the needed packages.

### CMake

* 32-bit MSYS2: `pacman -S mingw-w64-i686-cmake`
* 64-bit MSYS2: `pacman -S mingw-w64-x86_64-cmake`

### Doxygen + Graphviz

* Doxygen: http://ftp.stack.nl/pub/users/dimitri/doxygen-1.8.13-setup.exe
* Graphviz: https://graphviz.gitlab.io/_pages/Download/windows/graphviz-2.38.msi

### GNU Bison and Flex

* `pacman -S bison flex`

### Additional Tools

Note: If you use 64-bit MSYS2 and the command below fails with errors, see [#30](https://github.com/avast-tl/retdec/issues/30) or the Troubleshooting section below for a workaround.

* `pacman -S tar upx bc wget`

You can also install additional applications if you want (e.g. `make`, `git`, `gdb`, `man`), but they are not necessary for running RetDec or related tools.

### Tools for regression tests

If you plan to run [regression tests](https://github.com/avast-tl/retdec-regression-tests-framework) you also need to following:
* 32-bit compiler: `pacman -S mingw-w64-i686-gcc`

## Troubleshooting

### When running 'pacman -S tar upx bc wget', I get errors of the form 'failed retrieving file from repo.msys2.org : Maximum file size exceeded'.

Unfortunately, this seems to be a [known bug](https://github.com/Alexpux/MSYS2-packages/issues/924) in MSYS2. As suggested in [#30](https://github.com/avast-tl/retdec/issues/30), the workaround is to download and install the offending package(s) manually.

### When running 'bash decompile.sh file.exe', I get weird errors, such as 'fileinfo: No such file or directory' or 'dirname: command not found'.

You are probably running Windows 10 with [Windows Subsystem for Linux](https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux) (WSL). You have to ensure that in your system `PATH`, the path to programs from MSYS2 is placed **before** the path to programs from WSL. For more details, see [#18](https://github.com/avast-tl/retdec/issues/18).
