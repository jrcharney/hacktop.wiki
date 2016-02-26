> :construction: **UNDER RECONSTRUCTION:** This page DESPERATELY needs to be rewritten.  Don't use it until I can get to it.  I should have it fixed by this weekend. I apologize for this inconvenience. (2/26/2016) 

**Ruby** is a is a dynamic, reflective, object-oriented, general-purpose programming language. It was designed and developed by Yukihiro "Matz" Matsumoto.

You may have noticed that like with [Python](Python) that Ruby was installed on your Pi if you have a Pi 2. Well that version is super old. Practically everything that it relies uses version 1.9.1, despite there being a newer version (2.3.0 as of 12/25/2015).  There's also an easy way to install the new version and for both the old version and the new version to coexist.

## Prerequirements
> :warning: **WARNING!** If you are running [tmux](tmux) inside the terminal you are using, exit that first!  Some of the `rbenv` installation stuff might not install right within it running.

Use `apt-get` to make sure the following components are installed.

```
$ sudo apt-get install autoconf bison build-essential libssl-dev libyaml-dev libreadline-dev libreadline6-dev zlib1g-dev libncurses5-dev libffi-dev libgdbm3 libgdbm-dev
```

## Install ruby

> :up: **UPDATE:** Ignore what I said about rbenv.  It doesn't make ruby visible to any application like [Weechat] that could use it for plugins. **THIS SECTION WILL NEED A REWRITE!**

In previous incarnations of my projects, I told you to go use [RVM](https://rvm.io/).  Considering all the places RVM decided to modify the `$PATH` variable, it was time for it to hit the road. (Check the other dot files in the home directory if you uninstalled RVM and make sure that RVM is not part of the `$PATH` in those files!)  It turns out a lot of people don't like RVM any more and have moved on to [rbenv](https://github.com/sstephenson/rbenv) and [ruby-build](https://github.com/sstephenson/ruby-build).  However rbenv is just as bad.  The whole "shims" system is a sham.  You try to install other software like [weechat] plugins and it will try to install Debian/Ubuntu/Linux Mint/Raspbian's really old version of Ruby (1.9.3) Never mind that as of this last update Ruby's latest stable is 2.3.0.

This leaves us with [chruby](https://github.com/postmodern/chruby) as the Ruby manager. It's also important to note that [ruby-install](https://github.com/postmodern/ruby-install), the installer that complements `chruby` is decoupled and separate from chruby, so we will need to install that too.

I'm not sure why the postmodern guys would suggest doing a download of a `.zip` file when it is so much easier just to CLONE IT and do a `git pull` for upgrades later!  

So we're going to tweak those instructions.  We're also going to do what we can to make the newer version of 

```
$ cd ~/Software
$ git clone https://github.com/postmodern/chruby
$ git clone https://github.com/postmodern/ruby-install
$ cd chruby
$ sudo make install
$ cd ..
$ cd ruby-install
$ sudo make install
$ exit                                   # leave the shell then log back in
$ cd ~/Software/ruby-install
$ sudo ruby-install --system ruby 2.3.0  # See the note below about this step.
$ chruby 2.3.0                           # Set ruby to this version to use manually
$ echo "ruby-2.3.0" > ~/.ruby-version    # Set ruby to this version to use automatically
$ sudo reboot                            # Confirm the changes made by chruby
# INSTALL EVERYTHING ELSE AS GEMS!
```

It appears `ruby-install` still has some issues. Namely, using `--latest` is useless! If you use `--latest` it will install the oldest version of the newer Ruby versions can install rather than the newest version that you wanted. **Be literal with the version!** The second point about this step is that it will install any version of ruby to `/home/pi/.rubies/` along with the other things.  This is OK if you are developing for Ruby, but if you are trying to upgrade from 1.9.3, and tell all the future software to use the newer version of ruby, you will need to use the `--system` arugment to put this newer version in `/usr/local/` where it will override the 1.9.3. version in `/usr/`, assuming that in your `$PATH` variable, `/usr/local/bin` appears before `/usr/bin`, which it should!  If you don't use the `--system` variable, it will add to the path `/home/pi/.rubies/2.3.0/bin` before `/usr/local/bin` and `/usr/bin`.

We can't remove the older version of Ruby (1.9.3) because of the stuff that Raspbian depends on it, but we can trick it into using a newer version.  Hopefully **DEBIAN** will come to its senses as this is a problem that effects Ubuntu and Linux Mint as well.  So if you are installing `ruby` with the chruby/ruby-install setup,  you'll defintely want to use `sudo ruby-install`.

:warning: **DO NOT INSTALL JRUBY THROUGH RUBY-INSTALL** :warning: 

If you using [Java] with Ruby using jRuby, I highly recommend you install ORACLE'S VERSION of Java, not OpenJDK.  Oracle's is more up to date.  But if you do it using `ruby-install`, it will not stop, not even with CTRL+C and try to install the older OpenJDK from Raspbian.  You'll need to CTRL+Z then open `htop` to kill the 'apt-get' process, and then delete all the latest items that were recorded in `/var/log/apt/history.log` with `sudo apt-get remove` to roll back the stuff you didn't want to install in the first place.

> :warning: **WARNING** DON'T FOLLOW ANY OF THE INSTRUCTIONS BELOW THIS BOX! I'm still writing up some better stuff. 2/20/16

```
$ ruby-install --latest jruby             # 9.0.5.0, also install the oracle version of java to replace icedtea
$ ruby-install --latest rbx               # 3.14, install rubinus
```

```
$ which ruby
/home/pi/.rubies/ruby-2.3.0/bin/ruby
$ which irb
/home/pi/.rbenv/shims/irb
$ ruby --version
ruby 2.1.5p273 (2014-11-13) [arm-linux-gnueabihf]
$ irb --version
irb 0.9.6(09/06/30)
```

Uh, oh. What happened?  The new global version of Ruby was not set.  If you understand the concept of scope used in programming languages especially [Bash](Bash), [C++](C++), or [Python](Python), know that there is a global scope and a local scope.  The local scope is specific to whatever smaller environment there is.  If a local scope is not set, the global scope set in the parent environment is used.

Confused?  Imagine there was a company that had a boss with two departments.  Suppose that in each department, there is supposed to be a supervisor who makes his own rules that override the rules of the boss.  Suppose one of the departments didn't have a supervisor. With no supervisor set to boss people around, the employees in that department report to the boss at the next level up.  The rules the boss applies to the department that doesn't have a supervisor but the rules the supervisor of the other department apply to the other department.

So back to our global and local set up.  Here's what I'm talking about.

```
$ rbenv global
system
$ rbenv local
rbenv: no local version configured for this directory
```

When `rbenv global` returns `system` it means that it uses the version of Ruby that came with the system, including the really old version we're trying to tell the computer to stop using.  We'll fix that in a moment.

When `rbenv local` returns `no local version configured for this directory` it means that you haven't specified a version of ruby other than the `system` or whatever we plan on changing the global version to.  This is great for project.  Let's say you wanted to use `2.2.3` for most of your projects, but `jruby` for a specific project.  If the global is set to `2.2.3`, any directory where `jruby` is not explicitly set locally will use Ruby 2.2.3.

So let's fix this problem.

```
$ ruby --version
ruby 2.1.5p273 (2014-11-13) [arm-linux-gnueabihf]
$ irb --version
irb 0.9.6(09/06/30)
$ rbenv global
system
$ rbenv global 2.2.3
$ rbenv global
2.2.3
ruby 2.2.3p173 (2015-08-18 revision 51636) [arm71-linux-eabihf]
$ irb --version
irb 0.9.6(09/06/30)
```

So why does IRB still output the same output? How can we be sure that IRB uses the new version of ruby?

One way would be to type in an error and see what returns.

```
irb(main):001:0> version()
NoMethodError: undevined method `version' from main:Object
        from (irb):1
        from /home/pi/.rbenv/versions/2.2.3/bin/irb:11:in `<main>'
irb(main):002:0> exit()
```

Yep, we're good.

TODO: Do a TLDR version of these instructions.

## IRB
Much like [Python](Python), Ruby has an interactive shell called `irb`.

## Gems worth installing

> :wrench: TODO: Explain what at gem is.

* compass
* sass
* haml
* execjs
* less
* commonjs

## Github Pages

OK, so you want to tinker with Github pages.  Browser aside, this shout still be possible.  The Github and Jekyll guys came up with a gem that installs all the ruby stuff you need for doing that.  It comes with Coffescript, Sass, Yaml, and a bunch of other gems.  But for some reason it didn't come with Haml or Bundler.

Simply just run this command in Bash.

```
gem install github-pages
```

Alternatively, add this line to your project's Gemfile.

```
$ gem 'github-pages'
```

As I previously stated, Bundler does not come with the 'github-pages' gems.  I'd recommend installing it to manage your gems.

```
$ gem install bundler
$ bundle init                           # Creates the Gemfile file.
$ echo 'gem "rspec"' >> Gemfile         # Adds the rspec gem to the gem file.
$ bundle install                        # Creates the Gemfile.lock file.
$ bundle exec rspec                     # Execute (run) rspec
```

Of course, you will need to add the `Gemfile` and `Gemfile.lock` to your github repo.

```
git add Gemfile Gemfile.lock
```

As usual, `commit` then `push`.

## See Also
* [Ruby on Rails](Ruby on Rails)
* [JRuby](JRuby)
* [Python](Python)
* [Node](Node)
* [Perl](Perl)
* [Haskell](Haskell)
* [OCAML](OCAML)
* [GCC](GCC) - `gcc` and `g++`
* [Java](Java)
* [Don't Repeat Yourself](Don't Repeat Yourself)
* [Janus](Janus)

## External Links
* https://www.ruby-lang.org/
* http://tryruby.org/
* http://www.ruby-doc.org/
* https://rubygems.org/
* https://github.com/postmodern/chruby
* https://github.com/postmodern/ruby-install
* http://jruby.org/
* http://rubinius.com/
* https://github.com/rubinius/rubinius
* https://github.com/sstephenson/rbenv
* https://github.com/sstephenson/ruby-build
* http://typicalrunt.me/2015/01/07/installing-rbenv-on-raspberry-pi/

* http://rvm.io/
* http://rubyonrails.org/
* https://github.com/wayneeseguin/rvm
* https://github.com/carlhuda/janus

## Github pages/Jekyll links
* http://jekyllrb.com/
* http://jekyllrb.com/docs/deployment-methods/
* https://github.com/jekyll/jekyll
* https://github.com/jekyll/jekyll-coffeescript
* https://github.com/noct/jekyll-sass
* https://github.com/samvincent/jekyll-haml
* https://github.com/zroger/jekyll-less
* https://github.com/bundler/bundler/
* http://rspec.info/