**SUGGESTION:**  Install tmux after you've installed [Ruby](Ruby).

**TMUX**, or Terminal MUltipleXer, is an important utility if you are a die hard console user.

`tmux` requires ncurses (which as of November 2015 is currently up to date at version 5.9 when you install the `libncurses5-dev` library) and `libevent` (which is not up to date in the `apt-get` repository)

https://sourceforge.net/projects/levent/files/libevent/libevent-2.0/libevent-2.0.22-stable.tar.gz

**Tmux** is a terminal multiplexer, and probably one of the most important programs you can install if you are using command line interfaces.

## Setup
While Debian does have a binary version of it, it's too old.  So let's download and install in and the software it depends on from source.

We will need to download an Alpha version of `libevent`.  I don't really trust any software older than the Heartbleed incident.  Fortunately, a Beta version was just released.

```
$ cd ~/Software
$ sudo apt-get install libncurses5-dev         
$ curl -SL http://downloads.sourceforge.net/project/levent/libevent/libevent-2.0/libevent-2.0.22-stable.tar.gz | tar xzv
$ git clone https://github.com/tmux/tmux
cd libevent-2.0.22-stable/
./configure && make && sudo make install
cd ../tmux/
./configure && make && sudo make install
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
