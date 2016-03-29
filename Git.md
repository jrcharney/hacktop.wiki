**Git** is a *source code management* or SCM system that was originally developed by [Linux](Linux) developer Linus Torvalds.  SCM systems are typlically used for version control for software development.

Git is what powers this website.  There are alternatives like [Mercurial](Mercurial), Subversion, and Concurrent Subversion System (CVS), however Git is currently the king at the moment.

## Sorry, no add-apt-repository

One of the many things that grinds my gears about any Linux repository is that sometimes the software that should be installed that is stable and won't break anything else if in install it is never installed because the folks who wrote the script to fetch packages never get them from new sources.

Sadly, Raspbian happens to be one of those distros as it's version of [apt-get](apt) doesn't come with `add-apt-repository`.  If it had, these are the instructions I would have gave for downloading the most recent stable version of Git. (A must have that I'll just have to figure out some other time.)  You still have git, by the way, just not a better nicer version of it.

```
$ sudo add-apt-repository ppa:git-core/ppa
$ sudo apt-get update
$ sudo apt-get install git
$ git --version                                  # git version 2.6.4
```

## Setting Up Git
Installing Git has pretty much been done for you on most Debian or Fedora based Linux distro.  All that really needs to be done is the set up for a `.gitconfig` file in your home directory.

```
[user]
	name = Your Name
	email = your@email.com
[core]
	editor = vim
	eol = lf
[color]
	ui = true
[push]
	default = simple
```

I'll eventually post some curl instructions to download that dummy file for you to fill out the name and email fields later.

Alternatively, you can use
```
$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com
$ git config --global push.default simple
$ git config --global core.editor vim
$ git config --global core.eol lf
$ git config --global color.ui true
$ git config --list                                      # see settings that were set
```

But doing the the first way is OK and completes a few important items like setting the editor, the end of line, and showing colors.

## Use git to clone a project
The easiest thing you can do with git is clone a project.  Pretty much, all you do is download the project as well as any changes that occurred to it.

I suggest putting all the git projects you make or contribute in a folder called `~/Projects` and all the projects you just downloaded to use to `~/Software`.  In the `~/Software` folder, I also suggest putting any projects created by someone else into a folder with the creators name, as you will likely encounter similarly named Git projects

```
cd ~/Software
mkdir someuser
cd someuser
git clone https://github.com/someuser/someproject.git    # The project is stored in someproject
```

## Creating a git project

TODO: Fill in this part

## Making changes to a git project

TODO: Fill in this part

## Merging with other projects

TODO: Can I also change the name of a project?

## See also
* [curl and tar](curl and tar)
* [Mercurial](Mercurial)
* [CVS](CVS)
* [Subversion](Subversion)

## External links
* https://git-scm.com/
* http://try.github.com/ - Learn Git
* http://tecadmin.net/install-git-on-ubuntu/
* https://launchpad.net/~git-core/+archive/ubuntu/ppa
