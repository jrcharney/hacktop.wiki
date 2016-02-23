Welcome to the exciting world of the Raspberry Pi Hacktop.  OK, maybe it's not that exciting. 

# How to build a Pi Hacktop
## Introduction
For I time I used an Odroid U3, but when that burned out, I decided to stick with using Raspberry Pis.  This current set of instructions is for the Raspberry Pi 2, which will also work for the older Raspberry Pi B+.  For the Raspberry Pi B, which is older than those two, a bit of modification will be required.

The Raspberry Pi 2 is quad core where previously the Pi B+ and Pi B were single core.  The Pi B+ is a bit more powerful than the Pi B and added a couple more USB ports.  The shape of the Pi B+ was inherited to the Pi 2 which makes the enclosure for the Pi B+ forward compatible with the Pi 2.

## What you'll need for this project

> **Note:** Currencies are in US Dollars. Prices may vary depending on vender. YMMV.

* **Raspberry Pi 2 or B+** - This will cost about $25 to $35 depending on where you get it. If you have a Pi B, you can still construct the hacktop.
* **A Raspberry Pi 2/B+ enclosure** - Likely $5 to $8. The enclosures for the Pi 2 and the Pi B+ are compatible with each other. If you have a Pi B, then Pi B enclosure.
* **Stick-on aluminum heatsinks.** - You can find these on Amazon for about $5. They don't really come with most enclosueres.
* **A Motorola Atrix Lapdock (search eBay!)** - Don't get the Motorola 100 or 500 Lapdock.  I think the Lapdock for the Motorola Droid Bionic should be OK. The only difference is that the Atirx and Bionic's microUSB and microHDMI ports are on different sides. Be sure that it comes with the charger.
* **A Class 10/U-1 microSD Card. 16 GB or larger** - 8 GB is NOT enough; you can get it cheap at MicroCenter with a Raspbian image loaded on it. 32 GB is recommended. 64 GB offers the most space.
* **Wifi Dongle** - I find Trendnet's N150 to be discreet as well as good enough for any Raspberry Pi or ODroid project.
* **A roll of black industrial Velcro.** - $25. About 10 feet. You can find this at your local hardware store. The width should be 1 inch. It has a sticky adhesive backing on both sides.
* **Velcro ribbon.** - $10?. This is used to bind long wires together or to bundle wires together. One side is soft the other side is rough.
* **A pair of fabric shears** - About $15. Used to cut the Velcro.
* **6 to 8 inch USB male (USB male A) to microUSB female cable.** We will call this cable **"Cable A"**. (See note below.)
* **10 to 12 inch HDMI male (HDMI type A male) to microHDMI female (HDMI type D female) cable.** We will call this cable **"Cable B"**. (See note below.)
* **6 to 8 inch microUSB male to USB male (USB male A) cable.**  We will call this cable **"Cable C"**. (See note below.)

TODO: Add links.

The last three items on this list will be hard to find, but it is important that you do not go on to eBay to get them.  With things like ["Rubber Duck"](https://hakshop.myshopify.com/collections/usb-rubber-ducky/products/usb-rubber-ducky-deluxe) devices that could easily be embedded into questionable products, most of them becoming more Chinese in origin, especially for computers, as a security caution, it would be best to stick with a reputable dealer either in the United States or within your own country. (Assuming your country isn't being a jerk about electronic privacy.  A trip to [EFF.org](https://eff.org/) might help.)  I'm trying to think of where is a good spot to get these items.

I prefer wires over adapters as adapters require the need for cutting or breaking something.  If we can avoid that, that would be much better.

I will post links to these items from a site that seems trustworthy enough in the future.

## Hardware Instructions

> _"Before we get started I'd like to take a moment to talk about shop safety. Be sure to read, understand and follow all the safety rules that come with your power tools. Knowing how to use your power tools PROPERLY will greatly reduce the risk of personal injury. And remember this. There is no other more important safety rule than to wear these: **safety glasses** and also hearing protection when necessary."_ --Norm Abram, _New Yankee Workshop_

OK, so you don't really need that, but if you are breaking out the Dremmel to make your own enclosure, you should follow that wise advice.  Also, here's something very important: ALWAYS TAKE THE MICRO SD CARD OUT if you are working on your Rapsberry Pi.  An unfortunate accident recently cost me dearly and the chip will shatter even if it is pushed in because there is still a bit of it that sticks out.

1. Assemble Raspberry Pi by putting the Pi in the enclosure.  Be aware that the some enclosures so that they they clips into the enclosure correctly.
2. Stick on the aluminum heatsinks.  There should be a larger one that sicks on top of the CPU and a smaller one that sticks on top of the smaller processor.  
3. Add any Pi accessory like a GPIO cable (sold separately) or Camera module (sold separate) or various shields. If you can, then put the top half of the enclosure on. I recently picked up a [Sense HAT]. So look forward to seeing something about that.
4. Place two pieces of rough side industrial Velcro on the bottom half of the Pi enclosure.  Do not cover any of the slots or the two mounting holes.  In the spirit of a lot of military tactical gear, let's put the soft side on the back side of the lapdock. You don't need to have equal length of velcro sides, though I would recommend using three strips of soft side on the lid of the lapdock the two inches short of the length of the lapdock. The first strip should be placed one above the screen join so that it can move freely. Be sure that it is level and center so that an inch is on both sides and the bottom.  Put the other two placed congruently above that piece.  If you want, you can use an X-acto knife to carefully carve a small arc on the third piece (on a cutting board, not on the lapdock!) to not cover up the Motorola logo. Take the plastic backing off the rough side when sticking onto the enclosure, but not the soft side until we get to the lapdock step.  Industrial Velcro is not effective unless the adhesive on the back of the soft and rough sides are stuck on the hard surfaces for more than a few hours. (Do that around step 9 later in these instructions.)
5. Plug the WiFi dongle into one of the four USB female slots. The top one in the right is the best spot.
6. Plug Cable A into a USB female slot.  We recommend the one below where you plugged in the WiFi dongle.
7. Plug Cable B into the HDMI female slot.
8. Plug Cable C into the microUSB female slot.  If you have a Raspberry Pi model B (not B+), this step can be skipped.
9. With the laptop in the closed position, prepare to stick the Raspberry Pi on the back of the screen.  **DO NOT** place it near the hinge!  There is a reason we put the Velcro an inch from the hinge.  Stick it on the soft Velcro area so it can't touch hinges and the wires can connect freely.  It should put placed with the USB ports sticking out on the edge and the HDMI and micro USB port sticking upward.
10. Open the lapdock, and watch the machine boot up.  If Wifi still doesn't work, you may need to hook up the Pi to a router via Ethernet.  But that is why I recommend that any distro be loaded with Wifi drivers preinstalled.

Proceed to [Install the Software &raquo;](Install the Software)
