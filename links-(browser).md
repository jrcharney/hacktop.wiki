> :construction: **UNDER CONSTRUCTION**, I'm still working on this page.  For now here's what I have.

**links** is a textual based web browser that allows you to view _some_ web content online.  I say _some_ because you are still in the text console and there won't be any images, JavaScript, Flash, or PDFs to view like [Chrome](Chromium) or [Firefox](Firefox).

Imagine if you were blind and using a screen reader.  Basically this is the visualization of all that the screen reader would read.  (Unless maybe there is some new technology that I'm not aware about that help's the visually impaired access the rest of HTML?  I should check it out sometime.)

Still, what you see is a very minimalist version of the web.

## The current status of browsing the web on a Raspberry Pi

Currently, Raspberry Pi's still have some trouble working with web access.  Most people claim that ARM can't support it, which is unlikely, but the reality is that nobody has committed to publishing a viable alternative that if you were just making a Raspberry Pi device to browse the web and nothing else, it would perform as well as a full laptop, if not better.

Some people have claimed they have figured out how to use Chromium on a Raspberry Pi, but this information can not be verified, especially if that link doesn't go to a Github repo that has a fork of Chromium so you can look over the code. And installing a version of the browser that someone claims to have modified for ARM architectures is still a very serious security risk.  **NEVER INSTALL A WEB BROWSER WITH UNVERIFIED SOURCES!**  So until the Pi Foundation guys are cool with it, you're still better off waiting.

Web links will be provided for the ARM/Raspbian version of Chromium when they become available.

## Installation
Simply get this one from the Rapsbian repo.

```
$ sudo apt-get install links
```

## Usage

* <kbd>ESC</kbd> view the menu bar.
* <kbd>&#9650;</kbd> and <kbd>&#9660;</kbd> Scroll up and down, selecting links or fields to use.
* <kbd>&#9658;</kbd>
* <kbd>&#9668;</kbd>

## Related links

https://github.com/chromium/chromium
