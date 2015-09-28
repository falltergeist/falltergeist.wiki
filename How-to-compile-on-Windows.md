## Clone Falltergeist
 * install Git or Git GUI like Sourcetree http://www.sourcetreeapp.com/
 * open SourceTree
 * File -> Clone
 * Select ```https://github.com/alexeevdv/falltergeist``` as source
 * Select ```[build_root]/source``` as destination
 * Click **Clone** 

## Install MinGW
 * Download mingw-w64 installer [download](http://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/installer/mingw-w64-install.exe/download)
 * Select mingw4.8+ with posix threads.
 * Run installation process.
 * Add ```<MinGW directory>/bin``` to your **%PATH%** system variable.

## OR Install MinGW via MSYS2
 * Follow installation instructions at http://msys2.github.io/
 * Run MSYS2 Shell from start menu
 * Install MinGW: `pacman -S mingw64/mingw-w64-x86_64-gcc mingw64/mingw-w64-x86_64-gdb` (if you use 32-bit version, you need "i686" instead of "x86_64" in all package names)
 * Install SDL: `pacman -S mingw64/mingw-w64-x86_64-SDL2 mingw64/mingw-w64-x86_64-SDL2_image mingw64/mingw-w64-x86_64-SDL2_mixer`
 * Install Luajit: `pacman -S mingw64/mingw-w64-x86_64-luajit-git`
 * After that, you need to point CMake to where all includes are: `-DCMAKE_INCLUDE_PATH="c:/msys64/mingw64"` (replace "c:/msys64" with path where you have installed msys2)

## Install CMake
 * Download latest CMake from  http://www.cmake.org/download/
 * Install CMake. Don't forget add CMake to **%PATH%**.

## Install libSDL
 * download SDL https://www.libsdl.org/release/SDL2-devel-2.0.3-mingw.tar.gz
 * download SDL_mixer https://www.libsdl.org/projects/SDL_mixer/release/SDL2_mixer-devel-2.0.0-mingw.tar.gz
 * download SDL_image https://www.libsdl.org/projects/SDL_image/release/SDL2_image-devel-2.0.0-mingw.tar.gz
 * unpack **i686-w64-mingw32** folder from archives to ```<build_root>/dependencies``` folder
 * you should get
   * [build_root]
     * dependencies
        * bin
        * lib
        * include

## Install ZLib
  * Download dev package here: http://win32builder.gnome.org/packages/3.6/zlib-dev_1.2.7-1_win32.zip
  * Unpack to ```<MinGW directory>```
  * OR build yourself:
  * download ZLib sources http://zlib.net/zlib-1.2.8.tar.gz
  * Unpack archive to temp folder, for example, [build_root]/zlib/src
  * Open CMake-gui
  * Select ```[build_root]/zlib/src``` as source directory
  * Select ```[build_root]/zlib/bin``` as binary directory
  * Click **Configure**
  * Select **MinGW makefiles** in combobox
  * Set variables:
    * INSTALL_BIN_DIR = ```[build_root]/dependencies/bin```
    * INSTALL_INC_DIR = ```[build_root]/dependencies/include```
    * INSTALL_LIB_DIR = ```[build_root]/dependencies/lib```
    * INSTALL_MAN_DIR = ```[build_root]/dependencies/share/man```
    * INSTALL_PKGCONFIG_DIR = ```[build_root]/dependencies/share/pkgconfig```
  * Click **Configure**
  * Click **Generate**
  * Go to ```[build_root]/zlib/bin``` directory
  * Execute ```mingw32-make```
  * Execute ```mingw32-make install``` 

## Create toolchain file
Create ```[build_root]/toolchain.txt``` file
```
SET(CMAKE_SYSTEM_NAME Windows)

SET(CMAKE_C_COMPILER   gcc.exe)
SET(CMAKE_CXX_COMPILER g++.exe)

SET(CMAKE_FIND_ROOT_PATH [ENTER YOUR BUILD_ROOT PATH]/dependencies)
list(APPEND CMAKE_PREFIX_PATH ${CMAKE_FIND_ROOT_PATH})

SET(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM BOTH)
SET(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY BOTH)
SET(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE BOTH)
```

## Compile Falltergeist
 * Open CMake-gui
 * Select ```[build_root]/source``` as source directory
 * Select ```[build_root]/build``` as binary directory
 * Click **Configure**
 * Select **MinGW makefiles** in combobox
 * Select **Specify toolchain file for crosscompiling**
 * Select toolchain file ```[build_root]/toolchain.txt```
 * Click **Generate**
 * Go to ```[build_root]/build``` directory
 * execute ```mingw32-make```

## Install falltergeist
 * create ```[build_root]/result``` directory
 * copy ```[build_root]/build/falltergeist.exe``` to ```[build_root]/result```
 * copy ```[build_root]/build/lib/libfalltergeist/libfalltergeist.dll``` to ```[build_root]/result```
 * copy ```[build_root]/source/data``` folder to ```[build_root]/result```
 * copy ```[build_root]/dependencies/bin``` folder to ```[build_root]/result```

## Get Fallout 2
For example you can buy Fallout at
   * [Steam](http://store.steampowered.com/agecheck/app/38410/)

## Copy critter.dat and master.dat
You should copy this files to the same directory as falltergeist.exe or to ```%APPDATA%/falltergeist```


