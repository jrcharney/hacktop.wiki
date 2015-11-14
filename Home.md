# Welcome to the Hacktop wiki!

> "TONY STARK WAS ABLE TO BUILD THIS IN A CAVE! WITH A BUNCH OF SCRAPS!"
> --Obadiah Stane (Jeff Bridges), _Ironman_ (2008)

## If this is your first time here...
Basically there are four things you need to do if you want to do this project:

1. [Assemble the Hardware](Assemble the Hardware) - Get the hardware first that you need for this project.  If you don't make a whole lot of money, that's OK. We start out with the priority parts first, getting the Pi, then getting the Lapdock.
2. [Install the Software](Install the Software) - Download, mount, and install the software.
3. [Setup your Raspberry Pi](Setup your Raspberry Pi) - A basic explanation as to how to set up everything, including the WiFi.  I am to make this part quick so You don't spend too much time tethered to an Ethernet port.
4. [Download the Missing Parts](Download the Missing Parts) - Basically clone this project.  It will have files for you to use to set up and do somethings that weren't included.

## What we will cover
* [Software Defined Radio](Software Defined Radio) (SDR) - A fun project.  Basically you listen to the radio or the police radio on you Pi.  We might cover decryption of signals.
* [Why we can't use wicd-curses anymore](No more wicd-curses) - As much as I love those textual console based programs, the folks at Raspberry Pi have finally set things up such that what they got works better.  Which sucks because you need to log in the GUI to turn the WiFi on.
* [Installing Tmux](Tmux) - Just because we can't use Wicd-curses, doesn't mean we can't still use the console.  I also recommend getting [htop](htop).
* [Installing Vim](Vim) - [Nano](Nano) is great, but old habits die hard.  Give me Vim!

## What we won't cover
* [Cross Compiling](Cross Compling) - At least not yet.  Everyone says it's faster this way, but people explain this like it was rocket science.  I'd like to explain this without the overhead or the bigheadedness.
* Using SDR to Broadcast - Firstly you need a HAM Radio license to do it, and secondly broadcasting over emergency systems is illegal.  It's OK to listen, not OK to record without a warrant, not OK to broadcast without a license.
