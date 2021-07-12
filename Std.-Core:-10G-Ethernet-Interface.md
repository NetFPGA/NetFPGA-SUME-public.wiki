## Name

nf_10ge_interface

## Version

v1.00

## Author

Yury Audzevich

Jong Hun Han

Noa Zilberman

## Type

IP core (HW)

## Location

lib/hw/std/cores/nf_10ge_interface_v1_0_0

## Interface Types

AXI4-Stream

AXI-Lite 

## Busses

M_AXIS:  Master AXI4-Stream bus, Variable width - Rx Data (From the network to the host)

S_AXIS:  Slave AXI4-Stream bus, Variable width - Tx Data (From the host to the network)

S_AXI: Slave AXI4-Lite

## Parameters

C_M_AXIS_DATA_WIDTH: Data width of the master AXI4-Stream data bus.

C_S_AXIS_DATA_WIDTH: Data width of the slave AXI4-Stream data bus.

C_M_AXIS_TUSER_WIDTH: Data width of the master TUSER bus.

C_S_AXIS_TUSER_WIDTH: Data width of the slave TUSER bus.

C_DEFAULT_VALUE_ENABLE : Use default source and destination port values.

C_DEFAULT_SRC_PORT : Default source port value.

C_DEFAULT_DST_PORT : Default destination port value.

C_BASEADDR: Base address value of the core.

## Register map

This module uses register infrastructure Ver 1.00, please refer to [here](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/Registers-Infrastrcture) for more details.

0x0 : ID - Block ID

0x4 : VERSION - Block Version

0x8 : FLIP - Returns the negative value of a written register

0xC: DEBUG - Debug register, returns the written value plus a preconfigured value

0x10: INTERFACEID - Interface Port Number

0x14 : PKTIN - Total number of incoming packets

0x18: PKTOUT - Total number of outgoing packets

0x1C: MACSTATUSVECTOR - MAC status vector

0x20: PCSPMASTATUS - PCS and PMA status vector

0x24 - 0x58: PCSPMASTATUSVECTOR0 to PCSPMASTATUSVECTOR13 - PCS and PMA 448bit status vector

## Description

The 10G Interface block receives incoming serial data from the SFP ports and converts it to a 256-bit AXI Stream interface toward the NetFPGA data path.

The block is based on the Xilinx' AXI 10G Ethernet subsystem IP. This IP includes the PMA, PCS and MAC of the 10G interface, and operates on 156.25MHz clock. 
The IP used in this module **does not** include shared logic.

Data going out from the Xilinx's 10G subsystem, enters a 64-b data FIFO, and from there enters a submodule which adds metadata to every packet. The metadata is written into the TUSER field and includes the source and (default) destination port of a packet. Once the metadata is added, the 64b-wide AXI steam bus, is converter to 256b, matching the NetFPGA internal datapath, and the information is forwarded toward the input arbiter.

The module also includes a registers module, allowing simple debug and access to the 10G subsystem status vectors.

## Sub-Core Reference

[Xilinx AXI 10G Ethernet Subsystem](http://www.xilinx.com/support/documentation/ip_documentation/axi_10g_ethernet/v2_0/pg157-axi-10g-ethernet.pdf)

[Xilinx FIFO generator](http://www.xilinx.com/products/intellectual-property/fifo_generator.html#overview)

## Licenses
You will need a Xilinx 10G MAC license to generate this core

The part number EF-DI-10GEMAC-SITE while ordering LogiCORE, 10G Ethernet MAC (10GEMAC) license is [obsoleted](http://media.digikey.com/pdf/PCNs/Xilinx/XCN16020(v1.0).pdf).  

You are requested to use part number  EF-DI-25GEMAC-SITE to order your license for the ethernet subsystem. This corresponds to LogiCORE, 10G/25G Ethernet MAC/PCS (25GEMAC). 