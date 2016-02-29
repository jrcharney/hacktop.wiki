**Wavemon** is a [ncurses](tmux) based application that allows you to watch signal and noise levels, packet statisitics, device configuration, and network parameters of your wireless network hardware.  Basically, it allows for a more visual version of wireless status.  It's a shame it's not part of [htop](htop).

## Prerequirements

More than likely, you'll need to have [ncurses](tmux) installed first, so follow the tmux instructions.  And also [Python](Python).

```
automake autotools m4 libtool python flex bison build-essential libfl-dev
```

## Installation

In addition to wavemon, we'll be installing the Netlink Library Suite.

```
sudo apt-get install wavemon libnl-3-dev libnl-genl-3-dev
```

Get this from the repo. You will have no luck with using the Github version.

## Running this app.

You can run stuff as a regular user, but if you want to scan, you'll need to be root.

```
wavemon
```

To see all the graphics, <kbd>F7</kbd> to preferences, and enable "Random signals".

You'll need to be root to use <kbd>F3</kbd> to scan.

```
sudo wavemon
```

## External Links
* https://www.infradead.org/~tgr/libnl/
* https://github.com/uoaerg/wavemon
