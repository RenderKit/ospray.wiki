Though we do everything possible to support as wide a range of different compilers, operating systems, and build environments as possible there nevertheless are some requirements that the compilers etc have to meet to properly compile OSPRay.

## Required: ISPC 1.8.2

To install ISPC, follow the instructions on http://ispc.github.io

## Required: C++-11 supported compiler and C++-11 enabled std library

In particular, OSPRay internally builds on top of Embree, which in its newest version uses C++-11. Hence, your compiler has to support C++-11. In addition, even if your _compiler_ supports C++11 (say, when using the Intel Compiler Version 15+) your _system_ still has to have a C++-11 ready version of the standard library.

### Linux, CentOS 7 and similar

CentOS 7 by default comes with a version of GCC and libstdc++ that already fully supports C++-11 enabled. You're good.

When planning on using the Intel C Compiler we suggest version 15.0 or newer, anyway. This version supports C++-11. You're good.

### Linux, pre-CentOS 7 (e.g., CentOS 6.5)

CentOS 6.5 by default comes with versions of GCC and stdlibcpp that do not support C++-11. Even when you're planning on using a C++11-enabled version of Intel compiler (e.g., version 15 or newer) you _still_ need to have a C++-11 enabled version of stdlibcpp installed on your system. To do so, have a look at the "Installing C++-11 devtools on a CentOS 6 machine" section below.

### Mac OSX

We suggest using the most recent version of clang through homebrew.



# Installing C++-11 devtools on a CentOS 6 Machine

A good description of installing the newest version of GCC on a CentOS box is given at http://superuser.com/questions/834862/how-to-install-g-4-9-2-in-cent-os-6-5

To summarize (you can just copy-n-paste this into a bash shell):
    cd /etc/yum.repos.d
    wget http://linuxsoft.cern.ch/cern/scl/slc6-scl.repo
    yum -y --nogpgcheck install devtoolset-3-gcc devtoolset-3-gcc-c++
    scl enable devtoolset-3 bash

