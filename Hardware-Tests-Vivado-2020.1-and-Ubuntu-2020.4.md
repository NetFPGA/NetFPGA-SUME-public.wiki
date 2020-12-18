This section will mainly focus on the system requirements, setting-up and running hardware tests for reference projects.

Section 1 - System Requirements
===================================

**Hardware requirements**

* You should have a fully functional NetFPGA-SUME machine. Please refer to the [Getting started guide](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/Getting-Started-Guide) and [acceptance test project](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/Acceptance-Test-Project) for more help. 

The following are the components required for doing the Hardware tests:

1. NetFPGA-SUME card
2. 10G NIC card
3. SFP+ transceivers
4. fiber optical cables (loopback and crossover)

![](fiber_transceivers.jpg)

While doing the Hardware Tests users have to be very careful in getting the connections right. Else the test won't pass and will report an error. Following guidelines are suggested but many more can be included.

1. Ensure that the SFP+ transceivers are properly connected to the SFP+ cage of the NetFPGA board.
2. Check if the fiber connections are intact. Take proper precautions and handle the fiber with care, as any damage to them can result in failed tests.

**Software requirements**

1. Make sure you clone the latest version of the NetFPGA package.
Please ensure that you have the necessary packages installed.
The current Hardware testing infrastructure is Python based.
<pre>
git clone https://github.com/NetFPGA/NetFPGA-SUME-live.git
</pre>
**Note**: Update your settings with the ~/tools/settings.sh file provided in your clone. You will also need to configure and disable the following: 

* configure interface names with [netplan](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/Network-Setup-for-Ubuntu-2020.4-LTS#configure-netplan)
* disable [Avahi daemon](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/Network-Setup-for-Ubuntu-2020.4-LTS#disable-avahi-daemon)
* disable [IPv6](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/Network-Setup-for-Ubuntu-2020.4-LTS#disable-ipv6)

This will stop the interference of traffic from the above application with the test traffic generated through scapy.
To set up the environment variables, source both relevant settings files, e.g.:

<pre>
source ~/NetFPGA-SUME-live/tools/settings.sh
source /opt/Xilinx/Vivado/2020.1/settings64.sh
</pre>

2. Do a make cores.
<pre>
[user@nf-test109 ~]# cd $SUME_FOLDER 
[user@nf-test109 NetFPGA-SUME-live]# make 
</pre>

3. Program the FPGA with the right bitfile using xsct (Xilinx tool).

- If you want to run the Hardware tests with the pre-existing bitfile provided in the base repo:
<pre>
[user@nf-test109 reference_nic]# cd bitfiles
[user@nf-test109 bitfiles]# xsct
</pre>
On the xsct console, use `connect` and then `fpga -f reference_switch_lite.bit` to program the FPGA with the bitfile and `exit` to close xsct console. Reboot the machine. 

- If you want to create your own bitfile and run the Hardware tests:
<pre>
[user@nf-test109 reference_nic]# make
[user@nf-test109 reference_nic]# cd bitfiles
[user@nf-test109 bitfiles]# xsct
</pre>
On the xsct console, use `connect` and then `fpga -f reference_switch_lite.bit` to program the FPGA with the bitfile and `exit` to close xsct console. Reboot the machine. 

4. Check if the bit file is loaded using the following command. 
<pre>
[user@nf-test109 scripts]# lspci –vxx | grep Xilinx
</pre>
If you don't see the Xilinx device, you need to reprogram the FPGA and reboot as mentioned earlier.

5. Build the driver for the NetFPGA SUME board.
<pre>
[user@nf-test109 ~]# cd $DRIVER_FOLDER
[user@nf-test109 sume_riffa_v1_0_0]# make all
[user@nf-test109 sume_riffa_v1_0_0]# sudo make install
[user@nf-test109 sume_riffa_v1_0_0]# sudo modprobe sume_riffa
</pre>

Then run `ip a` to check if you are able to see the 'nfX' interfaces. 
 
 
Section 2 - Test directory file structure
==========================================

1. All the tests for the project should be inside the specific project folder. For example all the tests inside the reference_nic project can be seen by going inside the test folder.

<pre> cd NetFPGA-SUME-live/projects/reference_nic/test </pre>

The following shows the tree structure of the test folder.
<pre>
 test
    ├── both_loopback_minsize
    │   └── run.py
    ├── both_loopback_maxsize
    │   └── run.py
    ├── connections
    │   └── conn
    └── global
        └── setup
</pre>

2. `connections` is the connections folder, where connections file for the project can be placed.
A connection file specifies how the network interfaces are physically connected. The connection file is formatted with one connection per line, where the connection is specified by <tt>nfX:ethY</tt>, denoting that the interface <tt>nfX</tt> should be physically connected to <tt>ethY</tt>.<tt>nfX</tt> are the interfaces of NetFPGA and <tt>ethY</tt> are the interfaces of 10G NIC.  
   
ie. For hw tests in reference_nic, the <tt>nfX</tt> are connected back to <tt>nfX</tt> interfaces (loopback tests) and the corresponding <tt>conn</tt> file will have the following configuration.   
<pre>
nf0:nf0
nf1:nf1
nf2:nf2
nf3:nf3
</pre>

![](hw_loopback.jpg)

For hw tests in reference_switch, reference_switch_lite, reference_router, the <tt>nfX</tt> are connnected to <tt>ethX</tt> interfaces, the corresponding <tt>conn</tt> file will have the following configuration.

<pre>
nf0:eth2
nf1:eth3
nf2:
nf3:
</pre>

![](hw_crossover.jpg)

**Note**: `nf3` is the interface of NetFPGA-SUME card closest to the PCIe and `nf0` is the farthest from the PCIe. In this example, `eth2` is the interface of 10G-NIC card closest to the PCIe and `eth3` is the farthest. Please ensure that you change this according to your system configuration.

You can check the interfaces' configuration of your system using the following script: <pre>~/NetFPGA-SUME-live/tools/scripts/interface_config/nf_interface_config.py</pre> This is used to create customized <tt>conn</tt> and <tt>setup</tt> configuration files based on your interfaces. The generated <tt>conn</tt> and <tt>setup</tt> files need to be placed in the projects's test folder, replacing the existing <tt>conn</tt> and <tt>setup</tt> files. 

3. `global` is the folder which contains the <tt>setup</tt> script. The script is used to configure the IP address for the interfaces while running the hardware tests. The IP's are hard-coded in this file.
But the user has to remain concious that they will have to change the file if their interfaces are different(having a different <tt>X</tt> in <tt>ethX</tt>) or if they want to configure different IP address for the interfaces.

4. All the tests for the project have a specific naming convention. Test directories should be named `both_<major>_<minor>` if they can be run in both simulation and hardware,
`hw_<major>_<minor>` if they can be run only on hardware and `sim_<major>_<minor>` if they can be run only as simulation. Neither major or minor can have underscores in their name, nor can they be left blank. Inside each specific test folder, there is a <tt>run.py</tt>.

5. `run.py` is the executable scripts which runs the test. The  <tt>run.py</tt> calls other functions in the <tt>NFTest</tt> library. It is important to know what arguments needs to be passed to the  <tt>run.py</tt> along with the tests, so that the system can perform the tests as simulation only, hardware only or both.

Section 3- Running the tests
=============================

1. Make sure the ~/tools/settings.sh file is updated in your system. 

2. Check if the variables like <tt>SUME_FOLDER</tt>, <tt>NF_DESIGN_DIR </tt> are set in the right path. Try to do an <tt>echo $SUME_FOLDER </tt>, and <tt> echo $NF_DESIGN_DIR </tt> and see if they refer to the place you want.

3. Running the test

The top level file <tt>nf_test.py</tt> file can be found inside <tt>NetFPGA-SUME-live/tools/scripts</tt>.

Tests are run using the <tt>nf_test.py</tt> command followed by the arguments indicating if it is a HW or sim test and what is the specific test that we would like to run. So when running the test, test mode should be specified (<tt>sim</tt> or <tt>hw</tt>). Other parameters include

* -- major &lt;string&gt;
* -- minor &lt;string&gt;

For instance : <pre>
sudo -E env PYTHONPATH=`echo $PYTHONPATH` zsh -c 'source /opt/Xilinx/Vivado/2020.1/settings64.sh && ./nf_test.py hw --major loopback --minor minsize '</pre> 

where `-E` passes set environment variables such as `NF_DESIGN_DIR` to `sudo`. Similarly `env PYTHONPATH` and `source setting64.sh` pass `$PYTHONPATH` (need by NFTest library) and Vivado paths to `sudo`. `sudo` is required to open a socket and to send packets through a device under test.

For a complete list of arguments type <tt>nf_test.py --help</tt>

You can also use the [register_read script](https://github.com/NetFPGA/NetFPGA-SUME-live/blob/master/projects/reference_nic/sw/host/apps/register_read.sh) to view the contents of the register and how it is affected by running a specific test.

1. We have sume_reg.c which has the following functions regread, regwrite and regread_expect. This can be found inside <tt>NetFPGA-SUME-live/lib/sw/std/hwtestlib</tt>. There is a Makefile which creates a shared library (<tt>libsume.so</tt>) of sume_reg.c. This shared library is used in the python infrastructure for register operations.
Following are the use case for the functions in python inside the <tt>run.py</tt>
<pre>
rres1= nftest_regread_expect(SUME_INPUT_ARBITER_PKTIN_0(), 0x28)
rres2= nftest_regread_expect(SUME_OUTPUT_PORT_LOOKUP_PKTIN_0(), 0x28)
</pre>

2. In the current implementation if the Hardware Test fails, we can track down if the errors were due to: 
  - packet loss and barriers related errors
  - reg read errors

Section 4- POINTS TO REMEMBER 
=============================
1. Set the design environment variables in ~/tools/settings.sh file. By default variables assume that the NetFPGA package is installed in root.
Following are the default contents of the settings.sh
<pre>
export SUME_FOLDER=${HOME}/NetFPGA-SUME-live
export XILINX_PATH=/opt/Xilinx/Vivado/2014.4
export NF_PROJECT_NAME=reference_nic
export PROJECTS=${SUME_FOLDER}/projects
export DEV_PROJECTS=${SUME_FOLDER}/dev-projects
export IP_FOLDER=${SUME_FOLDER}/lib/hw/std/cores
export CONSTRAINTS=${SUME_FOLDER}/lib/hw/std/constraints
export XILINX_IP_FOLDER=${SUME_FOLDER}/lib/hw/xilinx/cores
export NF_DESIGN_DIR=${SUME_FOLDER}/projects/${NF_PROJECT_NAME}
export NF_WORK_DIR=/tmp/${USER}
export PYTHONPATH=.:${SUME_FOLDER}/tools/scripts/:${NF_DESIGN_DIR}/lib/Python:${SUME_FOLDER}/tools/scripts/NFTest
export DRIVER_NAME=sume_riffa_v1_0_0
export DRIVER_FOLDER=${SUME_FOLDER}/lib/sw/std/driver/${DRIVER_NAME}
export APPS_FOLDER=${SUME_FOLDER}/lib/sw/std/apps/${DRIVER_NAME}
</pre>

2. Errors like:
<pre>
ERROR: [Common 17-69] Command failed: Run 'impl_1' has not been launched. Unable to open
</pre>
may be caused due to missing licenses in Vivado.

3. Ensure the bitfile is loaded properly.

4. Modify the <tt>conn</tt> file based on your system interfaces.

5. Modify <tt>setup</tt> file is available to configure the right IP for your interfaces. Following are the default IP address and the interface names. In my work station there are two RJ-45 interfaces (eth0 and eth1), followed by the interfaces for 10G NICs (eth2 and eth3) that is the reason for the following interface names.
If you have different interface names, instead of changing the interface names for all projects, you can edit the interface names in /etc/udev/rules.d/70-persistent-net.rules. Please refer to Ubuntu documentation for more details.
<pre>
"eth2","192.168.100.1"
"eth3","192.168.101.1"
"nf0","192.168.200.1"
"nf1","192.168.201.1"
"nf2","192.168.202.1"
"nf3","192.168.203.1"
</pre>

6. Ensure that the sume driver is loaded. For the NetFPGA, the generic driver can be found inside the library directory (inside <tt>NetFPGA-SUME-live/lib/sw/std/driver/sume_riffa_v1_0_0/</tt>). Do a <tt>make all</tt> and you should be able to see the <tt>sume_riffa.ko</tt>. Install and load the driver by running the following commands
<pre>
cd $DRIVER_FOLDER
sudo make install
sudo modprobe sume_riffa
</pre> 

7. Check if your hardware connections are intact.

8. Check if the setup and the run.py files are in the proper modes (executables). If not when you run the Hardware tests, it will give you a "permission denied" error and the "interface not UP" errors. 

9. When you run the <tt>nf_test.py</tt> file, you call the <tt>make reg</tt> on the project if it has register infrastructure.
This will create the necessary python reg_defines file that will be used for the test infrastructure to access registers. 
When you do `make reg` the xparameters.h file will give a register map of the design (contains the base address and the offset). 
This xparameters.h is fed as input to the python file xparameters2regdefines.py, that generates reg_defines.h file which has the complete address map (baseaddress+offset for each register). 
This reg_defines.h is parsed by the python_parser.py to create reg_defines_{project_name}.py, which is a project specific python library containing the register map. 
So that the Hardware tests can reference the register by name instead of hard-coding address values.


