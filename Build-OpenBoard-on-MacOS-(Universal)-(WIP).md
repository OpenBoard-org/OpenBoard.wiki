### ⚠️ Disclaimer ⚠️ 
These instructions work only for the coming version : OpenBoard 1.7. At the time you are reading, you need to place yourself on the `dev` branch (explained below). Universal building is not supported before Qt 5.15.10, which is for now only available with a commercial license. For now, these instructions are made to work with Qt 6, and were not tested with Qt 5.15.10.

### Prepare your environment
#### Install XCode
Install Xcode via Apple Store. Then, open a terminal and run the following command : 

```
xcode-select --install

sudo xcodebuild -license
```

#### Install MacPorts
Go to https://www.macports.org/install.php and pick the package corresponding to the version of your OS.

Once downloaded, double click on it and follow the instructions to install it. Then, go to your terminal and run : 

```
sudo port -v selfupdate
sudo port upgrade outdated
```

#### Install Qt
If you want to install another version of Qt, go to Qt downloads page and follow the instructions to download the opensource version of Qt

- https://www.qt.io/download-open-source
- at the bottom of the page, click on the "Download the Qt Online Installer" button
- on the next page, Qt chose automatically the version corresponding to your current OS, so be sure it is the version you want to download (for this example, "Qt Online Installer for Linux (64-bit)")
- click on the "Download" button

You need to add the right to your user to execute this file : 
```
#for this example, I had to execute the followings commands
cd
cd Downloads
chmod u+x qt-unified-linux-x64-3.1.1-online.run
# launch the installer (and follow the instructions) by executing this command :
./qt-unified-linux-x64-3.1.1-online.run
```

Follow the instructions and pick the <Qt_version> you want (for example 6.3.2). You'll need : 
* Desktop gcc 64-bit
* Qt Multimedia
* Qt Positioning
* Qt WebChannel
* Qt 5 Compatibility Module
* Qt Debug Information Files (recommended but not mandatory)


#### Add qmake to environment variables
Open `/etc/paths` in a text editor with administrator rights :
```bash
sudo nano /etc/paths
```
And add the following line (the location of the qmake binary, when installed with macports) : 
```
/opt/local/libexec/qt5/bin
```

#### Install OpenBoard's dependencies
At the time this wiki is written, installing the following libraries with `+universal` won't work, because of a boost issue. So we need to compile them by our own
##### Build boost universal 
```
git clone --recursive https://github.com/boostorg/boost.git
cd boost
git checkout develop # or whatever branch you want to use
```

Create a script called build.sh, containing this : 
```
#!/bin/sh

rm -rf arm64 x86_64 universal stage bin.v2
rm -f b2 project-config*
./bootstrap.sh cxxflags="-arch x86_64 -arch arm64" cflags="-arch x86_64 -arch arm64" linkflags="-arch x86_64 -arch arm64"
./b2 toolset=clang-darwin target-os=darwin architecture=arm abi=aapcs cxxflags="-arch arm64" cflags="-arch arm64" linkflags="-arch arm64" -a
mkdir -p arm64 && cp stage/lib/*.dylib arm64
./b2 toolset=clang-darwin target-os=darwin architecture=x86 cxxflags="-arch x86_64" cflags="-arch x86_64" linkflags="-arch x86_64" abi=sysv binary-format=mach-o -a
mkdir x86_64 && cp stage/lib/*.dylib x86_64
mkdir universal
for dylib in arm64/*; do 
  lipo -create -arch arm64 $dylib -arch x86_64 x86_64/$(basename $dylib) -output universal/$(basename $dylib); 
done
for dylib in universal/*; do
  lipo $dylib -info;
done

```

Launch it.

```
sudo ./build.sh
```


##### Build Poppler universal
```
git clone https://github.com/freedesktop/poppler.git

cd poppler
mkdir build
cd build

cmake .. -DCMAKE_OSX_ARCHITECTURES="x86_64;arm64" -DCMAKE_INSTALL_PREFIX=/opt/local -DCMAKE_INSTALL_NAME_DIR=/opt/local/lib -DENABLE_UNSTABLE_API_ABI_HEADERS=ON
make -j8
sudo make install 
```

##### Build Quazip universal

```
cmake .. -DCMAKE_OSX_ARCHITECTURES="x86_64;arm64" -DQUAZIP_QT_MAJOR_VERSION=6 -DCMAKE_INSTALL_PREFIX=/opt/local -DCMAKE_INSTALL_NAME_DIR=/opt/local/lib
make
sudo make install
```

### Download OpenBoard sources
```
# place yourself in the directory you want 
# (in this example at user's home directory)
cd

# create the folder
mkdir openboard

# enter in it
cd openboard

# Download OpenBoard sources
git clone https://github.com/OpenBoard-org/OpenBoard.git

# place yourself on the dev branch
cd OpenBoard
git checkout dev
```

### Compile OpenBoard
Then, go to OpenBard's directory
```
cd <path_to_openboard>
cd Openboard
```

Open the OpenBoard.pro file, and edit it as following : 
```
# For universal builds
# QMAKE_APPLE_DEVICE_ARCHS="x86_64 arm64" <-- uncomment
QMAKE_APPLE_DEVICE_ARCHS = arm64 <-- comment
```

Thus, Qt will build OpenBoard as a universal binary.

You can now compile OpenBoard : 
```
qmake OpenBoard.pro
make
``` 

### Package OpenBoard

Go the the `release_scripts` directory : 
```
cd release_scripts/osx
```

#### Edit qmake path in build.sh and package.sh
Now, we need to edit the scripts to define where qmake is located. Open build.sh and package.sh and change the value of `BASE_QT_DIR` to : 
```
BASE_QT_DIR=/opt/local/libexec/qt5
```

#### Execute the scripts
When you want to package a new version of OpenBoard, you have 4 scripts to execute, to create a fully built, packaged, signed and notarized application. Note that you need an Apple developer account to sign and notarize your app.  : 


```
sudo ./build.sh
sudo ./codesign.sh "Developer ID Application : ..." # <= you need to replace the parameter by your own certificate
sudo ./package.sh
sudo ./notarize.sh "emailUsedForYourAppleDevAccount@email.com"
```

Now, you should see your OpenBoard installer in `<path_to_openboard>/Openboard/install/macos>`

