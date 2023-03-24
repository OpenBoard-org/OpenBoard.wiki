### ⚠️ Disclaimer ⚠️ 
These instructions work only for the upcoming version : OpenBoard 1.7. At the time you are reading, you need to place yourself on the `dev` branch (explained below). If you want to build OpenBoard 1.6.4, you'll need to install QtWebKit instead of QtWebEngine, but we strongly recommend you to use the QtWebEngine library and the `dev` branch instead. If you still want to build OpenBoard 1.6.4, please refer to the instructions written for Ubuntu 20.04 : [click here](https://github.com/OpenBoard-org/OpenBoard/wiki/Build-OpenBoard-on-Ubuntu-20.04)

### Prepare your environment
#### Install git
```
sudo apt install git
```

#### Create an 'openboard' folder and download the sources in it
```
# place yourself in the directory you want 
# (in this example at user's home directory)
cd

# create the folder
mkdir openboard

# enter in it
cd openboard

# download openboard sources
git clone https://github.com/OpenBoard-org/OpenBoard.git
```

#### Install Qt
##### Install Ubuntu's default version of Qt (Qt 5.15.3)
If you want to install another version of Qt, please refer to [this section](#install-another-version-of-qt)
```
sudo apt install qtcreator qtbase5-dev qt5-qmake
```

**Important Note** : Qt Creator is Qt's IDE. It is not mandatory. If you want to use another one, you don't need to install it.

#### Configure qtchooser/qmake
```
sudo apt install qtchooser
```

If you installed Ubuntu's default Qt binaries : 
```
echo "/usr/lib/x86_64-linux-gnu/qt5/bin/" >> default.conf
echo "/usr/lib/x86_64-linux-gnu/qt5/lib/" >> default.conf
```

If you installed another version of Qt : 
```
#replace the <path_to_your_Qt_folder> by the correct value (for example, "/home/dev/Qt")
#replace the <Qt_version> by the correct value (for example, "5.15.2")
echo "<path_to_your_Qt_folder>/<Qt_version>/gcc_64/bin/" >> default.conf
echo "<path_to_your_Qt_folder>/<Qt_version>/gcc_64/lib/" >> default.conf
```

Finally, move it to the qtchooser directory : 
```
sudo mv default.conf /usr/lib/x86_64-linux-gnu/qtchooser/
```

After this, you can verify that you correctly configured qmake by taping `qmake -v`
this command should result on : 

```
QMake version x.y
Using Qt version <Qt_version> in <path_to_your_Qt_folder>/<Qt_version>/gcc_64/lib
```

#### Install needed packages
```
# Informational list of build-essential packages
sudo apt install build-essential

# free implementation of the OpenGL API -- GLX development files
sudo apt install libgl1-mesa-dev

# generic font configuration library - runtime
sudo apt install libfontconfig1 

# Secure Sockets Layer toolkit - development files
sudo apt install libssl-dev

# PDF rendering library -- development files
sudo apt install libpoppler-dev

# PDF rendering library -- development files (CPP interface)
sudo apt install libpoppler-cpp-dev

# PDF rendering library -- private development files
sudo apt install  libpoppler-private-dev

# ffmpeg libraries and associated dependencies
sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libpaper-dev libva-dev libxcb-shm0-dev libasound2-dev libx264-dev libvpx-dev libvorbis-dev  libtheora-dev li
bmp3lame-dev libsdl1.2-dev libopus-dev  libfdk-aac-dev libass-dev liblzma-dev libbz2-dev

# C++ wrapper for ZIP/UNZIP (development files)
sudo apt install libquazip5-dev

# X C Binding, shape extension, development files
sudo apt install libxcb-shape0-dev

# X C Binding, xfixes extension, development files
sudo apt install libxcb-xfixes0-dev
```

### Compile OpenBoard
``` 
cd <path_to_openboard>
cd Openboard
```

Then, you can compile OpenBoard
```
qmake OpenBoard.pro
make
``` 

### Package OpenBoard
```
cd release_scripts
cd linux
```

First, open build.sh in your favourite text editor, and modify this line point to the correct Qt path :
```
 QT_PATH="<path_to_your_Qt_folder>/<Qt_version>/gcc_64"
```

Then, launch the build
```
sudo ./build.sh
```

Modify package.sh the same way : Go to Qt downloads page and follow the instructions to download the opensource version of Qt

https://www.qt.io/download-open-source
at the bottom of the page, click on the "Download the Qt Online Installer" button
on the next page, Qt chose automatically the version corresponding to your current OS, so be sure it is the version you want to download (for this example, "Qt Online Installer for Linux (64-bit)")
click on the "Download" button
```
QT_PATH="<path_to_your_Qt_folder>/<Qt_version>/gcc_64"
```
Finally, launch the packaging
```
sudo ./package.sh
```

Now, you should see your OpenBoard package in `<path_to_openboard>/Openboard/install/linux>`

Well done !


--------------------------------
##### Install another version of Qt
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
* Qt WebEngine
* Qt Positioning
* Qt WebChannel
* Qt 5 Compatibility Module (for Qt 6 only)
* Qt Debug Information Files (recommended but not mandatory)


**Important note** : The QtWebEngine binary provided by Qt does not come with proprietary codecs enabled, which means that you won't be able to play videos using a proprietary codec for sound or video. Some major video platforms like Vimeo and PeerTube won't work. 

When you successfully installed Qt, go back to [this section](#configure-qtchooserqmake)

