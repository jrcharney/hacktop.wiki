> **MOAR!** This article could use more content.  Like usage.

**TMUX**, or Terminal MUltipleXer, is an important utility if you are a die hard console user.

## Prerequirements

You will likely want to install [CMake] boefore doing this.  Also install the following

```
autoconf automake gawk m4 libncurses5 libncurses5-dev libtool libltdl-dev libssl-dev ncurses-base ncurses-bin ncurses-term libtinfo5 libtinfo-dev
```

You don't need `gettext` unless you have some internationalization needs.

## Installation
While Debian does have a binary version of it, it's too old.  So let's download and install in and the software it depends on from source.

`tmux` requires ncurses (which as of November 2015 is currently up to date at version 5.9 when you install the `libncurses5-dev` library) and `libevent` (which is not up to date in the `apt-get` repository). We'll get tmux from Github this time.

```
$ cd ~/Software
$ git clone https://github.com/libevent/libevent
$ git clone https://github.com/tmux/tmux
$ cd libevent/
$ ./autogen.sh
$ ./configure && make && sudo make install
$ cd ../tmux/
$ ./autogen.sh
$ ./configure && make && sudo make install
```

Once that is done, you can run `tmux`.

## See Also
* [Vim](Vim)
* [Powerline](Powerline)

## External Links
* http://invisible-island.net/ncurses/
* http://libevent.org/
* https://tmux.github.io/
* https://github.com/tmux/tmux
