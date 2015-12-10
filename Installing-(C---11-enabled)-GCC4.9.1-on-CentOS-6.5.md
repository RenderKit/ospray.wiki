Starting with version 0.9, building OSPRay requires a C++-11 enabled system. CentOS 7 has this by default, but CentOS 6 users have to install a version of GCC (4.8.2 or newer, plus the corresponding development tools) to make this work.

A good and detailed description of installing the newest version of GCC on a CentOS box is given at http://superuser.com/questions/834862/how-to-install-g-4-9-2-in-cent-os-6-5

To summarize (you can just copy-n-paste this into a root bash shell):

    cd /etc/yum.repos.d
    wget http://linuxsoft.cern.ch/cern/scl/slc6-scl.repo
    yum -y --nogpgcheck install devtoolset-3-gcc devtoolset-3-gcc-c++
    scl enable devtoolset-3 bash

For my CentOS 6.5 system, this worked without a hitch.