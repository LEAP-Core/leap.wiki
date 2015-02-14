VirtualBox Images
=================

Each image is preloaded with a user “leap” with password “leap”

-   [Ubuntu 12.04 — LEAP 14.08](http://asim.csail.mit.edu/download/vmware/leap-14.08.ova) (2.4GB)

Troubleshooting
---------------

### Non-functioning USB Devices

Virtualbox doesn’t install properly on Ubuntu based machines, and in some cases this can lead to USB peripherals not functioning properly. You must create the group vboxusers and add yourself to it to patch the issue.

### BIOS modification

To run 64-bit virtual machines, you may need to enable virtualization support in your BIOS.
