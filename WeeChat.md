**WeeChat** is an [IRC](IRC) client created by Sébastien Helleu

## Advantages of Weechat over IRSSI
The biggest advantage of WeeChat over IRSSI is that WeeChat not only supports plugins written in [PERL](PERL) but also C, Lua, Python, and Ruby as well.

## Installing Weechat
Weechat requires [CMake](Cmake), [libgcrypt](libgcrypt), [GnuTLS](GnuTLS) to install. So install those first if you haven't.

There's also a couple of items I really won't mind getting from the Debian repo.  GCrypt

```
cd ~/Software
curl -SL https://weechat.org/files/src/weechat-1.1.1.tar.bz2 | tar xjv
weechat-1.1.1
mkdir build && cd build
cmake .. && make && sudo make install && sudo ldconfig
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
