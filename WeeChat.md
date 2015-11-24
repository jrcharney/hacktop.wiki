> **UNDER CONSTRUCTION** There's a lot of stuff that needs fixing in this.

**WeeChat** is an [IRC](IRC) client created by Sébastien Helleu

## Advantages of Weechat over IRSSI
The biggest advantage of WeeChat over IRSSI is that WeeChat not only supports plugins written in [PERL](PERL) but also C, Lua, Python, and Ruby as well.

## Installing Weechat
Weechat requires [CMake](Cmake),[libgcrypt, GnuTLS](Security Stuff) to install. Ideally, you should install [Python](Python) and [Ruby](Ruby) first too.

There's probably a few more other items.

libgpg-error-dev
libcrypt20-dev
libcurl4-gnutls-dev
libgnutls28-dev
libneon27-gnutls-dev

```
$ sudo apt-get install guile-2.0-libs libgc1c2 liblua5.1-0 libperl5.20 libgcrypt20 libgnutls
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
