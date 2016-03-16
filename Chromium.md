> :construction: **This is a new page! So it is under construction.** Things can change or break. Caveat emptor!

> :information_source: **NOTE: This will only work for Raspberry Pi 2 or 3**. But no worries, for $35 you can upgrade.  I still like the Pi 2.

## Installation

```
# Alternatively, try https://dl.dropboxusercontent.com/u/87113045/
$ curl -SLO http://ports.ubuntu.com/pool/universe/c/chromium-browser/chromium-codecs-ffmpeg-extra_48.0.2564.82-0ubuntu0.15.04.1.1193_armhf.deb
$ curl -SLO http://ports.ubuntu.com/pool/universe/c/chromium-browser/chromium-browser-l10n_48.0.2564.82-0ubuntu0.15.04.1.1193_all.deb
$ curl -SLO http://ports.ubuntu.com/pool/universe/c/chromium-browser/chromium-browser_48.0.2564.82-0ubuntu0.15.04.1.1193_armhf.deb
$ sudo dpkg -i chromium-codecs-ffmpeg-extra_48.0.2564.82-0ubuntu0.15.04.1.1193_armhf.deb \
               chromium-browser-l10n_48.0.2564.82-0ubuntu0.15.04.1.1193_all.deb \
               chromium-browser_48.0.2564.82-0ubuntu0.15.04.1.1193_armhf.deb
```

Or You can run `./get_chromium.sh` 

## Run

```
chromium-browser
```

## Links
* http://www.raspiberrypi.org/forums/viewtopic.php?t=121195
