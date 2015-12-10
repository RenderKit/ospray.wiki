Though we do everything possible to support as wide a range of different compilers, operating systems, and build environments as possible there nevertheless are some requirements that the compilers etc have to meet to properly compile OSPRay.

## Required: ISPC 1.8.2

To install ISPC, follow the instructions on http://ispc.github.io

## Required: C++-11 supported compiler and C++-11 enabled std library

In particular, OSPRay internally builds on top of Embree, which in its newest version uses C++-11. Hence, your compiler has to support C++-11. In addition, even if your _compiler_ supports C++11 (say, when using the Intel Compiler Version 15+) your _system_ still has to have a C++-11 ready version of the standard library.

### Linux, CentOS 7 and similar

CentOS 7 by default comes with a version of GCC and libstdc++ that already fully supports C++-11 enabled. You're good.

When planning on using the Intel C Compiler we suggest version 15.0 or newer, anyway. This version supports C++-11. You're good.

### Linux, pre-CentOS 7 (e.g., CentOS 6.5)

CentOS 6.5 by default comes with versions of GCC and stdlibcpp that do not support C++-11. Even when you're planning on using a C++11-enabled version of Intel compiler (e.g., version 15 or newer) you _still_ need to have a C++-11 enabled version of stdlibcpp installed on your system. To do so, have a look at [our wiki page that describes how to install gcc 4.9.1 on CentOS 6.5](https://github.com/ospray/OSPRay/wiki/Installing-%28C---11-enabled%29-GCC4.9.1-on-CentOS-6.5)

### Mac OSX

We suggest using the most recent version of clang through homebrew, and/or Intel Compile V15.0 an newer.


