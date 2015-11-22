**Mercurial**, or `hg`, is a version control management software much like [git](Git).  It is commonly used on sites like [BitBucket](https://bitbucket.org/) but it is also used for [vim](Vim) installation.

## Installation
Mercurial requires [Python](Python).  So be sure to install Python first.

Since I'm not really big on using Mercurial, it's safe to say we can just do this.

```
$ sudo apt-get install mercurial
```

It will install another package called `libjs-excanvas`, which really shouldn't meddle with [Node](Node) if you are planning on installing it, but if you are feeling a little paranoid, install Node before Mercurial. `libjs-excanvas` is just some library for extracting something from page that used `excanvas.js` to trick Internet Explorer into rendering the [HTML5 Canvas](HTML5 Canvas) elements the Microsoft folks though Silverlight would replace.  Nobody uses Silverlight!

Running `hg --version`, we can see that Raspbian (as of November 2015) uses Mercurial version 3.1.2 which was released in 2014.  If you haven't figured it out by now, I'm not that concerned about Mercurial as I am with other software.  However, if you feel the need to install the most up to date version, you can find it [here](https://www.mercurial-scm.org/release/) and compile it from source.

Once you have this installed, Proceed to [installing Vim &raquo;](Vim)

## External Links
* https://www.mercurial-scm.org/
* http://hginit.com/
* https://selenic.com/hg
