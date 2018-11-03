Welcome to the Wownero-Light-Wallet wiki!
```
apt install libccid
	
openssl
ncurses
ncurses-dev
libncurses-dev
libpcsclite-dev

sudo apt-get build-dep <package_name>
apt-get source <package_name>
cd <package src dir>
DEB_CFLAGS_APPEND="-fPIC" DEP_CXXFLAGS_APPEND="-fPIC" DEB_CPPFLAGS_APPEND="-fPIC" dpkg-buildpackage -B -us -uc -j3 -rfakeroot
sudo dpkg -i ../<package.deb>
```