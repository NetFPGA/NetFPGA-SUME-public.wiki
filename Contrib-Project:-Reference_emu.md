## Reference_emu - Contribute Project
_Reference_emu_ is a [contrib-project](https://github.com/NetFPGA/NetFPGA-SUME-live/tree/master/contrib-projects) implemented on the NetFPGA-SUME platform, using [kiwi](http://www.cl.cam.ac.uk/~djg11/kiwi/).   
[Kiwi](http://www.cl.cam.ac.uk/~djg11/kiwi/) is a High-Level Synthesis (HLS) system that primarily generates FPGA designs from C# source code. Kiwi was a collaborative project between the University of Cambridge Computer Laboratory and Microsoft Research Limited, headed by David Greaves (UoCCL) and Satnam Singh (MRL).    
The main idea behind the reference_emu contrib-project, is to replace the Output Port Lookup logic of the NetFPGA's reference datapath with the generated verilog code of the kiwi compiler (kiwic). In other words, you will program in C# and you will have your hardware design. The kiwic has not been officially release yet.     
The reference_emu contrib-project has been set up based on the [reference_nic](https://github.com/NetFPGA/NetFPGA-SUME-dev/tree/master/projects/reference_nic) project and supports currently 3 designs:   

1. emu_icmp_echo (ICMP echo-responder)
2. emu_memcached_binary (Memcached Server, UDP, binary protocol, SET/GET/DELETE) _*CAM is required_
3. emu_memcached_ascii (Memcached Server, UDP, ascii protocol, SET/GET/DELETE) _*CAM is required_
    
Each of these projects has been implemented in C# and have been compiled with the kiwic.   
The C# source code and the generated verilog code is located under this [directory](https://github.com/NetFPGA/NetFPGA-SUME-live/blob/master/lib/hw/contrib/cores/emu_output_port_lookup_v1_0_0/hdl).   

## Project Setup   

Before start the emu_reference project, you need to setup the basic configurations of the NetFPGA SUME platform. Please refer to [Reference Operating System Setup Guide](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/Reference-Operating-System-Setup-Guide) and [Projects](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/Projects).  

1. Edit and source the [settings.sh](https://github.com/NetFPGA/NetFPGA-SUME-live/blob/master/tools/settings.sh) and Vivado tool chain.
2. Make the standard (std) cores.
  * `cd $SUME_FOLDER`
  * `make`
3. Prepare the [emu_output_port_lookup_v1_0_0](https://github.com/NetFPGA/NetFPGA-SUME-live/blob/master/lib/hw/contrib/cores/)   
`cd $SUME_FOLDER/lib/hw/contrib/cores/emu_output_port_lookup_v1_0_0/`
  * emu_icmp_echo     
    Modify the [emu_output_port_lookup.tcl](https://github.com/NetFPGA/NetFPGA-SUME-live/blob/master/lib/hw/contrib/cores/emu_output_port_lookup_v1_0_0/emu_output_port_lookup.tcl), **comment** lines 132-133 (CAM IP core instatiation).      
    Modify the [emu_output_port_lookup.v](https://github.com/NetFPGA/NetFPGA-SUME-live/blob/master/lib/hw/contrib/cores/emu_output_port_lookup_v1_0_0/hdl/emu_output_port_lookup.v), **comment** lines 250-263 (CAM module).    
    `cp hdl/emu_icmp_echo.v hdl/Emu.v`
  * emu_memcached_binary, emu_memcached_ascii   
    Install the [CAM](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/NetFPGA-SUME-TCAM-IPs).   
    Modify the [emu_output_port_lookup.tcl](https://github.com/NetFPGA/NetFPGA-SUME-live/blob/master/lib/hw/contrib/cores/emu_output_port_lookup_v1_0_0/emu_output_port_lookup.tcl), **uncomment** lines 132-133 (CAM IP core instatiation).    
    Modify the [emu_output_port_lookup.v](https://github.com/NetFPGA/NetFPGA-SUME-live/blob/master/lib/hw/contrib/cores/emu_output_port_lookup_v1_0_0/hdl/emu_output_port_lookup.v), **uncomment** lines 250-263 (CAM module).    
    `cp hdl/emu_memcached_binary.v hdl/Emu.v` __or__ `cp hdl/emu_memcached_ascii.v hdl/Emu.v`   
  * `cd make`   

## Simulation
  * emu_icmp_echo    
    `$SUME_FOLDER/tools/scripts/nf_test.py sim --major icmp --minor echo`   
  * emu_memcached_binary, emu_memcached_ascii   
    `$SUME_FOLDER/tools/scripts/nf_test.py sim --major memcached --minor binary`   
    `$SUME_FOLDER/tools/scripts/nf_test.py sim --major memcached --minor ascii`  

## Hardware
  * emu_icmp_echo    
    `$SUME_FOLDER/tools/scripts/nf_test.py hw --major icmp --minor echo`   
  * emu_memcached_binary, emu_memcached_ascii   
    `$SUME_FOLDER/tools/scripts/nf_test.py hw --major memcached --minor binary`   
    `$SUME_FOLDER/tools/scripts/nf_test.py hw --major memcached --minor ascii`   

__OR__ follow this [guide](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/Projects#getting-started-with-a-project).
 