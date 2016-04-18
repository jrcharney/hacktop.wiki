> :construction: **NEW PAGE!**

This page contains some packages in the repo worth looking into.

## Packages

* bc - console calculator (A must have!)
* colorgcc
* gccintro
* toilet
* cowsay
* fortune
* boxes
* ddate

## Ruby Gems

* lolcat - colorize text!  Be sure to set your terminal to 256 color support.

Use the `lolcat` gem and force colors with less!

```
$ tree ~/Downloads | lolcat -f | less -eFMXR
```

## Other things to look at

This was on the [urxvt](urxvt) page, I forget what for.

```
X11/Xft
fontconfig
```

## Install more figlet fonts
If you like to play with figlet or toilet, install the rest of the figlet fonts in the figlet font directory `/usr/share/figlet`

```
$ cd ~/Software
$ git clone https://github.com/cmatsuoka/figlet-fonts
$ cd figlet-fonts
$ sudo cp bdffonts/*.flf /usr/share/figlet/
$ sudo cp C64-fonts/*.flf /usr/share/figlet/
$ sudo cp contributed/*.flf /usr/share/figlet/
$ sudo cp jave/*.flf /usr/share/figlet/
$ sudo cp Obanner-canon/*.flf /usr/share/figlet/
$ sudo cp ours/*.flf /usr/share/figlet/
```

Don't install the `figlet-fonts/toilet` directory. You already have those.
## Links
* http://www.mewbies.com/acute_terminal_fun_01_get_ascii-fied_on_the_terminal.htm
* https://github.com/cmatsuoka/figlet-fonts  (More figlet fonts for figlet or toilet!)

