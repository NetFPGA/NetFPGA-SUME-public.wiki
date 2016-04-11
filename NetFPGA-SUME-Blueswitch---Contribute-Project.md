## Blueswitch - Contribute Project
Blueswitch is a [contrib-project](https://github.com/NetFPGA/NetFPGA-SUME-live/tree/master/contrib-projects) implemented on the NetFPGA-SUME platform. The Blueswitch is a switch implementing multi-table to make it compliant  with an OpenFlow switch of OpenFlow protocol version 1.1 or later. It also implements with shadow tables to address inconsistent problems in the per-packet forwarding process. The Blueswitch works were originally presented in 2015 ANCS conference[1]. More detailed architecture and experiment results can be found in [1].

This page is to provide instructions of the Blueswitch project to run simulation, hw implementation, and tests, as a contrib-project of NetFPGA-SUME platform. The project still needs many features to be developed to support OpenFlow protocol, but we hope that this guidance for running the Blueswitch will help users and developers who are interested in OpenFlow switch hw and sw implementations.

## Project Setup
Before users start the Blueswitch project, they need to setup the basic configurations of the NetFPGA SUME platform. Please refer to [Reference Operating System Setup Guide](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/Reference-Operating-System-Setup-Guide), and [Projects](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/Projects).
   
   1. Setup and source [$SUME_FODER/tools/settings.sh](https://github.com/NetFPGA/NetFPGA-SUME-live/blob/master/tools/settings.sh) and Vivado tool chain.
   
   2. Flow tables in the Blueswitch have been implemented based on Xilinx TCAM. [NetFPGA SUME TCAM IPs](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/NetFPGA-SUME-TCAM-IPs) shows how you can get the IPs from Xilinx web site. Put **xapp1151_Param_CAM.zip** into `$SUME_FOLDER/lib/hw/contrib/cores/` and decompress the core. Run `bash run_update_lib.sh' that updates the Xilinx TCAM and necessary files for the proejct.

   3. The Blueswitch has two IPs, [nf_sume_blueswitch_v1_00](https://github.com/NetFPGA-SUME-live/tree/master/lib/hw/contrib/cores/nf_sume_blueswitch_v1_0_0) and [nf_sume_crossbar_v1_00](https://github.com/NetFPGA-SUME-live/tree/master/lib/hw/contrib/cores/nf_sume_crossbar_v1_0_0). Go to each of the IP directories(nf_sume_blueswitch_v1_0_0 and nf_sume_crossbar_v1_0_0) and run `make` to package the IPs.


## Simulation


## HW Implementation


## HW Test



[1] [Blueswitch: Enabling Provably Consistent Configuration of Network Switches](http://dl.acm.org/citation.cfm?id=2772728), ANCS '15 Proceedings of the Eleventh ACM/IEEE Symposium on Architectures for networking and communications systems.