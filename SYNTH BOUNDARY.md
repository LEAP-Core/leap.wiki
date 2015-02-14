SYNTH BOUNDARY
==============

The SYNTH\_BOUNDARY directive in LEAP denotes the presence of a latency-insensitive module.

Syntax Example
--------------

SYNTH\_BOUNDARY must be declared as a parameter in a [[awb:Awb\_file|.awb]] file. Unlike normal parameters, the SYNTH\_BOUNDARY parameter is handled specially and may be declared more than once. The following .awb shows a simple example of the syntax for declaring a SYNTH\_BOUNDARY.

    %name Test application
    %desc A simple syntax example

    %provides connected_application

    %public  Test.bsv

    %param SYNTH_BOUNDARY mkConnectedApplication "name of synthesis boundary"

The corresponding Bluespec module declaration in `Test.bsv` looks like:

    module [CONNECTED_MODULE] mkConnectedApplication (Empty);

SYNTH\_BOUNDARY modules must have an `Empty` interface. Intuitively, this means that the module has no external interface. However, a SYNTH\_BOUNDARY module may be CONNECTED\_MODULE, meaning that it may have an arbitrary number of [[awb:AWB\_tutorial\_on\_using\_soft\_connections| soft connections]] coming in to or going out of the module in the hidden CONNECTED\_MODULE interface. These hidden FIFO interfaces will be managed internally by the LEAP compilation flow.

SYNTH\_BOUNDARY Compilation
---------------------------

![](https://asim.csail.mit.edu/redmine/attachments/138/logicalhierarchy.svg)

The above diagrams shows the syntactic structure of a LEAP hardware design. There are three SYNTH\_BOUNDARIES, namely mkConnectedApplication, mkA, and mkB which communicate via soft connection, shown in the diagram as dotted arrows. At compile time, LEAP will flatten the hierarchical design into three separate Verilog modules, as shown in the diagram below.

![](https://asim.csail.mit.edu/redmine/attachments/139/logicalflattened.svg)

Finally, LEAP will replace the logical soft connections with physical FIFOs. This design is then fed into the backend implementation tools to produce an FPGA implementation.
