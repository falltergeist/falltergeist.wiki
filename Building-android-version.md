First of all, android buildsystem works only under linux for now.

1. Install android SDK and do 
    `export ANDROID_HOME=<path_to_sdk>`

2. Install Crystax Android NDK (original NDK unsupported) and add it to your $PATH
3. Make sure you have ant and ndk-build in you path!
4. 
```
    mkdir build
    cd build
    cmake ..
    make apk
```
This should produce apk in current dir. Please, check buildlog for errors.

You'll need to copy .dat files, data/ directory and music (to data/sound/music/) 
to any of the following locations on device: 
```
    /sdcard/falltergeist
    /mnt/extSdCard/falltergeist
    /mnt/sdcard/falltergeist
    /storage/sdcard0/falltergeist
    /storage/sdcard1/falltergeist
    /storage/extSdCard/falltergeist
```