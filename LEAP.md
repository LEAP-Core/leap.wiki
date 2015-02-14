LEAP
====

LEAP, which stands for Latency-insensitive Environment for Application Programming, is a set of tools and FPGA operating system style services that provide a platform for the development of FPGA-based applications. To get started with LEAP, you need AWB. Documentation and **installation instructions** are [[awb:|here]]. The examples on that page are all LEAP-based designs. If you are feeling lazy, VirtualBox images can be downloaded [[VirtualBoxImages|here]].

LEAP facilities
---------------

One of the chief difficulties in developing for FPGAs is interfacing with the physical devices attached to the FPGA. LEAP abstracts the physical devices using a set of simple abstraction layers. Additionally LEAP provides a library of generally useful services built on top of these abstraction layers. LEAP facilities include:

### [[Communications Services]]  

* [[soft\_connections| SoftConnections]] modular interconnect, supporting latency-insensitive channel-based communications among multiple heterogeneous platforms  
* [[RRR]]-based remote request response protocol

### [[Memory services]]  

* [[Scratchpads| LEAP Scratchpads]], an abstract interface to memory  
* [[Coherent Scratchpads| Coherent Scratchpads]], extending LEAP scratchpads to support shared memory in FPGA

### [[Service Libraries]]

LEAP provides multiple service libraries built on top of its communications services. Some include:

-   [[STDIO]]
-   [[Dynamic parameters]]
-   [[Debugging support]]

LEAP layers on top of various physical platforms by replying on a standard low-level interface provided by various physical board-specific [[platforms:|platforms]].

Configuration
-------------

As with all AWB-based projects the build process for a LEAP design involves a configuration step where a sub-set of .awb modules from the module pool are collected into a build tree where Make (or SCons) can be invoked. A description of this process and the facilities provided is [[configuration|here]], including a description of the modular [[Build Pipeline]]. LEAP also supports a simple FPGA programming and management tool, [[leap-fpga-ctrl]].

Platform Support
----------------

LEAP supports a number of commercially available platforms including:

### Xilinx-based platforms  

* [[awb:XUPV5|Xilinx XUPV5]]  
* [[leap-platforms:ML605\_and\_VC707|Xilinx ML605]]  
* [[leap-platforms:ML605\_and\_VC707|Xilinx VC707]]

### Altera-based platforms

-   [[leap-platforms:Generic Altera|Generic Altera]]

[[MultiFPGA|Multiple FPGA]] configurations of these systems are also supported.

Running a LEAP Program
----------------------

A basic tutorial for running a LEAP program can be found [[LEAP Tutorial|here]].

Documents
---------

Papers:

-   document\#26
-   document\#22
-   document\#3
-   document\#15
-   document\#28
-   document\#25

Talks:  

* [LEAP overview slides](http://asim.csail.mit.edu/redmine/attachments/148/201306_HAsim_ISCA_04_LEAP.pptx)

Doxygen:  

* [Automatically generated](http://asim.csail.mit.edu/redmine/projects/leap/embedded/index.html) from LEAP sources

Bluespec
--------

LEAP is written in Bluespec System Verilog. Applications written in Bluespec can take advantage of all LEAP features. Applications written in any synthesizable language can connect to LEAP services through shims.

-   [Bluespec documentation](http://wiki.bluespec.com/Home/BSV-Documentation)
-   [Getting started](http://wiki.bluespec.com/Home/Getting-Started)
-   Very brief [Bluespec introduction](http://asim.csail.mit.edu/redmine/attachments/download/152/201403_Bluespec_Bare_Minimum.pptx) for LEAP users

Tutorials
---------

We will be presenting a [[Tutorial\_FPL2014|LEAP tutorial]] at [FPL 2014](http://www.fpl2014.org/) in Munich, Germany.
