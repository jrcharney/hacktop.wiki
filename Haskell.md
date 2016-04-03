> :construction: **NEW PAGE!**

**Haskell** is an advaned purely-functional programming language that is declarative and staticly-typed.  One of the most notable features about Haskell is its support of [Lambdas](Lambda Calculus).

Haskell is named after logician Haskell Curry, known for the concept in Lambda Calculus known as **currying**, a technique used for transforming functions in mathematics and computer science, something Haskell does well.

## Prerequirements

Haskell likely needs [LLVM and Clang](LLVM and Clang) and 

## Installation

Haskell has a version of the **Glasgow Haskell Compiler** (GHC) available from their website prepared for Debian Jessie for the ARMv7 Architecture.  The Haskell guys say it is experiemental and that the build is intended for use with the [LLVM 3.5](LLVM) Compiler.  This page will help us determine if installing LLVM is absoultely necessary, even if the LLVM guys say that Clang is 3 times faster than [GCC](GCC).  


These instructions will install a binaries, not sources, for ARMv7 archtecture which Pi 2 and Pi 3 support.  Downloading it this way will also install the `cabal-install` package. Documentation is included, which myg explain its almost 200MB size.

```
$ cd ~/Software
$ mkdir haskell
$ cd haskell
$ curl -SL http://downloads.haskell.org/~ghc/7.10.3/ghc-7.10.3-armv7-deb8-linux.tar.bz2 | tar xjv

./configure        # This will prepare to put Haskell in /usr/local, unless you define it for elsewhere.
sudo make install  # no make, we can skip to the make install
```

Here's what I know is installed: `ghc`, `ghci`, and `haddock`.  Haskell is ready to roll!

## Hello World

> TODO: I really want to add this.

## See Also

* [Erlang](Erlang)
* [Scala](Scala)
* [Ruby](Ruby)
* [Perl](Perl)
* [LLVM and Clang](LLVM and Clang)
* [Lambda Calculus](Lambda Calculus)

## Links
* https://www.haskell.org/
* https://www.haskell.org/ghc/
* https://www.haskell.org/cabal/
* https://github.com/commercialhaskell/stack/
