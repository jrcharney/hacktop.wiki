> :construction: **NEW PAGE!** I though I just make this page for anyone whose interested.

**Erlang** is a programming language used to build massively scalable soft reap-time systems with requirements of high availablity .  Some of its uses are in telecoms, banking, e-commerce, computer telephony, and instant messaging. Erlang's runtime system has built-in support for concurrency, distribution, and fault tolerance.

TLDR:  It's a scalable programming language.

Erlang's bread and butter is **OTP**, a set of erlang libraries and design principles providing middle-ware to develop systems.  It isncludes it's own distributed database, applications to interface towards other languages, and debugging and release handling tools.

## Why is this of any concern?

When I was installing Apache Thrift for [GNU Radio](GRQX), one of the add on options was for Erlang.  We'll want to install OTP and **Rebar3**, Erlang's build too.

## Prerequirments

What you'll defintely need

* GNU `make`
* A C compler like `gcc` or `clang`. (The latter of which really is nothing to write home about.)
* Perl 5 (which you should have on your system if you ae using Linux or UNIX.)
* GNU `m4`
* `ncurses`, `termcap`, or `termlib`.  To make this easy, follow the instructions for [Tmux](Tmux) installation.
* `sed`, the stream editor.  If you don't have it, `apt-get` it.  Ditto for `gawk` because for some reason a lot of other AWKs that aren't `gawk` have been installed lately.
* GNU `autoconf`

I also recomend these "optional" components.

* OpenSSL (`libssl-dev` or something.)
* Oracle's version of [Java](Java). (I've got instructions for that.)
* `flex`, which means you should also download `bison`.
* X Windows -- The development headers and libraries are needed to build the Erlang/OTP application `gs`. Hopefully that doesn't clash with [GhostScript](GhostScript)
* [wxWidgets](wxWidgets)

## Installation

>  TODO: I need to add instructions for installing the documentation!

```
$ cd ~/Software
$ mkdir erlang
$ cd erlang
$ git clone https://github.com/erlang/otp/
$ git clone https://github.com/erlang/rebar3/
$ cd otp
$ ./otp_build autoconf     # generate the configure file.
$ ./configure
$ ./make -j4
$ sudo make install
$ cd ..
$ cd rebar3
$ ./boostrap
$ ./rebar3 local install
$ echo "export PATH=\$PATH:\$HOME/.cache/rebar3/bin" >> ~/.bashrc	# Add rebar3 to your PATH!
```

Erlang and Rebar3 should now be installed.

Erlang should be located at `/usr/local/bin/erl`.  If you ask where `erlang` is with `whereis` it will point to `/usr/local/lib/erlang` which is not the application, and `which` will reply nothing.  However, if you use `whereis` or `which` with `erl`, it will point to `/usr/local/bin/erl`

I wish the Erlang folks would have considered putting Rebar3 in `/usr/local` and that they would have added a link to `erl` called `erlang`.

I didn't install documentation for Erlang because of how this installation instructions were written and how the installation was structured.

## See Also
* [Ruby](Ruby)
* [Haskell](Haskell)
* [Scala](Scala)
* [Haxe](Haxe)

## Links
* http://www.erlang.org/
* http://www.rebar3.org/
* https://github.com/erlang/otp/
* https://github.com/erlang/rebar3/
