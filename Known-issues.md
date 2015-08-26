## Known Issues
***

* Occasional packet corruption

It was observed inconsistent lengths between RIFFA and the plan from the the 128b meta-information. The real reason for that was that the 128b meta-information was not actually that, the "magic" 0xcafe wasn't there either.
This suggests that it's a flow-control and/or RIFFA DMA block issue.

***

* Insufficient HW test indications

The HW test does not provide sufficient indications to understand what went wrong and why,
i.e. it indicates number of errors, but not what went wrong and/or why
PCAP files should not be the first line of debug - basic failure information is required before that (e.g. packet number that failed)
Registers error information is not sufficient (currently just indicates a register error)

***

* HW test freezes

HW test freezes indefinately if expected packets are not received

***

* HW test does not dump registers information

Dump registers information during hw test

***

* Header checking is missing from simulation

The simulation framework announces that a test has passed if the axi expected file matches the axi log file.
However, in the generation of the axi expected file, there is (in reference tests) no checking of the headers - e.g. that the length field matches the actual packet length, checksum etc.
These are probably just a matter of calling the right scapy options.
This is an enhancement that can help many users, esp. those that modify the packet's contents.

***

* Syntax check when packaging an IP

When packaging an IP core, Vivado does not indicate syntax errors. It fails to include an HDL file with syntax errors in the ports and parameters (possibly other errors too), and gives the error:

> CRITICAL WARNING: [filemgmt 20-742] The top module "module_name" specified for this project can not be validated. The current project is using automatic hierarchy update mode, and hence a new suitable replacement top will be automatically selected. If this is not desired, please change the hierarchy update mode to one of the manual compile order modes first, and then set top to any desired value.
> …..
> ERROR: [filemgmt 20-730] Could not find a top module in the fileset sources_1.
> ……

***


