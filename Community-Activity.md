# Q3 / 2015

### Cambridge Development team

*Contact*:

We are currently focused on the Infrastructure for NetFPGA-SUME and designing the reference projects.
We intend to port to NetFPGA-SUME also the Blueswitch project and OSNT.

We will run a few events in the upcoming months, in [SIGCOMM](http://conferences.sigcomm.org/sigcomm/2015/tutorial-ohwn.php), [FPL](http://fpl2015.org/?page=tutorials#t1), and the [Technion](http://www.cl.cam.ac.uk/research/srg/netos/netfpga/workshop/technion-august-2015/). All the material from these events will become available online afer the events.  


### Technische Universität Darmstadt

*Contact*:

We have an operational reference platform (Vivado 2015.2) with working 10G interfaces. It is based on 4x the 10 Gigabit Ethernet Subsystem (v3.0). Interface 1 has got the shared logic included and provides it to Interface 2-4.

We currently have:
- Full line-rate Tx/Rx support,
- Link/Act LED support,
- A simple AXI4-Stream packet generator as the first proof-of-concept network function,
- Debugging support for the board's and the core's status signals, which - if enabled - are periodically sent out in an Ethernet frame on one of the ports, and can be decoded by a receiving instance with a Python script. The output packet also contains the first 24 bytes of the last received frame.

Currently we don't have plans to make use of PCIe, as we target to use the card in a standalone, network-attached-only mode. The implementation of a simple IP-based load balancer is currently in progress. In the future, we plan to work on (or merge with the official project):

- Usage of the DDR memory interface
- Partial Reconfiguration support

The project currently can not be added to the repository due to license issues, but we are happy to contribute it to the NetFPGA community.