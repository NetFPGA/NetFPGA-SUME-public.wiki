## Known Issues


**Title: Design Flow**

**Type:** Information

**Affected Projects/Modules:** Reference projects

**Description:** Some of the reference projects are currently designed using the block design hierarchies,
while others are using verilog based hierarchies (some of these embed block designs as modules, rather than top). 

**Status:** A single design flow is expected to be adopted in the future.

***

**Title: Reference Router is Missing**

**Type:** Information

**Affected Projects/Modules:** Reference Router project

**Description:** The reference router project is not included in this release

**Status:** Expected to be added in future releases.

***

**Title: Vivado 2014.4**

**Type: Information**

**Affected Projects/Modules:** All

**Description:** The first release is using Vivado 2014.4, which is now outdated.

**Status:** Vivado release is expected to be updated in the future.

***

**Title: Occasional packet corruption in Reference NIC**

**Type:** Bug

**Affected Projects/Modules:** Reference NIC

**Description:**
It was observed inconsistent lengths between RIFFA and the plan from the the 128b meta-information. The real reason for that was that the 128b meta-information was not actually that, the "magic" 0xcafe wasn't there either.
This suggests that it's a flow-control and/ or RIFFA DMA block issue.

**Status:** Under Investigation


***

**Title: Insufficient HW test indications**

**Type:** Enhancement

**Affected Projects/Modules:**All projects

**Description:** The HW test does not provide sufficient indications to understand what went wrong and why,
e.g. which packet had an error, type of error etc.

**Status:** Future enhancement


***

**Title: HW test freezes**

**Type:** Enhancement

**Affected Projects/Modules:**All projects

**Description:**HW test freezes indefinitely if expected packets are not received.

**Status:**Open


***


**Title: Unified Synthesis and Simulation Environment**

**Type:** Enhancement

**Affected Projects/Modules:** Reference NIC/Switch

**Description:** The reference projects currently have separate environments (top hierarchy, tcl script) for simulation and synthesis. The simulation covers only the datapath and not interfaces.

**Status:** Future enhancement

***


**Title: Header checking is missing from simulation**

**Type:**Enhancement

**Affected Projects/Modules:**All projects

**Description:**The simulation framework announces that a test has passed if the axi expected file matches the axi log file.
However, in the generation of the axi expected file, there is (in reference tests) no checking of the headers - e.g. that the length field matches the actual packet length, checksum etc.

**Status:**No plan to add. This is project specific, and users should update this per project/test according to their headers type. 

***

**Title: Syntax check when packaging an IP**

**Type: Enhancement**

**Affected Projects/Modules:** Packaged IPs

**Description:**
When packaging an IP core, Vivado does not indicate syntax errors. It fails to include an HDL file with syntax errors in the ports and parameters (possibly other errors too), and gives the error:

> CRITICAL WARNING: [filemgmt 20-742] The top module "module_name" specified for this project can not be validated. The current project is using automatic hierarchy update mode, and hence a new suitable replacement top will be automatically selected. If this is not desired, please change the hierarchy update mode to one of the manual compile order modes first, and then set top to any desired value.
> …..
>
> ERROR: [fidma register reading bug for reference_niclemgmt 20-730] Could not find a top module in the fileset sources_1.
> ……

**Status:** Future Enhancement

***

**Title: DMA register reading bug for reference_nic**

**Type:** Bug

**Affected Projects/Modules:**Reference NIC

**Description:**
The symptom shows the following:

* Reading for DMA register only will not return a proper value until several times later.

* Then the hardware gets stuck, and register reading is not working at all.
e.g. Try to read 0x44080000 which is the ID using rwaxi:

1. First time returns 0x0000.

2. Second time it returns 0x1ffa.

3. Try other address reading, shows random things, sometimes 0x1ffa and sometimes 0x0000.

**Status:**Open

***

**Title: No access to registers using UART in Reference Switch**

**Type:** Enhancement

**Affected Projects/Modules:** Reference Switch Lite

**Description:** When using UART, only the microblaze can be accessed but not the modules' registers. This is currently not supported by the design.

**Status:** Future Enhancement

***


**Title: Reference Switch does not support DMA packets** 

**Type:** Enhancement

**Affected Projects/Modules:** Reference Switch Lite

**Description:** The reference switch currently uses only 4 ports (nf0-nf3), and the DMA is not used as part of the switch (i.e. to send/receive packets). The DMA is used only for registers access.

**Status:** Future Enahancement

***

**Title:**

**Type:**

**Affected Projects/Modules:**

**Description:**

**Status:**

