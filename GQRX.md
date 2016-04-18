> **THIS ARTICLE IS NOT COMPLETE.** Sadly I had interest in finishing it, but I need to evaulate where I need to fix this. BRB.

> **BATTERIES NOT INCLUDED!** This project will requires some hardware.  It's easy to get. 

**GQRX** is the **Software Defined Radio** (SDR) program that [Linux](Linux) users use.  Windows users have a nicer program called SDR# ("SDR Sharp"), but a lot of people write a lot of open source code for SDR programs, which makes GQRX the program to use.

This article will also cover **GNURadio** which is a requirement of GQRX.  If you haven't installed [Qt5](Qt), please see the instructions for that too.

It should be noted that this project will **NOT** allow you to broadcast, just listen. If you want to broadcast, which these instructions will not provide the instructions for broadcasting, get a license to broadcast.

> **LEGAL WARNING!** Do not use abuse these instructions to eavesdrop on private networks, military satellites, or pirate cable TV broadcasts.  As tempting as that last one might sound, there are laws against all of that.  These instructions are meant to be used for public networks like police radio or airport tower broadcasts.  You know. Stuff your tax dollars pay for that the law says that you have the right to listen into, just don't abuse the information that is aired to wreck stuff or steal from others, because that's wrong to begin with.  Heck, that's probably why everything is on an 800 MHz system and hecka-expensive.  Recording conversations without consent or letting all the parties you are spying on know about it is illegal.  Tapping into the military satellites intentionally is a trip to federal pound-me-in-the-ass prison, so use an app that tracks the position of satellites so you don't intercept them.  And of course, tapping into copyright satellite broadcasts is illegal.  On the other hand, if any of that stuff belongs to Comcast, screw them.  Especially since they've been breaking alot of laws lately against customers.  (Remember, the guys who run the FCC are the same rotten people who run the Broadcast Industry.  They are in office for their own selfish intentions not to serve the American public like they are supposed to.  Why else do you think it took an extra FIVE YEARS for smart phones to get to consumers?  Android scared the hell out of Apple.  You can't stop technology!  Doing so is by far more egregious than anything a hacker could ever do!


## Hardware Requirements!
SDR requires an SDR dongle. (Yes, laugh. get it out of your system.)  The best part is that it only cost about $20.  So if you though buying a Raspberry Pi was a steal, this will also saitisfy your need to pinch pennies too!

These instructions should be applicable for any Linux machine.

### Shopping List

> **UNDER CONSTRUCTION!** This part still needs some fine tuning.

Let's start with a shopping list.

* **[1 foot USB extension cable](http://www.amazon.com/Your-Cable-Store-USB-Extension/dp/B0047EE0XS/)** - At least a foot, if you are going to use this with your Hacktop.
* **[NooElec NESDR Mini USB RTL-SDR](http://www.amazon.com/NooElec-Receiver-RTL2832U-Compatible-Packages/dp/B009U7WZCA/)** - This is the radio chip.
* **[RF coaxial coax adadpter SMA male to MCX male](http://www.amazon.com/coaxial-coax-adadpter-SMA-male/dp/B00CWZDWZ6/) - This connects the chip to the SMA-BNC adapter.** - Alternatively, you can get an [MCX male to SMA female](http://www.amazon.com/coaxial-coax-adadpter-female-male/dp/B00CWZDCUQ/)
* **[RF coaxial coax adapter SMA female to BNC female](http://www.amazon.com/2pcs-coaxial-coax-adapter-female/dp/B00CVQJRUA/)** - Connects between the MCX-SMA Adapter and the antenna. Alternatively you can get an [SMA male to BNC female](http://www.amazon.com/2pcs-coaxial-coax-adapter-female/dp/B00CVQLDX4/)
* **A radio scanner antenna with male BNC connector.** - The Radio Shack one will only pick up a range between 30 and 512 MHz.  If you are looking to pick up 800 MHz systems we'll need to find something more adequate.  I'm still working on this.  On the other hand, that antenna is good enough to pick up FM and Weather radio.  I like the telescoping antennas.
* **Industrial Velcro with a stick back** - If you have any of that left from [building your hacktop](Assemble the Hardware), use that.  That article has a more descriptive explanation of it.
* **Velcro strap tape** - Also mentioned in the assembly instructions.  We'll use this to strap our antenna to the back of the lid rather than using the industrial velcro. It's way more convenient than a stand.
* **[LightDims Light Dimming Stickers](http://www.amazon.com/LightDims-793573834232-Original-Strength/dp/B009WSJNCW/)** - You'll definitely want to put one of these stickers on top of that Blue LED that is on the SDR. (Heaven forbid we modify our schematic to dim the LED a bit!)

### A few notes

* **Don't use adapters with cables.** - From experience, many manufactures don't bother to solder the MCX adapters to the wire like they should even if it is very small.
* **Don't buy expensive adapters.** - The MCX port has a tendency to break.  Fortunately, all this stuff is cheap.  The latter two items won't need to be replaced as much as the first two items.  Until NooElec uses SMA on their chip, we'll have to put up with MCX being crappy.
* **Don't be surprised if the NooElec's encasement falls apart.** - Electrical or Duct tape can fix it.  As long as the MCX port doesn't break, you'll be good.
* **Don't Expect to use DVB-T if you are in the United States.**  - As great as this country is (to an extent), you realize it is a crappy place for broadcasting standards.  Where as the EU embraces DVB-T standards and Digital Radio Monodiale, the US doesn't and uses stupid things like "HD Radio" for which there is no electronics store that actually sells the [HD Radio/IBOC](https://en.wikipedia.org/wiki/HD_Radio) feature like they should be doing. (I'm looking at you, Sangean! I paid $60 for a clock radio with weather radio and [RDS](https://en.wikipedia.org/wiki/Radio_Data_System) and STILL it didn't come with HD Radio!)

### Assembly instructions

#### The kinky world of adapter sexuality

> Girls who are boys
>
> Who like boys to be girls
>
> Who do boys like they're girls
>
> Who do girls like they're boys
>
> Always should be someone, you really love
>
> -- "Girls and Boys" by Blur from *Parklife* (1994)

The assembly instructions should be as they were in the order presented in the shopping list.  If you use heterosexual adapters (one side male the other side female, M-F) as opposed to homosexual adapters (M-M/F-F), make sure you're adapters are consistent.  When I made mine, it was in a heterosexual configuration, but I'm sure a homosexual configuration will work.  The SMA connector's sexes are switched.

I figure this would be important if you ended out buying a homosexual adapter and a heterosexual adapter and starting cursing because you bought the wrong parts.  This is why I have the shopping list with the parts and the alternatives.

Regardless of how you put it together, be consistent.

#### Enough of the Freud, let's get the instructions.

1. Plug the USB extension cord into the the USB plug on the Pi.
2. Plug the SDR's USB into the USB extension cord.
3. Plug the MCX-SMA adapter plug into the SDR's MCX port.  The adapter's MCX side must be male.
4. Screw the MCX-SMA adapter and the SMA-BNC adapter together at the SMA port and plug.  It doesn't matter what sex they are so as long as one is male and one is female.
5. Screw the antenna with the BNC connector onto the SMA-BNC adapter.  The adapters's BNC side must be male as the antenna's side more than likely will be female.
6. Stick a piece of rough side industrial Velcro to the back of the SDR. (The back is the side that will stick to the soft side of the Velcro on the lid.)  Remember: Soft side should go on the lid of the lapdock. Also, Antenna points UP!
7. Wrap a couple pieces of Velcro strap around antenna. Rough side out.  Do not use any adhesive!
8. Wrap a piece of Velcro strap around the USB extension cable.  This will keep the cable stable and from moving around.
9. Stick the entire thing to the back of the lapdock.

It should be noted that you may need to detach the antenna from the SDR when you are traveling.  Just be careful to disconnect it from the MCX port.

Now, onto the Software! 

## GNU Radio
Assuming you have Qt5 installed, and the other stuff that that requires we can install GNURadio.

Most people recommend the binary installation `sudo apt-get install gnuradio`).  However, because I want to do some more specialized stuff with SDR, such as decrypting encrypted signals, which is legal if you are trying to listen to police radio, not so much if you are breaking into military stuff which I do not advocate and will get you a visit from the Federal Government even if you do so by accident. (I checked with someone who works in the military.  They already know about that and [they'd really rather you didn't touch their stuff](https://www.youtube.com/watch?v=AVtTLRKQNWQ).)

OK, enough with the chit-chat!  Let's get coding.

As attractive as [PyBombs](http://gnuradio.org/redmine/projects/pybombs/wiki) looks, let's not do that.

Let's assume you've installed [cmake](Cmake) and [Qt](Qt) installed using our directions. To make things easier, do not install [Python 3](Python) yet.  I know. It's weird but just don't.  The GNU Radio guys, AND the Volk audio guys, didn't bother to port their software to work with Python 3 yet.  Never mind that this is 2016 and even a Raspberry Pi can run Python 3.

You could install the Boost libraries using `git clone --recursive https://github.com/boostorg/boost' (We need to use `--recursive` because of all the subpackages in it), but we'll give Raspbian the benefit of the doubt.

We'll also need to install a few Python packages using `pip`, but not with `pip` if you installed Python 3.  If you did, you'll need to be more explicit and say `pip2.7` so that it doesn't use `pip3.5`.  (Again, blame the GNU Radio guys).  Don't forget to upgrade it with `sudo pip2.7 install --upgrade pip` if asked. Again, be explicit in what version.

Probably the most complicated thing we need to do is set the `PYTHONPATH` variable.  I much prefer to set these kinds of variables in `/etc/profile.d/` in a file called `python.sh` because they can be applied systemwide.  However, when we do this, we will need to open a new terminal for it to take place.

Don not install `python-cheetah` from `apt-get`!  Install it using `pip` so that it installed at `/usr/local/` where `cmake` can find it.

In fact, let's install our Python stuff with 'pip` and everything else either from source or with `apt-get`.

Let's start by doing `sudo vim /etc/profile.d/python.sh`.

```
export PYTHONPATH=/usr/local/lib/python2.7/dist-packages
```

Open a new terminal when you've done this so that it applies to the shell.


lxml, pygtk, numpy, wx fftw thrift? volk_compile_utils.py? 
gsl-config SDL
libgsm libcodec2 portaudio-2.0 orc-0.4?
SSE?



PyQt4 Qwt
"Found unsuitable Qt version "5.6.0" from /usr/local/qt4/bin/qmake"
Disableding gr-qtgui support						# Fine by me!

There's still a lot of archaic crap that makes up these instructions.  And yes, I did mean crap.  For instance, spending some time on [Freenode](WeeChat), the guys in the [#Python](Python) channel think that using Cheetah was unnecessary.  And even though I said "You should install Qt5" and everyone seems to agree on that, GNU Radio will reply how it `Found unsuitable Qt version "5.6.0" from /usr/local/qt4/bin/make` and make you install Qt4 from the repo.  Then there is all the Documentation that is included which the compiler spends more time on that rather than the software and that take up over a gig of space.  For these reasons, we're not installing the documentation as you can just as easily look at it online or if you have a smartphone view it on that browser.

I'm hoping to avoid installing `gr-qtgui`, but that does doesn't seem likely.  I want to give [wx](https://www.wxwidgets.org/) a try especially since they moved to GitHub last year (2015) and came out with a new version of their software about a month ago (February 2016) which looks decent.

There's a good chance that those thing will need to be installed as Python modules because every time I run the `cmake` command with their repo counterpart, `cmake` can't seem to find them.

lxml >-1.3.6, pygtk >=2.10.0, numpy, thrift volk_compile_utils.py? 
Could NOT file GSL (missing GSL_INCLUDE_DIRS GSL_LIBRARY_DIRS)
Mo package thrift. Binary thrift not found. TRY_SHM_VMCIRCBUF set to ON.			I'm starting to think maybe I don't need Thrift.
Could not fined SDL (missing SDL_LIBRARY SDL_INCLUDE_DIR)


wx fftw thrift
portaudio-2.0 (portaudio.h not compatible (requires API 2.0)

If you are having issues installing stuff with `pip`, try upgrading the setup tools either with `sudo pip2.7 install --upgrade setuptools` or `sudo easy_install -U setuptools`.

You can't install PyGtk using `pip` or `easy_install`.  You'll get the "egg-info" error (error code 1), and a warning about how "Building PyGTK using distutils is only supported on windows" and that you need to read the "INSTALL file"

The package `libevent-dev` is needed, however, if you install `libevent` with the [tmux](tmux) installation instructions I have provided, you won't need to install that.  I recommend the `tmux` instructions.

I also recommend installing [Ruby](Ruby), [Java](Java), [Ant](Apache Ant), [Maven](Apache Maven), and [Apache Thrift](Apache Thrift).  Thrift is needed for `gr-ctrlport`.

```
$ sudo apt-get update && sudo apt-get upgrade
$ sudo apt-get install libboost-all-dev swig libcppunit-dev libvolk-dev gsl-bin libzmq3-dev libusb-1.0-0-dev libsdl2-dev libuhd-dev libcomedi-dev libportaudio-dev fftw-dev libfftw3-dev libjack-dev libjack0 libqwt-dev libgsl0-dev libgsl0ldbl libgsm1 libgsm1-dev libgsm-tools libcodec2-0.4 libcodec2-dev libportaudio-dev liborc-0.4-0 liborc-0.4-dev auomake bison flex g++ git libssl-dev libtool make pkg-config libbit-vector-perl libclass-accessor-class-perl libcarp-clan-perl
$ sudo pip2.7 install Cheetah lxml numpy thrift pygtk 	# don't use pip if it points to pip3.5.
$ cd Software/

$ cd ..
$ git clone --recursive https://github.com/gnuradio/gnuradio/
$ cd gnuradio
$ mkdir build
$ cd build
$ cmake -Wno-dev -DENABLE_DOXYGEN=OFF -DENABLE_SPHINX=OFF -DENABLE_GRQTGUI=OFF ..
$ make -j4
$ make test
$ sudo make install
```

> :note: NOTE: Some how after my first run of `make -j4` failed, I tried using `make clean` to undo anything, and it installed a bunch of Ruby Gems with Bundler.  It installed, `daemons`, `diff-lcs`, `evenmachine`, `rack`, `rspec-core`, `rspec-mocks`, `rspec-expectations`, `rack-test`, `thin`, and `rspec`.  To learn where they were plut, type `bundle show [gemname]`.  Hopefully when you install it correctly, it will install these gems without making you feel like you screwed up something.

## GQRX 
GQRX provides a graphical user interface for GNU Radio.  This is the part that requires the Qt5 install.

```
$ cd Software/
$ git clone https://github.com/csete/gqrx/
```

## See Also
* [Qt](Qt) - We need Qt5's version of `qmake`.
* [tmux](tmux) - For `libevent`.

## External Links
* http://gqrx.dk/
* http://gnuradio.org/
* https://github.com/gnuradio/gnuradio
* http://gnuradio.org/redmine/projects/gnuradio/wiki/InstallingGRFromSource
* http://gnuradio.org/redmine/projects/gnuradio/wiki/BuildGuide
* https://thrift.apache.org/
* https://github.com/apache/thrift
* https://thrift.apache.org/docs/install/debian
