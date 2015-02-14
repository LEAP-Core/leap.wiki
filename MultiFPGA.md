MultiFPGA
=========

Model of Computation
--------------------

The LEAP multiFPGA compiler operates on programs consisting of latency-insensitive modules.

This model of computation are similar to [Kahn Process Networks](http://en.wikipedia.org/wiki/Kahn_process_networks) . However, latency-insensitive channels do not have blocking reads.

LIM Compilation Flow
--------------------

LIM compilation has a strong correspondence to the compilation of [[SYNTH\_BOUNDARY]] for a single FPGA. Indeed, LIM compilation targeting a single FPGA is functionally equivalent to the basic LEAP [[soft\_connections| soft connections]] compilation flow.

Input Files
-----------

The multiple FPGA compiler accepts all LEAP connected\_applications describe in terms of AWB .apm files. In addition to the .apm describing the program, two additional input files are required:

-   [[Environment Description File|Environment File]] describing the set of FPGAs to which the program will be mapped

-   [[Platform Mapping File|Mapping File]] describes how the program will be mapped onto the environment. Eventually this will be automated.

Documentation
-------------

document\#15 (FPGA ’12)

document\#17 (MIT ’12)
