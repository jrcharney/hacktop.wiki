Even the Raspberry Pi folks consider Python 2 to be legacy.  The least we can do is upgrade it to a newer version of 2 and 3. These instructions show how to do it.

## Use a custom Python

### Download the prerequired stuff.

Check to see if you've installed the following packages first.

```
$ sudo apt-get install build-essential libc6-dev openssl zlib1g-dev
```

As of the Feburary 2016 update, all those packages are installed.

If you have, don't download them. DO however download the next set of packages.  These weren't installed.

```
sudo apt-get update && sudo apt-get upgrade -y
sudo apt-get install libncursesw5-dev libgdbm-dev libsqlite3-dev tk-dev libssl-dev 
```

This will also install

```
libfontconfig1-dev libice-dev libpthread-stubs0-dev libsm-dev libssl-doc libtinfo-dev libx11-dev libx11-doc libxau-dev libxcb1-dev libxdmcp-dev libxext-dev libxft-dev libxrender-dev libxss-dev libxt-dev tcl tcl-dev tcl8.6 tcl8.6-dev tk tk8.6-dev x11proto-core-dev x11proto-input-dev x11proto-kb-dev x11proto-render-dev x11proto-scrnsaver-dev x11proto-xext-dev xorg-sgml-doctools xtrans-dev
```

I think there may be a spelling error somewhere, but whatever is in this list, let `apt-get` download those too!

### Download and Make
We'll do this for Python 2 and 3.

```
cd ~/Software
curl -SL https://www.python.org/ftp/python/2.7.11/Python-2.7.11.tar.xz | tar xJv
curl -SL https://www.python.org/ftp/python/3.5.1/Python-3.5.1.tar.xz | tar xJv
cd Python-2.7.11
./configure && make -j4 && sudo make install
cd ..
cd Python-3.5.1
./configure && make -j4 && sudo make install
```

### Test everything

Take notice in these three tests to see if everything is running.
```
$ python
Python 2.7.10 (default, Nov 21 2015, 18:25:06)
[GCC 4.9.2] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> exit()
$ python3
Python 3.4.2 (default, Oct 19 2014, 13:13:11)
[GCC 4.9.1] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> exit()
$ python3.5
Python 3.5.0 (default, Nov 21 2015, 19:03:37)
[GCC 4.9.2] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> exit()
$
```

Basically the best way to call Python 2 is still `python`. For Python 3, use `python3.5`.  Ergo, the first line of any Python 2 script should be `!/usr/local/bin/python` and any python 3 script should probably be `!/usr/local/bin/python3.5`.

### Upgrade the soft links

You shouldn't have to.  Here's why.

```
$ which python
/usr/local/bin/python
$ which python2
/usr/local/bin/python2
$ which python2.7
/usr/local/bin/python2.7
$ which python3
/usr/local/bin/python3
$ which python3.5
/usr/local/bin/python3.5
$ ls /usr/local/bin/py* | sed -n -e 's/.*:[0-5][0-9] \(.*\)/\1/gp'
/usr/local/bin/py
/usr/local/bin/pydoc3 -> pydoc3.5
/usr/local/bin/pydoc3.5
/usr/local/bin/python -> python2
/usr/local/bin/python2 -> python2.7
/usr/local/bin/python2.7
/usr/local/bin/python2.7-config
/usr/local/bin/python2-config -> python2.7-config
/usr/local/bin/python3 -> python3.5
/usr/local/bin/python3.5
/usr/local/bin/python3.5-config -> python3.5m-config
/usr/local/bin/python3.5m
/usr/local/bin/python3.5m-config
/usr/local/bin/python3-config -> python3.5-config
/usr/local/bin/python-config -> python2-config
/usr/local/bin/pyvenv -> pyvenv-3.5
/usr/local/bin/pyvenv3.5
```

From the list of files, we can confirm that the default version of Python is now the version that we installed.

## Installing Python packages
Much like Ruby `gem`, Python uses `pip`.  Ideally, any software you install for Python should be done this way.  Check out [PyPi](https://pypi.python.org/pypi) for packages.  To get PIP, do the following.

```
$ cd ~/Software
$ curl -SLO https://bootstrap.pypa.io/get-pip.py
$ sudo python get-pip.py
$ sudo python3.5 get-pip.py
```

That last step might not be necessary, but I think it is good to run anyway because it makes sure the same stuff for `python` works for `python3.5` when we need it.

## Which Python should I use?
**Python 3**.  A lot of code is still written in Python 2 which is why we have both versions installed, but to truly get rid of Python 2, we need people to start using Python 3.  Python 3 won't have this problem if a Python 4 ever comes out.

## GPIO
While other languages can work with [GPIO](GPIO), especially [Ruby](Ruby) and [Node](Name), Raspberry Pi likes Python.

## External Links
* https://www.raspberrypi.org/documentation/usage/python/more.md
* https://www.python.org/downloads/
* https://pypi.python.org/pypi
* http://sowingseasons.com/blog/building-python-2-7-10-on-raspberry-pi-2.html
* http://sowingseasons.com/blog/building-python-3-4-on-raspberry-pi-2.html