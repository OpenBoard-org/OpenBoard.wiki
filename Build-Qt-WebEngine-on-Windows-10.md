## Building Qt WebEngine from source

These instructions aim to make easier the building of Qt WebEngine libs (with proprietary codecs) from source.
I personally struggled a few days because of a lack of understanding of how some of the programs involved are working, but also because of some errors and poor explanations in the official documentations, that I also found poorly organized.

I thus felt the need to provide a readme to prevent anyone else loosing so much time, and hope this will help some people. 

---
## Let's Go ! 
### Install all the needed dependencies and tools
```
git bash
GPerf https://gnuwin32.sourceforge.net/downlinks/gperf.php
Python 2.7 https://www.python.org/ftp/python/2.7.18/python-2.7.18.amd64.msi
Bison http://downloads.sourceforge.net/gnuwin32/bison-2.4.1-setup.exe
Flex https://gnuwin32.sourceforge.net/downlinks/flex.php

```

### Download the source code
##### Clone the repository
Open git bash
```
git clone https://code.qt.io/cgit/qt/qtwebengine.git
# OR
git clone https://github.com/qt/qtwebengine.git
```

##### Choose the branch you want to build
```
cd qtwebengine
git checkout 5.15.12
```

##### Initialize the third party submodules (chromium, gn and ninja)
In the Qt wiki, we can read : "In case you cloned Qt WebEngine as a separate module from git, you might need to initialize out the src/3rdparty submodule that contains the Chromium and Ninja code: `cd qtwebengine git submodule update --init`". 
We are in this case, so we do it, but we add `--progress`option to have more output (useful when the operation can take an hour !).

```
cd qtwebengine #skip if already in
git submodule update --init --progress
```

### Install Qt
go to Qt downloads page and follow the instructions to download the opensource version of Qt

    https://www.qt.io/download-open-source
    at the bottom of the page, click on the "Download the Qt Online Installer" button
    on the next page, Qt chose automatically the version corresponding to your current OS, so be sure it is the version you want to download (for this example, "Qt Online Installer for Windows (64-bit)")
    click on the "Download" button

Follow the instructions (for this example, Qt is installed in C:\ and pick the <Qt_version> you want (for example 5.15.0), then select :

- [x] Desktop 64-bit
    
For the rest of this tutorial, we suppose Qt is installed at "C:\Qt"

### Check versions
To compare the packages you installed with the versions used when this documentation was written, check the versions of the programs installed.

Note that for now, Python 3 is not supported, so `python --version` must return a python 2 version (but we installed `python`, which installs the `pyhton-is-python2` package so it should be OK)

```
qmake -v
#output : QMake version 3.1
#output : Using Qt version 5.15.0 in /home/username/Qt/5.15.0/gcc_64/lib

python --version
#output : Python 2.7.18
```

### Configure Qt WebEngine
To pass Qt WebEngine config options to qmake, you have to add `--` to mark the end of the qmake options, and then pass your Qt WebEngine arguments.
In the following example, we add -proprietary-codecs option to support HTML5 players, Vimeo players, etc.

you can find all the options in the `configure.json` files located in the different directories of the Qt WebEngine repo.
For example : https://github.com/qt/qtwebengine/blob/dev/src/core/configure.json

Launch x64 Native Tools Prompt for VS 2019.

Be Careful ! It won't compile if your not with the x64 prompt. Don't use x86_64 Native Tools Prompt for VS 2019 ! 

```
cd qtwebengine #skip if already in
mkdir build
cd build
qmake .. -- -proprietary-codecs
```

### Build Qt WebEngine
This operation will take several hours even on a good PC. 

```
# To use all the procs
set CL=/MP
nmake
```

### Install Qt WebEngine 
Libraries, binaries, mkspecs, etc are moved to the Qt directory you used.
```
nmake install
```

## Done ! 

