Compilation Overview
====================

Initialization
--------------

LEAP compilation begins with a top level SCons file, located in program build directory:

       WORKSPACE_NAME/build/default/MODEL_NAME/pm/SConstruct

The top level SConstruct contains a representation of the full program source, which is converted by the build pipeline into a ModuleList.

Interface compilation
---------------------

The first stage of LEAP compilation is producing the interface between host and FPGA, [[RRR]].
