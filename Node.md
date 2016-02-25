**Node**, or **Node.js**, is an amazing [Javascript](JavaScript) engine written in [C++](GCC) that lets you use the Javascript language to do things with this front-end language in the back end.  It is dependent on [Python](Python), so I would recommend following my instructions for Python before installing Node.

For a while, Node did not work on ARM computers like the Raspberry Pi because Joyent ceased to work on Node for ARM.  When the Linux Foundation took over Node from Joyent, that quickly changed.  Now Node works on ARM.

## Installing Node
Node requires [GCC](GCC), [Make](Make), and [Python](Python).  If you are using [Linux](Linux), you should already have these things.

As of the February 2016 version of Raspbian, `node` is included, however it is a very old version (`v0.10.29`).

Node gives us several options for installing node.  One way is [Docker](Docker) which I'm not quite familiar with just yet (maybe in the next update of this wiki), another is their Github, another way is to get the source tarball, and then their is the binary tarball for arm.  The last two options have two options of their own: LTS (Long Term Service) or Stable.  For binary and source options, I highly recommend choosing Stable over LTS, especially if there is a security issue.

For any Pi, you can install Node from source from their Github using the following instructions

```
cd ~/Software
git clone https://github.com/nodejs/node
cd node
./configure && make && sudo make install
```

For Raspberry Pi 2, you are using the newer ARMv7l architecture, so follow these instructions for the binary stable version.

```
cd ~/Software
curl -SL https://nodejs.org/dist/v5.7.0/node-v5.7.0-linux-armv7l.tar.xz | tar xzv
cd node-v5.7.0-linux-armv7l/
sudo cp -R * /usr/local           # DO NOT FORGET the `-R` option!
```

For Raspberry Pi B+ users, you are using the older ARMv6l architecture, so follow these instructions.
```
cd ~/Software
curl -SL https://nodejs.org/dist/v5.7.0/node-v5.7.0-linux-armv6l.tar.xz | tar xzv
cd node-v5.7.0-linux-armv6l/
sudo cp -R * /usr/local
```

Be sure to use the `-R` argument on the `cp` command or you will have a bad time.

That's it! No more meddling with the dot files, just download, change directories, copy everything, and RUN!

If you want to verify that `node` is ready try this and see the results.

```
$ whereis node
node: /usr/local/bin/node
$ which node
/usr/local/bin/node
$ node
> 2 + 2
4
>
```
To leave the `node` shell, press `CTRL+D`

## npm
**npm** is Node's package manager.  It is include with the node install.

TODO: explain how to use npm

## Examples
TODO: show code examples here


## External Links
* http://nodejs.org/
* https://github.com/joyent/node
* https://www.npmjs.com/
* http://forum.odroid.com/viewtopic.php?f=52&t=6548 - Fixing the Segmentation Fault bug for Node on ODroid
* https://nodejs.org/dist/latest/
* http://www.instructables.com/id/Easy-NodeJS-WebSockets-LED-Controller-for-Raspberr/
