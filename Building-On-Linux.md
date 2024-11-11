# Building on Linux

You will need to ensure the dependencies are installed before building, information can be found [here](https://github.com/SwatKat1977/WebLoom/wiki/Dependencies).

To build WebLoom on Linux you will need GCC and AutoConf installed.

## Pre-requisites

### Debian

For Debian, you need the following packages:

* autoconf - `sudo apt install autoconf`
* libtool - `sudo apt install libtool`
* pkg-config - `sudo apt-get install pkg-config`

## Build Steps:
* Clone project to the local machine
* Run `autoreconf --install`
* Configure automaker and create Makefile `./configure --prefix=<install_location>` Where prefix is the install location (e.g. /usr/local)
* Perform build `make`
* Install the libraries using `sudo make install`

NOTE: There are currently issues building on Mac M1, M2 and M3 hardware, I am getting compilation errors for clang. You can try installing and build with GCC using `make CXX=g++-14`
