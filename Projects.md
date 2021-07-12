The NetFPGA-SUME code base comes with a small set of projects to be used as models for building your own, and hence are typically referred to as "reference projects" or "reference designs".

The following is a list of links to the documentation for each of the reference projects in the code base, along with the Acceptance Test:   

### Reference Projects for Ubuntu 2020.4 and Vivado 2020.1
  * [NetFPGA-SUME Acceptance Test](Acceptance-Test-Project-Vivado-2020.1-and-Ubuntu-2020.4)
  * [NetFPGA-SUME Reference NIC](NetFPGA-SUME-Reference-NIC-Vivado-2020.1-and-Ubuntu-2020.4)
  * [NetFPGA-SUME Reference Learning Switch](NetFPGA-SUME-Reference-Learning-Switch-Vivado-2020.1-Ubuntu-2020.4)
  * [NetFPGA-SUME Reference Learning Switch (Lite)](NetFPGA-SUME-Reference-Learning-Switch-Lite-Vivado-2020.1-and-Ubuntu-2020.4)
  * [NetFPGA-SUME Reference Router](NetFPGA-SUME-Reference-Router-Vivado-2020.4-and-Ubuntu-2020.1)

### Reference Projects

  * [NetFPGA-SUME Acceptance Test](Acceptance-Test-Project)
  * [NetFPGA-SUME Reference NIC](NetFPGA-SUME-Reference-NIC)
  * [NetFPGA-SUME Reference Learning Switch](NetFPGA-SUME-Reference-Learning-Switch)
  * [NetFPGA-SUME Reference Learning Switch (Lite)](NetFPGA-SUME-Reference-Learning-Switch-Lite)
  * [NetFPGA-SUME Reference Router](NetFPGA-SUME-Reference-Router)

### Contributed Projects (Contrib. Projects)

  * [Blueswitch](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/Contrib.-Project:-Blueswitch)
  * [Latency Gadget](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/Contrib.-Project:-Latency-Gadget:-delay_mb)
  * [reference_nic_nfmac10g](https://github.com/forconesi/nfmac10g#nfmac10g-open-source-10gbe-mac-for-fpgas)
  * [reference_emu](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/Contrib.-Project:-Reference_emu)
  * [encap_decap](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/Contrib.-Project:-Encap-Decap)

## Getting started with a project: 

Here we consider a reference project (reference_nic) and explain how to build a project from scratch to running the hardware tests.

1. Make sure you clone the latest version of the NetFPGA package. Please ensure that you have the necessary packages installed. The current testing infrastructure is Python based.
<pre>
git clone https://github.com/NetFPGA/NetFPGA-SUME-live.git
</pre>

2. Make sure the ~/tools/settings.sh file is updated in your system. 

 Check if the variables like <tt>SUME_FOLDER, NF_DESIGN_DIR </tt> are set in the right path, e.g.:
<pre>
export NF_PROJECT_NAME=reference_nic
</pre> 
 Try to do an <tt>echo $SUME_FOLDER </tt>, <tt> echo $NF_DESIGN_DIR </tt> refer to the path you want.

 To set up the environment variables, source both relevant settings files, e.g.:
<pre>
source ~/NetFPGA-SUME-live/tools/settings.sh
source /opt/Xilinx/Vivado/2014.4/settings64.sh
</pre>

3. Do a `make` only the first time when you have a fresh repository. It is not necessary to repeat this `make` every time you want to build a new project unless you have made any changes to the IP cores. 
  
<pre>
[root@nf-test109 ~]# cd $SUME_FOLDER 
[root@nf-test109 NetFPGA-SUME-live]# make 
</pre>

4. Program the FPGA with the right bitfile using XMD (Xilinx tool).

 * If you want to run the Hardware tests with the pre-existing bitfile provided in the base repo:
<pre>
[root@nf-test109 reference_nic]# cd bitfiles
[root@nf-test109 bitfiles]# xmd
</pre>
 On the xmd console, use `fpga -f reference_nic.bit` to program the FPGA with the bitfile. Reboot the machine. 

 * If you want to create your own bitfile and run the Hardware tests:
<pre>
[root@nf-test109 reference_nic]# make
[root@nf-test109 reference_nic]# cd bitfiles
[root@nf-test109 bitfiles]# xmd
</pre>
 On the xmd console, use `fpga -f reference_nic.bit` to program the FPGA with the bitfile. Reboot the machine. 

5. Check if the bit file is loaded using the following command. 
<pre>
[root@nf-test109 scripts]# lspci –vxx | grep Xilinx
</pre>
 If you don't see the Xilinx device, you need to reprogram the FPGA and reboot as mentioned earlier.

6. Build the driver for the NetFPGA SUME board and check if the built kernel module is loaded.
When building as non-root user you need to append `sudo` to all commands of the `modules_install` target. 
<pre>
[root@nf-test109 ~]# cd $DRIVER_FOLDER
[root@nf-test109 sume_riffa_v1_0_0]# make all
[root@nf-test109 sume_riffa_v1_0_0]# make install
[root@nf-test109 sume_riffa_v1_0_0]# modprobe sume_riffa
[root@nf-test109 sume_riffa_v1_0_0]# lsmod | grep sume_riffa
</pre>

 Then run `ifconfig -a` to check if you are able to see the 'nfX' interfaces. 

7. Running the test

 The top level file <tt>nf_test.py</tt> file can be found inside <tt>NetFPGA-SUME-live/tools/scripts</tt>. Tests are run using the <tt>nf_test.py</tt> command followed by the arguments indicating if it is a hardware or simulation test and what is the specific test that we would like to run. So when running the test, test mode should be specified (<tt>sim</tt> or <tt>hw</tt>). For instance:
<pre>
[root@nf-test109 scripts]#./nf_test.py hw --major loopback --minor minsize 
</pre>
or
<pre>
[root@nf-test109 scripts]#./nf_test.py sim --major loopback --minor minsize
</pre>
 For a complete list of arguments type <tt>./nf_test.py --help</tt>.

You can find more information related to hardware and simulation tests here: 
* [Simulation tests](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/NetFPGA-SUME-Simulations)
* [HW tests](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/Hardware-Tests) 

The test infrastructure is based on the python. You can find the tests inside the <tt>projects/{project_name}/test</tt> folder.

The 10G NIC on NetFPGA is similar to other NICs. In the following sections, we will show how to run a iperf test between NetFPGA and another machine.