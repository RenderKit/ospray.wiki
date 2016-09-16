# Overview

OSPRay has multiple backends to use different types of hardware when rendering. Currently there are 3 backends: local, COI, and MPI. By default, OSPRay uses the local CPUs which the application calling OSPRay is running on. Here we show how to use the MPI backend with our sample viewers, specifically how to use multiple nodes in a cluster as the device which OSPRay dispatches all API calls to.

It is recommended to use the latest release of OSPRay, which is whatever 'master' points to.

# Prerequisites

In addition to the standard build requirements of OSPRay, you must have the following items available in your environment in order to build/run OSPRay in MPI mode:

* An MPI enabled environment, such as a cluster
* An MPI implementation you can build against which allows multi-threading (i.e. Intel MPI, MVAPICH2, etc...)

# Building MPI enabled OSPRay

The following options must be enabled when building CMake. Options can be enabled on the command line (with -D...) or through a gui (ccmake, cmake-gui)

* OSPRAY_BUILD_MPI_DEVICE=ON (enables MPI device)

You can then inspect the CMake values of MPI* to make sure that CMake found your MPI build environment correctly.

If you are interested in data-distributed volume rendering, you should also enable

* OSPRAY_EXP_DATA_PARALLEL=ON

Note that this option will likely go away in the future, with data parallel rendering always built when the MPI device is built.

# Running the viewers

The viewers are setup to be launched in two different setups. In either setup, the application must pass --osp:mpi on the command line to enable the MPI rendering backend.

## Option 1: single MPI launch

OSPRay is initialized with the ospInit() function call which takes command line arguments in and configures OSPRay based on what it finds. In this setup, the app is launched across all ranks, but workers will never return from ospInit(), essentially turning the application into a worker process for OSPRay. Here's an example of running the ospVolumeViewer data-replicated, using 'c1-c4' as compute nodes and localhost the process running the viewer itself:

`$ mpirun -perhost 1 -hosts localhost,c1,c2,c3,c4 ./ospVolumeViewer ~/data/magnetic-512-volume/magnetic-512-volume.osp --osp:mpi -showframerate`

## Option 2: separate app/worker launches

The second option is to explicitly launch the app on rank 0 and worker ranks on the other nodes. This is done by running 'ospray_mpi_worker' on worker nodes and the application on the display node. Here's the same example above using this syntax:

`$ mpirun -perhost 1 -hosts localhost ./ospVolumeViewer ~/data/magnetic-512-volume/magnetic-512-volume.osp --osp:mpi -showframerate : -hosts c1,c2,c3,c4 ./ospray_mpi_worker --osp:mpi`

# Running in data-distributed mode

OSPRay has an experimental implementation of data-distributed volume rendering. If the code was built with this feature enabled (see above), OSPRay will track an environment variable (OSPRAY_DATA_PARALLEL) which will determine the dimensions used for each block of data in the volume. OSPRay then takes these blocks and round-robin assigns them to worker nodes until the entire volume is covered by worker nodes. The expected syntax is XxYxZ to tell OSPRay block dimensions distributing volumes. Thus to have a 2x3x4 block size, set OSPRAY_DATA_PARALLEL=2x3x4.