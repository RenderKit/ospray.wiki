# Overview

This page describes how to get, build, and run a OSPRay-enabled version of ParaView.

Though OSPRay comes with a set of model viewers for testing, the ultimate goal for OSPRay is to provide a library that is accessible through existing standard vis tools such as Kitware's ParaView that is widely used all through the scientific visualization community. While a full integration of OSPRay into ParaView would require some additional effort, TACC's visualization group (in particular, Carson Brownlee) have created a ParaView plugin that allows for accessing at least many of OSPRay's features within an off-the-shelf ParaView build.

# Prerequisites

To build and run this OSPRay-enabled ParaView, you need essentially three ingredients:
- The "pvOSPRay" plugin itself (i.e., the plugin into ParaView that uses OSPRay),
- a version of OSPRay that supports that plugin's functionality,
- and the proper version of ParaView for which this plugin was written.

Furthermore, you need
- qt >= 4.7.0

## Getting and building OSPRay

pvOSPRay should be supported by the latest release branch. To get an build:

- Get the latest release (or, if desired, devel branch) from [ospray.github.io](https://ospray.github.io/getting_ospray.html), and put it into, e.g., `~/Projects/ospray`
- Build this version:

        cd ~/Projects/ospray
        mkdir bin
        cd bin
        ccmake ..  # then 'c'onfigure and 'g'enerate
        make -j 16

You should now have `~/Projects/ospray/bin/libospray.so` as well as a few additional libraries.
          
## Getting and building pvOSPRay

Instructions for getting and building pvOSPray can be found at
https://github.com/TACC/pvOSPRay

## Troubleshooting

Build errors related to `QWebPage` not found:
Set `PQWIDGETS_DISABLE_QTWEBKIT` to `ON` in CMake's advanced options.