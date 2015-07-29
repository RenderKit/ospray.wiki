# What is OSPRay

OSPRay is a free, open-source rendering library for software-defined, high-fidelity visualization.

*Software-defined* means that OSPRay runs exclusively on the CPU or CPUs, without needing (or making use of) a GPU other than for displaying the final computed pixels on a screen. OSPRay runs on all recent Intel-Architecture CPU types, and thus runs on laptops, single- and dual-socket workstations, compute nodes in a HPC resource such as Stampede, a dedicated vis cluster, etc.

*High-fidelity* means that OSPRay is built on top of a ray tracing paradigm, and thus allows to more easily use advanced illumination features such as shadows, ambient occlusion, or even full path traced indirect illumination. OSPRay also allows for integrated volume rendering, easier support for transparency, non-polygonal geometry, etc.

Note that OSPRay is not a vis *tool*, but rather a rendering *library* to be integrated into existing vis tools. It is also not a general "realtime ray-tracing" library intended for real-time ray traced games, nor necessarily for photo-realisitic movie- or production rendering. While possibly applicable to either of those at some point in time, the primary focus of OSPRay is, most specifically, high-fidelity visualization.

# The "pvOSPRay" ParaView Plugin

The pvOSPRay ParaView plugin is currently being developed by the Texas Advanced Computing Center (TACC), and is hosted by them as a separate github project under https://tacc.github.io/pvOSPRay .

# Documentation for the sample viewers that come with OSPRay

OSPRay is primarily intended as a rendering *library* that other, off-the-shelf, vis tools (such as ParaView, VisIt, VMD, etc) can use; however, until such integrations are finalized it also comes with a few sample viewers to help high-light its capabilities, and to help us develop the kind of features a existing vis tool may not even support, yet. For more information, follow the respective link(s):

* The GLUT-based OSPRay Model Viewer (ospModelViewer)
* The OSPRay Particle Viewer (ospParticle)