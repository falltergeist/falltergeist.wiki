## Install CMake
 * Download latest CMake from  http://www.cmake.org/download/
 * Install CMake. Don't forget add CMake to **%PATH%** (installer will ask you about this).

## Install VisualStudio 2015 or 2017
 * Earlier versions are not supported!
 * You need C++ support.

## OR install MSYS2 (MinGW-64 build)
 * Download latest MSYS2 from https://www.msys2.org/
 * Install MSYS2
 * Run `<path_to_msys2_folder>\msys<32|64>\msys2_shell.bat`
 * Update the package database and core system packages: `pacman -Syu`
 * Repeat previous step until `pacman` says there are no packages to update
 * Install MinGW-64:
   * For 32-bit target run `pacman -S mingw-w64-i686-toolchain`
   * For 64-bit target run `pacman -S mingw-w64-x86_64-toolchain`
 * Install CMake:
   * For 32-bit target run `pacman -S mingw32/mingw-w64-i686-cmake`
   * For 64-bit target run `pacman -S mingw64/mingw-w64-x86_64-cmake`
 * Add path of MinGW-64 executables to **%PATH%**:
   * For 32-bit target add to **%PATH%** `<path_to_msys2_folder>\msys32\mingw32\bin`
   * For 64-bit target add to **%PATH%** `<path_to_msys2_folder>\msys64\mingw64\bin`

## Install any windows git client
  * https://git-for-windows.github.io/

## Clone Falltergeist
 * install Git or Git GUI like Sourcetree http://www.sourcetreeapp.com/
 * open SourceTree
 * File -> Clone
 * Select ```https://github.com/falltergeist/falltergeist``` as source
 * Select ```[build_root]/source``` as destination
 * Click **Clone** 

## Install dependencies via Conan
 * Install Conan via installer from https://www.conan.io/
 * Open "Developer Command Prompt for VS 2017/2015"
 * cd to your build directory (where `CMakeCache.txt` will be generated when you run CMake)
 * `conan install <project_root_path> -s arch=<x86|x86_64> -s build_type=<Debug|Release> --build=missing`
 * Repeat the above 2 steps for each build folder if you want to use several configurations (Visual Studio allows this)

## OR install dependencies manually
 * Go to [build_root] and create folders:
   * out/
   * ext/
     * SDL2/
         * lib/
     * glew/
         * lib/
     * glm/
         * include/

### SDL2
 * Go to https://www.libsdl.org/download-2.0.php and download Development libraries for VC++
 * Copy 'include' folder from downloaded archive to [build_root]/ext/SDL2/
 * Copy 'lib/[your_architecture]/*.lib' to [build_root]/ext/SDL2/lib/
 * Copy 'lib/[your_architecture]/*.dll' to [build_root]/out/

### SDL2_mixer
 * Go to https://www.libsdl.org/projects/SDL_mixer/ and download Development libraries for VC++
 * Copy 'include' folder from downloaded archive to [build_root]/ext/SDL2/
 * Copy 'lib/[your_architecture]/*.lib' to [build_root]/ext/SDL2/lib/
 * Copy 'lib/[your_architecture]/*.dll' to [build_root]/out/

### SDL2_image
 * Go to https://www.libsdl.org/projects/SDL_image/ and download Development libraries for VC++
 * Copy 'include' folder from downloaded archive to [build_root]/ext/SDL2/
 * Copy 'lib/[your_architecture]/*.lib' to [build_root]/ext/SDL2/lib/
 * Copy 'lib/[your_architecture]/*.dll' to [build_root]/out/

### GLEW
 * Go to http://glew.sourceforge.net/ and download Windows binaries
 * Copy 'include' folder from downloaded archive to [build_root]/ext/glew/
 * Copy 'lib/Release/[your_architecture]/*.lib' to [build_root]/ext/glew/lib/
 * Copy 'bin/Release/[your_architecture]/*.dll' to [build_root]/out/

### GLM
 * Go to https://github.com/g-truc/glm/releases and download latest zip-file
 * Copy 'glm' folder from downloaded archive to [build_root]/ext/glm/include/

### Zlib
Sadly, cmake searches for zlib in strange locations on windows. So you need to either provide cmake with path to zlib, or do this:
  * create 'zlib' folder in Program Files (depending on your arch)
  * Download zlib compiled DLL from http://zlib.net
  * Copy 'include' and 'lib' folders to %PROGRAMFILES%/zlib
  * Copy zlib1.dll from archive to [build_root]/out/ (overwriting, if needed)

## OR install dependencies via MSYS2 (MinGW-64 build)

 ### SDL2
   * For 32-bit target run `pacman -S mingw32/mingw-w64-i686-SDL2`
   * For 64-bit target run `pacman -S mingw64/mingw-w64-x86_64-SDL2`
 ### SDL2_mixer
   * For 32-bit target run `pacman -S mingw32/mingw-w64-i686-SDL2_mixer`
   * For 64-bit target run `pacman -S mingw64/mingw-w64-x86_64-SDL2_mixer`
 ### SDL2_image
   * For 32-bit target run `pacman -S mingw32/mingw-w64-i686-SDL2_image`
   * For 64-bit target run `pacman -S mingw64/mingw-w64-x86_64-SDL2_image`
 ### GLEW
   * For 32-bit target run `pacman -S mingw32/mingw-w64-i686-glew`
   * For 64-bit target run `pacman -S mingw64/mingw-w64-x86_64-glew`
 ###  GLM
   * For 32-bit target run `pacman -S mingw32/mingw-w64-i686-glm`
   * For 64-bit target run `pacman -S mingw64/mingw-w64-x86_64-glm`
 ### zlib
   * For 32-bit target run `pacman -S mingw32/mingw-w64-i686-zlib`
   * For 64-bit target run `pacman -S mingw64/mingw-w64-x86_64-zlib`

## Build using Visual Studio 2017
  * Open Visual Studio
  * File -> Open -> Folder, select Falltergeist project root, CMakeLists.txt should be automatically detected
  * Let Visual Studio generate CMakeCache
  * [OPTIONAL] if you want to use Conan to install dependencies, run `conan install ...` for each folder where CMakeCache.txt was generated. See section on Conan for details.
  * Select preferred configuration and use menu CMake -> "Install CMakeLists.txt"
  * You can customize build directories using CMakeSettings.json, generated by Visual Studio

## Build option #2
  * Create [build_root]/build folder
  * Run git-bash, or cmd.exe, or whatever, and go to [build_root]/build
  * run `cmake ..` (you only need to do this once, as Visual Studio will automatically re-run cmake for you every time you building project)
  * This should produce VS Solution and project files.
  * Open falltergeist.sln with Visual Studio and build (i recommend selecting Release build first).
  * Copy [build_root]/build/(Release|Debug)/falltergeist.exe to [build_root]/out/

## OR build using MinGW-64
  * Create [build_root]/build folder
  * Run git-bash, or cmd.exe, or whatever, and go to [build_root]/build
  * run `cmake .. -DCMAKE_BUILD_TYPE=<Debug|Release> -G "MinGW Makefiles"` (you only need to do this once)
  * This should produce Makefile and project files
  * run `mingw32-make`
  * Copy [build_root]/build/falltergeist.exe to [build_root]/out/

## Get Fallout 2
For example you can buy Fallout at
   * [Steam](http://store.steampowered.com/agecheck/app/38410/)

## Copy critter.dat and master.dat
You should copy this files to the same directory as falltergeist.exe or to ```%APPDATA%/falltergeist```

## Copy [build_root]/data to [build_root]/out/
## Run [build_root]/out/falltergeist


