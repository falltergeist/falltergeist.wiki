## Install CMake
 * Download latest CMake from  http://www.cmake.org/download/
 * Install CMake. Don't forget add CMake to **%PATH%** (installer will ask you about this).

## Install VisualStudio 2015
 * Earlier versions are not supported!
 * You need C++ support.

## Install any windows git client
  * https://git-for-windows.github.io/

## Clone Falltergeist
 * install Git or Git GUI like Sourcetree http://www.sourcetreeapp.com/
 * open SourceTree
 * File -> Clone
 * Select ```https://github.com/falltergeist/falltergeist``` as source
 * Select ```[build_root]/source``` as destination
 * Click **Clone** 

## Install deps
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

## Building
  * Create [build_root]/build folder
  * Run git-bash, or cmd.exe, or whatever, and go to [build_root]/build
  * run `cmake ..` (you only need to do this once, as Visual Studio will automatically re-run cmake for you every time you building project)
  * This should produce VS Solution and project files.
  * Open falltergeist.sln with Visual Studio and build (i recommend selecting Release build first).
  * Copy [build_root]/build/(Release|Debug)/falltergeist.exe to [build_root]/out/

## Get Fallout 2
For example you can buy Fallout at
   * [Steam](http://store.steampowered.com/agecheck/app/38410/)

## Copy critter.dat and master.dat
You should copy this files to the same directory as falltergeist.exe or to ```%APPDATA%/falltergeist```

## Copy [build_root]/data to [build_root]/out/
## Run [build_root]/out/falltergeist


