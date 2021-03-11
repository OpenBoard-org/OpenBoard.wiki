### Prepare your environment
#### Install git bash
* https://gitforwindows.org/

#### Install VS 2019 Community
* Download https://visualstudio.microsoft.com/fr/thank-you-downloading-visual-studio/?sku=Community&rel=16
* Choose Desktop Development in C++
* Then, mandatory, pick "MSVC v141 - VS 2017 C++ x64/x86 Build Tools (v14.16)"

#### Create an 'openboard' folder and download the sources in it
* Open git bash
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
git clone https://github.com/OpenBoard-org/OpenBoard-Importer.git
git clone https://github.com/OpenBoard-org/OpenBoard-ThirdParty.git
```

#### Install Qt
go to Qt downloads page and follow the instructions to download the opensource version of Qt

- https://www.qt.io/download-open-source
- at the bottom of the page, click on the "Download the Qt Online Installer" button
- on the next page, Qt chose automatically the version corresponding to your current OS, so be sure it is the version you want to download (for this example, "Qt Online Installer for Windows (64-bit)")
- click on the "Download" button


Follow the instructions (for this example, Qt is installed in C:\ and pick the <Qt_version> you want (for example 5.14.2), regarding that : 
- no need for Web Assembly, Android compilers or even sources so you can deactivate them to reduce the amount of data installed
- QtWebkit only provides packages for Qt 5.14 in their latest release, and you need to have the same version of Qt and QtWebkit. If you need another version, you'll have to compile QtWebkit by yourself.

For the rest of this tutorial, we supposed Qt is installed at "C:\Qt"


#### Install QtWebKit
Download QtWebKit :
- http://download.qt.io/snapshots/ci/qtwebkit/5.212/latest/qtwebkit/qtwebkit-Windows-Windows_10-MSVC2017-Windows-Windows_10-X86_64.7z
For this example, we choose the  binary
- Uncompress it. And copy the folders in your Qt path (in this example C:/Qt/5.14.2/msvc2017_64/)
- Accept to merge the folders.

#### Add qmake to environment variables
* Add qmake folder to environment variables :
    - search for "Environment Variables" on Windows searchbar, click on it.
    - click on the last button at the bottom of the page, called "environment variables"
    - on the "system variables" window, add the Qt bin folder - where qmake.exe, using msvc 2017, is located - to the `Path` variable  (for example "C:\Qt\5.14.2\msvc2017_64\bin")

#### Be sure to use the msvc 2017 compiler
* search for "Developer Command Prompt for VS 2019" on Windwos searchbar, click on it, and launch the following command (adapt to the path you set for VS 2019) :

```
C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Auxiliary\Build\vcvarsall.bat x64 -vcvars_ver=14.16
```

After this, you can verify that you correctly configured qmake and nmake by respectively taping `qmake -v` and `nmake/?`
these commands should show something like following : 

```
C:\Program Files (x86)\Microsoft Visual Studio\2019\Community>qmake -v
QMake version x.y
Using Qt version <Qt_version> in <path_to_your_Qt_folder>/<Qt_version>/msvc2017_64/lib

C:\Program Files (x86)\Microsoft Visual Studio\2019\Community>nmake /?
Microsoft (R) Program Maintenance Utility Version 14.16.27034.0
Copyright (C) Microsoft Corporation. Tous droits réservés.
```

### Compile OpenBoard
First, you need to compile the third-party libraries that OpenBoard is going to need.

Still in this Command Prompt, go to Openboard-ThirdParty's directory
``` 
# At the time this line is written, you need to place yourself in the dev-qt5.1x branch
# When 1.6.0 is released, you can avoid this part and compile from master branch
cd <path_to_openboard>
cd Openboard-ThirdParty
git checkout dev-qt5.1x
```

##### freetype
```
cd freetype
qmake freetype.pro
nmake
```

##### quazip
```
cd quazip
qmake quazip.pro
nmake
```

##### xpdf
```
cd xpdf
qmake xpdf.pro
nmake
```

Then, go to OpenBard's directory, and make sure you're on the right branch
```
# At the time this line is written, you need to place yourself in the dev-qt5.1x branch
# When 1.6.0 is released, you can avoid this part and compile from master branch
cd <path_to_openboard>
cd Openboard
git checkout dev-qt5.1x
```

Then, you can compile OpenBoard
```
qmake OpenBoard.pro
nmake
``` 

### Package OpenBoard
#### Install Inno Setup
* Download the installer of Inno Setup 6 => https://jrsoftware.org/download.php/is.exe
* Launch it and follow the instructions


#### Configure the packaging script
Go to : 
```
cd release_scripts\windows
```

Open release.win7.vc9.bat in your favourite text editor, and modify these lines to point to the correct locations :
```
#In our example
set QT_DIR=C:\Qt\5.14.2\msvc2017_64
 
#...
set INNO_EXE=%PROGRAMS_FILE_PATH%\Inno Setup 6\iscc.exe
 
```

#### Launch the packaging
```
release.win7.vc9.bat
```

Now, you should see your OpenBoard installer in `<path_to_openboard>/Openboard/install/windows>`