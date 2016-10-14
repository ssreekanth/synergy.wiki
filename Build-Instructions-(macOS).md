# Steps to build Synergy on macOS platform

**Prerequisites**

> Snow Leopard

* Install Qt 4.x using brew.
`brew install qt`

> Other macOS platforms

* Download Qt 5.2.1 from https://download.qt.io/archive/qt/5.2/5.2.1/qt-opensource-mac-x64-clang-5.2.1.dmg
* Install Qt from the above downloaded dmg. Make sure you set the install location to `/Developer/Qt5.2.1`
* Export PATH

 ```shell
export PATH=/Developer/Qt5.2.1/5.2.1/clang_64/bin:$PATH
```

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