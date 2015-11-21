The last part in our setup series is setting up the software that wasn't included.

For your convenience, just clone this repo. Not right now. I still need to write the script for it.

First you might want to `sudo apt-get update && sudo apt-get upgrade` if you haven't already.  Hopefully you remembered to do a firmware update if this is your first time.

However, there are three important kitchen sink parts that should be upgraded from what is given and in the following order.

1. Python
2. Node
3. Ruby

## Python
[Python](Python) is relatively kept up to date. However, it probably would be worth looking into.  This section is still under construction.

## Node
[Node](Node) is not installed with Raspberry Pi, but lot of new development has been happening with it.  I recommend getting this from the Node.js website.

## Ruby
[Ruby](Ruby) is comes with Raspberry Pi but the version used with it is quite old.  Fortunately RVM will be there to let us use multiple versions.  We want to use this newer version with [Jekyll] later.  I recommend getting this from the RVM website.

We can't remove the old version because of all the the stuff because of all the other things the Raspberry Pi uses that rely on it.  However, we can install multiple versions.

## External Sources