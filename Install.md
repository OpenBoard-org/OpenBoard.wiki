# Installing OpenBoard

## From binaries
Binary packages are provided for Windows (7+), OS X (10.9+) and Ubuntu (14.04 and 16.04).


#### Ubuntu 14.04 specifics

OpenBoard v1.3 requires Qt 5.5, which is not provided by the default Ubuntu repositories. It is however provided by the [beineri PPA](https://launchpad.net/~beineri). Before installing OpenBoard, simply run the following commands to install Qt:

    sudo add-apt-repository ppa:beineri/opt-qt551-trusty
    sudo apt-get update
    sudo apt-get install qt-latest


## From source

#### OpenBoard-ThirdParty
The third party libs, from the OpenBoard-ThirdParty repository, must be built first. Each library has build instructions for all three platforms. Note that if you try to compile them with QtCreator, the default build directory proposed by QtCreator is outside the source directory. But OpenBoard expects to find the binaries in LIB_DIR/build, so make sure to set the build directory accordingly.

#### OpenBoard
OpenBoard can be compiled with qmake, either in QtCreator or on the command line like so:

    qmake OpenBoard.pro -spec=macx-clang
    make

(Replace macx-clang with linux-g++ or win32, depening on your platform.)


#### Building on Windows
There are several points to take into account when developing on Windows. As the code was developed for the MSVC compiler, and tested to work with msvc2010, make sure to install the corresponding Qt version. Visual Studio C++ 2010 is also required.

The third-party libraries (xpdf, freetype and quazip) must be built in the same mode (release or debug) as the main OpenBoard application -- MSVC doesn't like linking a 'release' build with a 'debug' one.

#### Building on Linux
Requires Qt5.5 built against gstreamer 1.0. It is recommended to use the packages provided at the beineri PPA (as described above), or compile Qt from source with the flag `-gstreamer 1.0`

Building without this flag will make it impossible to play media files. This is due to two Qt libraries (multimedia and webkit) being built against two different versions of gstreamer, resulting in run-time conflicts.