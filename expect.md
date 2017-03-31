# Expect

Just when you though you could ignore Tcl/Tk, along comes **expect**.

**Expect** is a tool for automating interactive applications such as telnet, ftp, passwd, fsck, rlogin, tip, etc.  And it turns out Cisco and Juniper routers and switches can use it to automate scripts to do things.  While, Expect is not the same as Cisco IOS, it is used as a wrapper to put IOS command in.

## Expect uses Tcl and Tk

We know what Expect is but what is all this Tcl/Tk stuff?

**Tcl (Tool Command Language)** is a very powerful but easy to learn dynamic programming language, suitable for a very wide range of uses, including web and desktop applications, networking, administration, testing and many more. Open source and business-friendly, Tcl is a mature yet evolving language that is truly cross platform, easily deployed and highly extensible.

**Tk** is a graphical user interface (GUI) toolkit that takes developing desktop applications to a higher level than conventional approaches. Tk is the standard GUI not only for Tcl, but for many other dynamic languages, and can produce rich, native applications that run unchanged across Windows, Mac OS X, Linux and more.

## Installation

Installation of all three items is super easy on Linux, since the binaries are quite mature.

```console
$ sudo apt-get install expect
```

This should install Tcl, Tk and everything else.  The current version of Expect as of March 2016 is 5.45 while Tcl and Tk are 8.6.

## Cisco Packet Tracer vs GNS3

The minute I said "Cisco" someone's heart must have been racing right?  Especially if your taking that CCNA class?

Well, Cisco just had to ruin your excitement and not include anything TCL in the Cisco Packet Tracer Software.  Go ahead, try.  Make up a fake device like a router our something, wait for the command line interface to boot up, do your `enable` and `configure terminal` then try to run a TCL Shell with `tclsh`.  The device won't recognize the command.  No `expect` allowed, but you need it if you are to do something like that in the real world.

Fortunately, there is an open source alternative to Cisco's Packet Tracer and all that proprietary Cisco stuff that you will find may not have any real use in the real world because you weren't allowed to try it out.  [GNS3](GNS3)

## See Also
* [Ruby](Ruby) which has a few commands similar to Expect integrated into it.
* [GNS3](GNS3) because Cisco Packet Tracer is crap.
* [Vim](Vim) because you will definitely want to enable the interpretor for TCL when you install Vim.

## External Links
* http://expect.sourceforge.net/
* http://www.tcl.tk/
* [Cisco IOS Scripting with TCL Configuration Guide, Cisco IOS Release 15M&T](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ios_tcl/configuration/15-mt/ios-tcl-15-mt-book/nm-script-tcl.html)
* [Cisco IOS Scripting with Tcl Configuration Guide](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ios_tcl/configuration/xe-16/ios-tcl-xe-16-book/Cisco_IOS_XE_Scripting_with_Tcl.html)
* https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ios_tcl/command/ios-tcl-cr-book.pdf