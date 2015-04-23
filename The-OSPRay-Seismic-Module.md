# Overview

The OSPRay seismic module enables several seismic data formats (SEG-Y, Stanford SEP, DDS, etc.) to be loaded through the loaders module and the example volume viewer application (ospVolumeViewer). The module makes use of the FreeDDS library, which is available at [ http://www.freeusp.org/DDS/download.php]( http://www.freeusp.org/DDS/download.php). To build the seismic module, first download the DDS_src.2011-07-15.tgz file and extract the source. FreeDDS needs to be built with the “-fPIC” flag to be linked with OSPRay, which is not enabled by default. Edit the DDS.2011-07-15/src/lib/host/MakeArchMacro file to add the “-fPIC” flag using the command:

    sed -i "s/CFLAGS=/CFLAGS= -fPIC /g" DDS.2011-07-15/src/lib/host/MakeArchMacro

Afterward, build and install FreeDDS according to its included README.

The seismic module can now be enabled in the OSPRay build. Set the DDSROOT environment variable to the location of your FreeDDS installation:

    export DDSROOT=~/local/DDS.2011-07-15

Then, run CMake to configure your OSPRay build. Make sure the volume viewer, loaders module and seismic module are enabled through the OSPRAY_APPS_VOLUMEVIEWER, OSPRAY_MODULE_LOADERS and OSPRAY_MODULE_SEISMIC flags, respectively. The location of the required DDS components should be detected automatically. Complete the build to generate the new modules.

The volume viewer can then be launched with the additional “-module seismic” flag to enable loading of seismic data files. The seismic data files should be referenced within a “.osp” files as usual, for example:

    data.osp:

    <volume>
      <filename> data.sgy </filename>
    </volume>

Then, run the volume viewer as:

    ./ospVolumeViewer data.osp -module seismic

# Troubleshooting 

Building FreeDDS requires an MPI environment. You may need to install a development package, for example ‘openmpi-devel’, for the build to succeed.
