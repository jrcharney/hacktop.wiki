**SUGGESTION:**  Install tmux after you've installed [Ruby](Ruby).

**TMUX**, or Terminal MUltipleXer, is an important utility if you are a die hard console user.

## Installation
While Debian does have a binary version of it, it's too old.  So let's download and install in and the software it depends on from source.

`tmux` requires ncurses (which as of November 2015 is currently up to date at version 5.9 when you install the `libncurses5-dev` library) and `libevent` (which is not up to date in the `apt-get` repository). We'll get tmux from Github this time.

```
$ cd ~/Software
$ sudo apt-get install libncurses5-dev         
$ curl -SL http://downloads.sourceforge.net/project/levent/libevent/libevent-2.0/libevent-2.0.22-stable.tar.gz | tar xzv
$ git clone https://github.com/tmux/tmux
$ cd libevent-2.0.22-stable/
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
