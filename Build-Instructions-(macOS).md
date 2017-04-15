# Steps to build Synergy on macOS platform

**Prerequisites**

1. Install cmake. `brew install cmake`
2. Install Qt -

  * On macOS 10.6,
    * Download Qt 4.8.7 from https://download.qt.io/official_releases/qt/4.8/4.8.7/qt-opensource-mac-4.8.7.dmg and install from it.

  * On macOS 10.7 and later platforms, 
    * Download Qt 5.2.1 from https://download.qt.io/archive/qt/5.2/5.2.1/qt-opensource-mac-x64-clang-5.2.1.dmg
    * Install Qt from the above downloaded dmg. Make sure you set the install location to `/Developer/Qt5.2.1`
    * Export PATH. `export PATH=/Developer/Qt5.2.1/5.2.1/clang_64/bin:$PATH`

3. Download MacOS SDKs from [here](https://github.com/AaronWallace/MacOSX_SDKs) and copy them under `/Developer/SDKs`

**Build Instructions**

* Cleanup existing build cache and cmake cache.
 ```shell
./hm.sh reset
```

* Configure cmake. Pass the correct mac-sdk argument value. For example below, mac-sdk is set to 10.6.
 ```shell
./hm.sh conf -g 2 -r --mac-sdk 10.6 --mac-identity test
```

* Build Synergy application
 ```shell
./hm.sh build
```

* Package application into DMG
 ```shell
./hm.sh package mac
```

* To clean obj files
 ```shell
./hm.sh clean
```