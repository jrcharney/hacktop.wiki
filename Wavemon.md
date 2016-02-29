> :construction: **UNDER CONSTRUCTION:** Aparently something isn't quite working right with the source version and the Feburary 2016 update.  I'll try to fix it soon.

**Wavemon** is a [ncurses](tmux) based application that allows you to watch signal and noise levels, packet statisitics, device configuration, and network parameters of your wireless network hardware.  Basically, it allows for a more visual version of wireless status.  It's a shame it's not part of [htop](htop).

## Prerequirements

More than likely, you'll need to have [ncurses](tmux) installed first, so follow the tmux instructions.  And also [Python](Python).

```
automake autotools m4 libtool python flex bison build-essential libfl-dev
```

## Installation

You can download this using `sudo apt-get install wavemon libnl-3-dev libnl-genl-3-dev`, but there's a Github, too.

In addition, we'll be installing the Netlink Library Suite.

> :information_source: **NOTE:** The `-j4` argument is for multicore devices such as the Raspberry Pi 2.

```
$ cd ~/Software
$ git clone https://github.com/tgraf/libnl
$ cd libnl
$ ./autogen.sh && ./configure && make -j4 && sudo make install && sudo libconfig
$ git clone https://github.com/uoaerg/wavemon
$ cd wavemon
$ ./configure && make -j4 && sudo make install
```

## Running this app.

You'll need to be root to see anything happening.

```
sudo wavemon
```

## External Links
* https://www.infradead.org/~tgr/libnl/
* https://github.com/uoaerg/wavemon
