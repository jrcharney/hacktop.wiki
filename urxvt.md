> :construction: :new: This page is new! Which also means it is under construction.

**urxvt**, or **rxvt-unicode** is a VT102 terminal emulator for the [X Windows System](X Windows System) forked from `rxvt` by Marc Lehmann.  `urxvt` has many appealing features, such as transparency and 256 color support.  Features We'll attempt to enable.

## Prerequirements
`urxvt` appears to rely on [Perl](Perl).  Perl is installed by default, and is generally up to date.  The current version of Perl include with [Rapsbian](Raspbian) and most other Linux systems is v5.20 or v5.20.2.  Still the library wasn't installed so install `libperl5.20` and `libperl-dev`.

urxvt will look for X and `tic` (which is part of `terminfo`).  The best way to handle that is to install [tmux](tmux) before this.

Basically here's what I've come up with.

> :wrench: TODO: There may be more. Check the configuration step.

```
autoconf automake autotools libtool m4 perl libperl5.20 libperl-dev libstartup-notification0 libstartup-notification0-dev libtinfo-dev'
```

~~It would probably be ideal to install [i3](i3) first.  It is also recommended to compose a `~/.Xresources` file first to make `urxvt` usable.~~  You'll need to install i3 AFTER `urxvt` if she wants.


X11/Xft
fontconfig

## Installation

It is super important that you add `--enable-256-color` to get 256 colors to work.  Don't tinker with `~/.bashrc` to get it to work, it won't work.  Don't tinker wioth `~/.tmux.conf` either because that won't work.)  If you didn't do that, recompile `urxvt` 

```
$ cd ~/Software
$ curl -SL http://dist.schmorp.de/rxvt-unicode/rxvt-unicode-9.22.tar.bz2 | tar xjv
$ cd rxvt-unicode-9.22
$ ./autogen.sh && ./configure --enable-256-color && make -j4 && sudo make install && sudo ldconfig
```

> :wrench: **TODO:** See if I can/should use `--enable-xft` and `--enable-transparency` on a Raspberry Pi 2.

### Composing the ~/.Xresources file

### Setting urxvt up with i3

`i3` opens terminal emulators using <kbd>Alt</kbd>+<kbd>Enter</kbd>.  Raspbian still uses LXTerminal which programs like [weechat](WeeChat) have issues with because they use the <kbd>F#</kbd> keys.  To set this as the default terminal, we need to edit `~/.xinitrc`.

### Copy and Paste

> :warning: This may be obsolete?  It might have been possible that selection, copy and paste features were added in this most recent version.

## See also
* [i3](i3)
* [X Windows System](X Windows System)

## Related links

* http://software.schmorp.de/pkg/rxvt-unicode.html
* https://github.com/muennich/urxvt-perls
* https://wiki.archlinux.org/index.php/rxvt-unicode
* https://wiki.archlinux.org/index.php/X_resources
* https://wiki.archlinux.org/index.php/Xinitrc
