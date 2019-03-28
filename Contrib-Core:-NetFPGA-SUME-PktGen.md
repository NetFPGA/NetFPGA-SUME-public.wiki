## Name

nf_sume_pktgen

## Version

v1.0.0

## Author

Pietro Bressana

## Type

Contrib IP core (HW)

## Location

lib/hw/contrib/cores/nf_sume_pktgen_v1_0_0/

## Interface Types

AXI4-Stream

AXI-Lite 

## Busses

M_AXIS:  Master AXI4-Stream bus, Variable width

S_AXI: Slave AXI4-Lite

## Parameters

C_M_AXIS_DATA_WIDTH: Data width of the master AXI4-Stream data bus.

C_M_AXIS_TUSER_WIDTH: Data width of the master TUSER bus.

## Register map

0x0 : ID - Block ID

0x4 : VERSION - Block Version

0x8 : RESET

0xC : FLIP - Returns the negative value of a written register

0x10 : DEBUG - Debug register, returns the written value plus a preconfigured value

0x14 : PKTIN - Total number of incoming packets

0x18 : PKTOUT - Total number of outgoing packets

## Description

This core allows internal packet injection at full speed (~50Gbps). Generated packets are blank, i.e. data is all zeros. Metadata is customizable. Packet generation can be configured and triggered using "genpkts.sh" script. Metadata bus is extended to 256b.