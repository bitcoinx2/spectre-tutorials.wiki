# Ubuntu 16.04 LTS

```
sudo apt-get install git autoconf libtool lib{ssl,event,boost-all}-dev
mkdir ~/bin
cd ~/bin
git clone https://github.com/spectrecoin/spectre
cd spectre
git checkout v1.3.5
sed -i -e 's,/bin/sh -e,/bin/bash,g' autogen.sh
./autogen.sh
```
### CLI wallet (spectrecoind) only
```
./configure
make
```
### Graphical wallet + CLI wallet (spectrecoind)
```
sudo apt-get install qtbase5-dev libqt5webkit5-dev qttools5-dev-tools
export QT_SELECT=qt5
./configure --enable-gui
make
```
The binaries (spectrecoind and spectre) are now located in the subfolder 'src').

# Ubuntu 17.10.1

# Fedora 27

# Raspbian (Debian Stretch, 2017-11-29)