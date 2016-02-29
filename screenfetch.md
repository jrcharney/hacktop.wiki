A popular application, particularly among the ricing and demoscene communities is an app called **screenfetch**. Screenfetch allows you to neatly, and stylishly view the information about your computer system with an ASCII art logo of your distro as well.

## Installation
There are two ways to install `screenfetch` on Raspbian.

### The binaries method (recommended)

```
$ sudo apt-get install scrot lsb-release
$ sudo apt-get install screenfetch
$ screenfetch
```

### The source method

```
$ sudo apt-get install scrot lsb-release
$ cd ~/Software
$ git clone https://github.com/KittyKatt/screenFetch
$ cd screenFetch
$ sudo ln -s ./screenfetch-dev /usr/local/bin/screenfetch 
$ screenfetch
```

## See Also
* [Scrot](Scrot)
* [lsb_release](lsb_release)
* [Archey](Archey)
* The `uname -a` command.
* [Linux Toys](Linux Toys)

## External links
* https://github.com/KittyKatt/screenFetch
* https://tuxtweaks.com/2013/12/install-screenfetch-linux/