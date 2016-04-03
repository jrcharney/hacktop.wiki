> :construction: New Page!

## Why?
LLVM claims Clang to be three times faster than [GCC](GCC).  The reason LLVM/Clang hasn't replace GCC is because even thoug it is Open Source, it does not use a GPL software license.  So we have to get this separately.

## Prerequirments
Some components of LLVM need to use [ncurses](tmux).  Another thing looking into is installing [OCaml](OCaml), which does have a [Perl](Perl) dependency.

## Installation
LLVM provides binaries for Debian Jessie.  The packages provide LLVM, Clang, compiler-rt, polly, and LLDB...but for AMD64 and i386.

However, the Raspian repo has these packages too for ARM, so we don't need to compile from source and we don't need to add another file to `/etc/apt/sources.list.d/`.

Another thing the internet is loaded with is Cross-Compiling instructions.  Aside from not being my strong-suit, I've no interest in cross compiling, especially since the Raspberry Pi 2 and Pi 3's quad-core processing and 1 GB or memmory can do this with success.

The repo currently has LLVM 3.7 even though 3.8 is the most current.  As much as I would like to get 3.8, I'm content with getting the 3.7 stuff.

```
$ apt-get install clang-3.7 clang-3.7-doc clang-3.7-examples libclang-3.7-dev libclang-common-3.7-dev libclang1-3.7 liblldb-3.7 liblldb-3.7-dev libllvm-3.7-ocaml-dev libllvm3.7 lldb-3.7 llvm-3.7 llvm-3.7-dev llvm-3.7-examples llvm-3.7-runtime llvm-3.7-tools binfmt-support python-clang-3.7 python-lldb-3.7 libobjc-4.9-dev libobjc4 libjsoncpp0
```

## Usage

> TODO: I still need to write this.

## See Also
* [Haskell](Haskell)
* [Perl](Perl)
* [GCC](Gcc)
* [OCaml](OCaml)
* [ncurses](tmux)
* [Python](Python)

## Links
* http://llvm.org/
* http://clang.llvm.org/

