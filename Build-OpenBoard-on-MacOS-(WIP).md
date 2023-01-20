### Prepare your environment
#### Install git

#### Install XCode

#### Install MacPorts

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


#### Add qmake to environment variables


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