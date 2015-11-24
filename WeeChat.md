> **UNDER CONSTRUCTION** There's a lot of stuff that needs fixing in this.

**WeeChat** is an [IRC](IRC) client created by Sébastien Helleu

## Advantages of Weechat over IRSSI
The biggest advantage of WeeChat over IRSSI is that WeeChat not only supports plugins written in [PERL](PERL) but also C, Lua, Python, and Ruby as well.

## Installing Weechat
Weechat requires [CMake](Cmake),[libgcrypt, GnuTLS](Security Stuff) to install. Ideally, you should install [Python](Python) and [Ruby](Ruby) first too if you want to tinker with plugins.

```
$ sudo apt-get install pkg-config libncursesw5-dev libcurl4-gnutls-dev zlib1g-dev libgcrypt20-dev libgnutls28-dev
$ cd ~/Software
$ curl -SL https://weechat.org/files/src/weechat-1.3.tar.bz2 | tar xjv
$ weechat-1.3
$ mkdir build && cd build
$ cmake .. && make && sudo make install && sudo ldconfig
```

## See Also
* [IRC](IRC)
* [BitchX](BitchX)
* [IRSSI](IRSSI)
* [CMake](CMake)
* [libgcrypt](libgcrypt)
* [GnuTLS](GnuTLS)

## External Links
* https://weechat.org/
* https://weechat.org/scripts/
* https://github.com/weechat/weechat
* https://wiki.archlinux.org/index.php/WeeChat
