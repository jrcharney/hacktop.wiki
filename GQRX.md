> **BATTERIES NOT INCLUDED!** This project will requires some hardware.  It's easy to get. 

**GQRX** is the **Software Defined Radio** (SDR) program that [Linux](Linux) users use.  Windows users have a nicer program called SDR# ("SDR Sharp"), but a lot of people write a lot of open source code for SDR programs, which makes GQRX the program to use.

This article will also cover **GNURadio** which is a requirement of GQRX.  If you haven't installed [Qt5](Qt), please see the instructions for that too.

## Hardware Requirements!
SDR requires an SDR dongle. (Yes, laugh. get it out of your system.)  The best part is that it only cost about $20.  So if you though buying a Raspberry Pi was a steal, this will also saitisfy your need to pinch pennies too!

> **UNDER CONSTRUCTION!** This part still needs work. Stay tuned.

Let's start with a shopping list.

* **[1 foot USB extension cable](http://www.amazon.com/Your-Cable-Store-USB-Extension/dp/B0047EE0XS/)** - At least a foot, if you are going to use this with your Hacktop. We're going to have the antenna be velcroed to the back like the Raspberry Pi.  It's way more convenient than a stand.
* **[NooElec NESDR Mini USB RTL-SDR](http://www.amazon.com/NooElec-Receiver-RTL2832U-Compatible-Packages/dp/B009U7WZCA/)** - This is the radio chip.
* **[RF coaxial coax adadpter SMA male to MCX male](http://www.amazon.com/coaxial-coax-adadpter-SMA-male/dp/B00CWZDWZ6/) - This connects the chip to the SMA-BNC adapter.** - Alternatively, you can get an [MCX male to SMA female](http://www.amazon.com/coaxial-coax-adadpter-female-male/dp/B00CWZDCUQ/)
* **[RF coaxial coax adapter SMA female to BNC female](http://www.amazon.com/2pcs-coaxial-coax-adapter-female/dp/B00CVQJRUA/)** - Connects between the MCX-SMA Adapter and the antenna. Alternatively you can get an [SMA male to BNC female](http://www.amazon.com/2pcs-coaxial-coax-adapter-female/dp/B00CVQLDX4/)
* **A radio scanner antenna with male BNC connector.** - The Radio Shack one will only pick up a range between 30 and 512 MHz.  If you are looking to pick up 800 MHz systems we'll need to find something more adequate.  I'm still working on this.  On the other hand, that antenna is good enough to pick up FM and Weather radio.
* **Industrial Velcro with a stick back** - If you have any of that left from [building your hacktop](Assemble the Hardware), use that.  That article has a more descriptive explanation of it.
* **Velcro strap tape** - Also mentioned in the assembly instructions.  We'll use this to strap our antenna to the back of the lid rather than using the industrial velcro. 

A few notes:

* **Don't use adapters with cables.** - From experience, many manufactures don't bother to solder the MCX adapters to the wire like they should even if it is very small.
* **Don't buy expensive adapters.** - The MCX port has a tendency to break.  Fortunately, all this stuff is cheap.  The latter two items won't need to be replaced as much as the first two items.  Until NooElec uses SMA on their chip, we'll have to put up with MCX being crappy.
* **Don't be surprised if the NooElec's encasement falls apart.** - Electrical or Duct tape can fix it.  As long as the MCX port doesn't break, you'll be good.
* **Don't Expect to use DVB-T if you are in the United States.**  - As great as this country is (to an extent), you realize it is a crappy place for broadcasting standards.  Where as the EU embraces DVB-T standards and Digital Radio Monodiale, the US doesn't and uses stupid things like "HD Radio" for which there is no electronics store that actually sells the [HD Radio/IBOC](https://en.wikipedia.org/wiki/HD_Radio) feature like they should be doing. (I'm looking at you, Sangean! I paid $60 for a clock radio with weather radio and [RDS](https://en.wikipedia.org/wiki/Radio_Data_System) and STILL it didn't come with HD Radio!)



## GNU Radio
Assuming you have Qt5 installed, and the other stuff that that requires we can install GNURadio.

Most people recommend the binary installation `sudo apt-get install gnuradio`).  However, because I want to do some more specialized stuff with SDR, we


## GQRX 
GQRX provides a graphical user interface for GNU Radio.  This is the part that requires the Qt5 install.



## See Also
* [Qt](Qt) - We need Qt5's version of `qmake`.

## External Links
* http://gqrx.dk/

* http://gnuradio.org/redmine/projects/gnuradio/wiki/InstallingGRFromSource