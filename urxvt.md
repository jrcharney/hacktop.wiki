> :construction: :new: This page is new! Which also means it is under construction.

**urxvt**, or **rxvt-unicode** is a VT102 terminal emulator for the [X Windows System](X Windows System) forked from `rxvt` by Marc Lehmann.  `urxvt` has many appealing features, such as transparency and 256 color support.  Features We'll attempt to enable.

## Prerequirements
`urxvt` appears to rely on [Perl](Perl).  Perl is installed by default, and is generally up to date.  The current version of Perl include with [Rapsbian](Raspbian) and most other Linux systems is v5.20 or v5.20.2.

It would probably be ideal to install [i3](i3) first.  It is also recommended to compose a `~/.Xresources` file first to make `urxvt` usable.

## Installation

### Composing the ~/.XResources file

### Setting urxvt up with i3

`i3` opens terminal emulators using <kbd>Alt</kbd>+<kbd>Enter</kbd>.  Raspbian still uses LXTerminal which programs like [weechat](WeeChat) have issues with because they use the <kbd>F*</kbd> keys.  To set this as the default terminal, we need to edit `~/.xinitrc`.

### Copy and Paste

> :warning: This may be obsolete?

## See also
* [i3](i3)
* [X Windows System](X Windows System)

## Related links

* http://software.schmorp.de/pkg/rxvt-unicode.html
* https://github.com/muennich/urxvt-perls
* https://wiki.archlinux.org/index.php/rxvt-unicode
* https://wiki.archlinux.org/index.php/X_resources
* https://wiki.archlinux.org/index.php/Xinitrc