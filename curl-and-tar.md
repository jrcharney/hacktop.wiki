Throughout this wiki, I've been showing how to download stuff using the utilities **curl** and **tar** such that we can avoid 

## Curl and Tar
Just as using [Git](git) command like `git clone`, `git pull`, `git checkout` downloads a set of files like they are as a directory, I like to let `curl` and `tar` emulate that behavior when downloading something.  And such stuff is put into my `~/Software` folder when ever it is a git repo or compressed archive that isn't of my own handy work.  (PROTIP: This is a good practice.  Put your stuff in `~/Projects` and other people's stuff in `~/Software`, and put it inside another folder if you get something from GitHub or BitBucket to remember who makes it (i.e. `/Software/jrcharney/rigel`.)

But download, decompress, and unarchive is how I like to roll.
```
curl -SL http://somewhere.com/path/to/something.tar.xz | tar xJv
```
This should get the `something.tar.xz` file from `somewhere.com` then extract it into the `something` directory.

If you are getting something from SourceForge, `curl` is the recommended way to grab stuff

## Curl only

To download something directly, I often use this command.

```
curl -SLO http://www.someplace.com/path/to/some_doc.php
```

* The argument `-S` will show errors if there are any.
* The argument `-L` will follow any redirected path, especially if the file I download isn't `some_doc.php` but `some_doc.txt`
* The argument `-O` will download the target to a file.  This is important otherwise the terminal will spill out a bunch of binary jibberish that will junk up the terminal if the file you download is a compressed file or a binary.

To save it as a different name
```
curl -SL http://www.someplace.com/path/to/some_doc.php -o file.html
```
Small `-o` not big `-O` in this case.

### What about Sourceforge links?
TODO: This section needs to be fixed. Some of the information is dubious.

Sourceforge has been the home of a lot of projects for more than a decade. However, be careful when you try to download packages from that site. Let's look at this link for example.

```
http://sourceforge.net/projects/levent/files/libevent/libevent-2.1/libevent-2.1.5.beta.tar.gz/download
```

The thing that spoils this link is that the `/download` part at the end takes you to the page where SourceForge picks a mirror to download it. `curl` doesn't handle this well.

The solution to this problem is to remove the `/download` part before you run it.

```
curl -SL http://sourceforge.net/projects/levent/files/libevent/libevent-2.1/libevent-2.1.5.beta.tar.gz | tar xzv
```

### When can't you curl?

Piping `curl` to `tar` seems like it can uncompress anything, until you run into `.zip` files where you can't use `tar` for `.zip` files, and `unzip` which is used to unzip `.zip` files doesn't play well with `curl` or `wget`.


## Tar only
**Tar** is used for _archiving_, that is bundling a set of files together.  When using [GCC](GCC)'s `gcc` or `g++` to archive, the program `ar` is used to archive a set of files together which some people call a _library_.  If such a library is compiled, it is often called a _shared object_.  Tar is not used for that purpose.

Tar is used for archiving, but often it is paired up with a compression program like `gzip`, `bzip2`, or `xz`.

### Extracting example
```
tar -xzvf something.tar.gz -C /put/it/here
```
When used not in conjunction with `curl` or `wget`, tar arguments must be preceded with a hyphen `-`.  Here are just some of the arguments `tar` uses.
* `x` is a call to extract the contents.
* `v` asks to do it verbosely rather than quietly.
* `f` is the last argument in that bundle. It is followed by the file name except when we are piping it with `curl` or `wget` combo as show in the previous section where it is not used.
* `-C` is optional, but using it requires a path.  Without the `-C` argument, the compressed archive is stored in the current directory.
* `z`, `j`, and `J` are the arguments that tell tar to uncompress with `gunzip`, `bunzip2`, or `unxz` respectively.  Use these options with respect to the file suffixes given.
   * `z` for `.tar.gz` or `.tgz`
   * `j` for `.tar.bz2`
   * `J` for `.tar.xz`
   * No argument if just `.tar`

The decompression arguments replace the need to pipe to a decompression program before unarchiving.

### Listing Example
Instead of extracting, we can see what is in our file first.

```
tar -tjvf something.tar.bz2 | less -eFMXR
```

I added a [less](Browsing with less) command to let us browse through the list of files.
* `t` lists the file contents without extraction or decompression.

### Create a compressed archive
Creating a compressed archive is the inverse of our decompress-unarchive procedure.  We archive-compress.

```
tar -cJvf project.tar.xz project/
```
Instead of the directory `project/` we can add a set of files, but lately most of the stuff put into a **tarball**, as these files are sometimes called, are put into a folder first.  Which is a good practice.

There are other procedures for adding files and making changes to tarballs, but for [simplicity](Keep It Simple Stupid), it's so much easier to make changes to that directory and creating a new tarball.

### Create just an archive

Some times folks just create the archive but don't compress it.  Different strokes for different folks I guess.

```
tar -cvf bundle.tar files
```

TODO: Show what it looks like when people compress using a pipe. (Lay down some geeky knowledge.)

## Other Utilities
The following bulleted list is organized in order by the size such files are compressed. `.zip` files aren't as compressed as `.gz` files, and so on.
* zip
* gzip
* bzip2
* xz

## See Also
* [Make](Make)
* [Bash](Bash)
* [Browsing with ls and cat](Browsing with ls and cat)
* [Filtering with sed and awk](Filtering with sed and awk)
* [Piping with less, pv, and tee](Piping with less, pv, and tee)
