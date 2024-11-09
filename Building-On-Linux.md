
You will need to ensure the dependencies are installed before building, information can be found [here](https://github.com/SwatKat1977/WebLoom/wiki/Dependencies).

To build WebLoom on Linux you will need GCC and AutoConf installed.

Build Steps:
* Clone project to local machine
* Run `autoreconf --install`
* Configure automaker and create Makefile `./configure --prefix=<install_location>` Where prefix is install location (e.g. /usr/local)
* Perform build `make`
* Install the libraries using `sudo make install`