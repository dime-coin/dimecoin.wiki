### Ubuntu Binary installation
[dimecoin-qt-1.10.0.1-ubuntu.tar.gz](https://github.com/dime-coin/dimecoin/releases/download/1.10.0.1/dimecoin-qt-1.10.0.1-ubuntu.tar.gz)

If you want to build this release check out the [step by step guide](https://github.com/dime-coin/dimecoin/blob/master/doc/build-unix.md)

# Installation 
The following installation has been tested on Ubuntu 16.04, 17.04 and 18.04.

1. Download the file [dimecoin-qt-1.10.0.1-ubuntu.tar.gz](https://github.com/dime-coin/dimecoin/releases/download/1.10.0.1/dimecoin-qt-1.10.0.1-ubuntu.tar.gz) into your home folder, and uncompress it:
```
cd ~/
tar xzf dimecoin-qt-1.10.0.1-ubuntu.tar.gz
```
2. Download the most recent [dimecoin.conf](https://raw.githubusercontent.com/dime-coin/builds/master/dimecoin.conf) (right click->save as) file in your home folder, and move it into the Dimecoin data folder:

```
cd ~/
mkdir .dimecoin
mv dimecoin.conf .dimecoin
```
3. run the wallet executable
```
./Dimecoin-qt
```
4. Go to the [Wiki](https://github.com/dime-coin/dimecoin/wiki) for additional tutorials.