The last part in our setup series is setting up the software that wasn't included.

For your convenience, just clone this repo. Not right now. I still need to write the script for it.

First you might want to `sudo apt-get update && sudo apt-get upgrade` if you haven't already.  Hopefully you remembered to do a firmware update if this is your first time.

However, there are a few important kitchen sink parts that should be upgraded from what is given and in the following order.  But first, let me note what shouldn't be upgraded.

[GCC](GCC) - As of November 2015, version 4.9.2 of the GNU Compiler Collection is installed by default with Raspbian.  It is not necessary to upgrade to 5.2 as 4.9.2 is quite stable, has full C++11 support and partial C++14 support.  Unless you are a developer for GCC, don't upgrade this.  Unless a serious bug is reported that the Raspbian distro leader release, don't do GCC on your own.

You can, and probably should, upgrade the following, but not through `apt-get`:

1. [Python](Python) - Upgrade Python to the latest stable.  A must do if you are doing any GPIO stuff or Node.
2. [Node](Node) - Dependent on Python, Node is a Javascript engine that was written in C++ that allows you to do all sorts of things just by writing stuff in a familiar language: JavaScript. Install this if you want to make a webserver in at least 10 lines of code.
3. [Vim](Vim) and [Mercurial](Mercurial) - A lot of people like [Nano](Nano), but I'm a Vim person and there's a lot of nice things Vim has.  Let's use Nano for command line from now on when we aren't using a really nice terminal.
4. [Ruby](Ruby) - An awesome programming language that many Raspberry Pi programs use. If only the people at Raspberry Pi would UPGRADE to the newest stable!  That's what we'll have to do here, especially since we can't remove the old stuff. We will use `rbenv` instead of RVM this time.
5. [Qt5](Qt) - [Software Defined Radio](Software Defined Radio) hackers know what I'm talking about. Especially with GQRX's demands.

## External Sources