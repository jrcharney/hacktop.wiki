**Vim**, or "vi improved", is my go-to text editor.  While many people prefer the simplicy of [Nano](Nano) or the extensiblity of [Emacs](Emacs), Vim has been, my preferred text editor since even before I started using [Linux](Linux).

## Before Installing Vim
1. Install [Python](Python). A lot of new plugins depend on a bit of Python, and you will also need to do so to use Mercurial to get Vim.
2. ~~Install [Mercurial](Mercurial).~~ **[Vim has a GitHub now!](https://github.com/vim/vim)** You don't need Mercurial...for now. But if you want to go ahead, but use the [Vim Mercurial instructions](http://www.vim.org/mercurial.php) later.  This wiki will use the Vim Git instructions.

## Installing Vim

```
$ cd ~/Software
$ git clone https://github.com/vim/vim.git
$ cd vim
# The next couple of steps might seem pointless now, but they will be useful later if you want to upgrade vim
# Be sure to be in the ~/Software/vim directory when you do this as well as the building instructions.
$ git fetch                                 # fetch anything new
$ git merge                                 # merge it
# Now for the building instructions.
$ cd src
$ make distclean                 # Only do this if you've built Vim before. Ideally, run this when upgrading.
$ make && sudo make install
```

If you don't have any local changes, you can use `git pull` instead of `git fetch` and `git merge`.  But there are a few changes that look really cool that make using `git fetch` and `git merge` the better choice. (Unless of course someone can tell me otherwise.)

## ~/.vimrc
You need a `~/.vimrc` file to set up vim correctly.  For your convenience, this file has been added to this repo for you to copy to your home directory.  Ideally, if you have adminstrative privleges, copy it to `/root` as well.

## See Also
* [Nano](Nano)
* [Emacs](Emacs) (Don't hold your breathe to see an article about this.)
* [Atom](Atom)

## External Links
* http://www.vim.org/
* http://www.vim.org/git.php
* http://www.vim.org/mercurial.php
* http://vim.wikia.com/