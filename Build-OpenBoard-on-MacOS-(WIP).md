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
```
sudo port install qt5
sudo port install qt5-qtwebengine
```

#### Add qmake to environment variables
Open `/etc/paths` in a text editor with administrator rights :
```bash
sudo nano /etc/paths
```
And add the following line (the location of the qmake binary, when installed with macports) : 
```
/opt/local/libexec/qt5/bin
```

### Compile OpenBoard
Then, go to OpenBard's directory
```
cd <path_to_openboard>
cd Openboard
```

You can compile OpenBoard
```
qmake OpenBoard.pro
make
``` 

### Package OpenBoard

Now, you should see your OpenBoard installer in `<path_to_openboard>/Openboard/install/macos>`