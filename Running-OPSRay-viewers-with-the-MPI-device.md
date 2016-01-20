# Overview

OSPRay has multiple backends to use different types of hardware when rendering. Currently there are 3 backends: local, COI, and MPI. By default, OSPRay uses the local CPUs which the application calling OSPRay is running on. Here we show how to use the MPI backend with our sample viewers, specifically how to use multiple nodes in a cluster as the device which OSPRay dispatches all API calls to.

# Prerequisites

In addition to the standard build requirements of OSPRay, you must have the following items available in your environment in order to build/run OSPRay in MPI mode:

* An MPI enabled environment, such as a cluster
* An MPI implementation you can build against which allows multi-threading (i.e. Intel MPI, MVAPICH2, etc...)

# CMake build options

The following options must be enabled when building CMake. Options can be enabled on the command line (with -D...) or through a gui (ccmake, cmake-gui)

* OSPRAY_BUILD_MPI_DEVICE=ON (enables MPI device)

You can then inspect the CMake values of MPI* to make sure that CMake found your MPI build environment correctly.

If you are interested in data-distributed volume rendering, you should also enable

* OSPRAY_EXP_DATA_PARALLEL=ON

Note that this option will likely go away in the future, with data parallel rendering always built when the MPI device is built.

# Running the viewers

The viewers are setup to be launc

## Option 1, single MPI launch