It's recommended to review the Installation guide and user manual from: http://www.mellanox.com/page/software_vma?mtag=vma
These are the most updated document and provide all the necessary information on how to use VMA.

This
VMA Quick Start Guide (January 2016)
This guide gather the best practice how to implement step by step VMA offloading in your setup.
This guide was tested on two HP DL-380 servers with RH7.1, x86_64 connected to Ethernet Mellanox switch.


### **Preconditions:**
* Two Machines – one for the server roll and second as a client  
* Management interfaces configured with an IP and machines can ping each other  
* Physical installation of Mellanox Card in your machines  
  * Verify by "lspici | grep Mellanox" that your system recognized Mellanox HCA 

Example:  

    [root@r-host141 0]# lspci | grep Mellanox
    81:00.0 Network controller: Mellanox Technologies MT27520 Family [ConnectX-3]



### **Steps:**

#### 1. Download the latest MLNX-OFED 
  * URL: [http://www.mellanox.com/page/products_dyn?product_family=26&mtag=linux_sw_drivers](http://www.mellanox.com/page/products_dyn?product_family=26&mtag=linux_sw_drivers)
  * Scroll to the bottom of the page, and select the Download tab  
  * Select MLNX_OFED version and your distribution  
  * Download the MLNX_OFED<version>.tgz file (NOT the iso if possible)  
  * This will open a new window, read the agreement and check “I Have Read the Above” box (bottom of the page)  
  * Click “I accept"  
  * Your download should start  

#### 2. Unpacking and Installing:  
  * Copy the download to test machines  
  * In the directory you have copied the software unpack the software:  
    `tar -xvf  MLNX_OFED_LINUX-<version>.tgz`  
  * Now change to the install directory and install the software you will need root access  

Example:  

    cd MLNX_OFED_LINUX-<version>
    ./mlnxofedinstall --vma

  * Answer yes to questions and reboot when the install has finished  

#### 3. Configure IP’s for MLNX interfaces on both sides, server and client and verify ping.

#### 4. Verify libvma RPM installed:

    [root@r-host144 ~]# rpm -qa | grep libvma
    libvma-utils-7.0.14-1.x86_64
    libvma-7.0.14-1.x86_64
    libvma-devel-7.0.14-1.x86_64


#### 5. First let’s try running sockperf without VMA:  
  * On the first machine (Server side): `sockperf server`  
  * On the second (Client side): `sockperf ping-pong -i <IP of FIRST machine MLX interface>  -t <test duration>`  
  * Example:  

Server side:  

    [root@r-host142 tmp]# sockperf sr
    sockperf: == version #2.7-41.git241c4528ae75 ==
    sockperf: [SERVER] listen on:
    [ 0] IP = 0.0.0.0         PORT = 11111 # UDP
    sockperf: Warmup stage (sending a few dummy messages)...
    sockperf: [tid 17945] using recvfrom() to block on socket(s)


Client Side:  

    [root@r-host144 tmp]#   sockperf pp -i 11.209.13.142
    sockperf: == version #2.7-41.git241c4528ae75 ==
    sockperf[CLIENT] send on:sockperf: using recvfrom() to block on socket(s)
    [ 0] IP = 11.209.13.142   PORT = 11111 # UDP
    sockperf: Warmup stage (sending a few dummy messages)...
    sockperf: Starting test...
    sockperf: Test end (interrupted by timer)
    sockperf: Test ended
    sockperf: [Total Run] RunTime=1.100 sec; SentMessages=82494; ReceivedMessages=82493
    ockperf: ========= Printing statistics for Server No: 0
    sockperf: [Valid Duration] RunTime=1.000 sec; SentMessages=75419; ReceivedMessages=75419
    sockperf: ====> avg-lat=  6.612 (std-dev=2.864)
    sockperf: # dropped messages = 0; # duplicated messages = 0; # out-of-order messages = 0
    sockperf: Summary: Latency is 6.612 usec
    sockperf: Total 75419 observations; each percentile contains 754.19 observations
    sockperf: ---> <MAX> observation =  133.894
    sockperf: ---> percentile  99.99 =   31.852
    sockperf: ---> percentile  99.90 =   23.490
    sockperf: ---> percentile  99.50 =   20.164
    sockperf: ---> percentile  99.00 =   19.666
    sockperf: ---> percentile  95.00 =   12.456
    sockperf: ---> percentile  90.00 =   10.296
    sockperf: ---> percentile  75.00 =    6.013
    sockperf: ---> percentile  50.00 =    5.761
    sockperf: ---> percentile  25.00 =    5.463
    sockperf: ---> <MIN> observation =    5.042
 

#### 6. Now with VMA:
* On the first machine: `LD_PRELOAD=libvma.so sockperf server`  
* On the second: `LD_PRELOAD=libvma.so sockperf ping-pong -t <test duration> -i <IP of FIRST machine MLX interface>`  
* Example:

Server Side:

    [root@r-host142 ~]# LD_PRELOAD=libvma.so sockperf server
     VMA INFO   : ---------------------------------------------------------------------------
     VMA INFO   : VMA_VERSION: 7.0.14-0 Release built on Dec  7 2015 13:14:39
     VMA INFO   : Cmd Line: sockperf server
     VMA INFO   : OFED Version: MLNX_OFED_LINUX-3.2-0.0.3.0:
     VMA INFO   : Log Level                      3                          [VMA_TRACELEVEL]
     VMA INFO   : ---------------------------------------------------------------------------
    sockperf: == version #2.7-41.git241c4528ae75 ==
    sockperf: [SERVER] listen on:
    [ 0] IP = 0.0.0.0         PORT = 11111 # UDP
    sockperf: Warmup stage (sending a few dummy messages)...
    sockperf: [tid 33634] using recvfrom() to block on socket(s)


Client Side:

    [root@r-host144 ~]# LD_PRELOAD=libvma.so sockperf ping-pong -i 11.209.13.142 
     VMA INFO   : ---------------------------------------------------------------------------
     VMA INFO   : VMA_VERSION: 7.0.14-0 Release built on Dec  7 2015 13:14:39
     VMA INFO   : Cmd Line: sockperf ping-pong -i 11.209.13.142 -t 10
     VMA INFO   : OFED Version: MLNX_OFED_LINUX-3.2-0.0.3.0:
     VMA INFO   : Log Level                      3                          [VMA_TRACELEVEL]
     VMA INFO   : ---------------------------------------------------------------------------
    sockperf: == version #2.7-41.git241c4528ae75 ==
    sockperf[CLIENT] send on:sockperf: using recvfrom() to block on socket(s)
    [ 0] IP = 11.209.13.142   PORT = 11111 # UDP
    sockperf: Warmup stage (sending a few dummy messages)...
    sockperf: Starting test...
    sockperf: Test end (interrupted by timer)
    sockperf: Test ended
    sockperf: [Total Run] RunTime=1.100 sec; SentMessages=377651; ReceivedMessages=377650
    sockperf: ========= Printing statistics for Server No: 0
    sockperf: [Valid Duration] RunTime=1.000 sec; SentMessages=348797; ReceivedMessages=348797
    sockperf: ====> avg-lat=  1.420 (std-dev=0.164)
    sockperf: # dropped messages = 0; # duplicated messages = 0; # out-of-order messages = 0
    sockperf: Summary: Latency is 1.420 usec
    sockperf: Total 348797 observations; each percentile contains 3487.97 observations
    sockperf: ---> <MAX> observation =    9.325
    sockperf: ---> percentile  99.99 =    6.666
    sockperf: ---> percentile  99.90 =    2.337
    sockperf: ---> percentile  99.50 =    2.121
    sockperf: ---> percentile  99.00 =    2.088
    sockperf: ---> percentile  95.00 =    1.621
    sockperf: ---> percentile  90.00 =    1.450
    sockperf: ---> percentile  75.00 =    1.407
    sockperf: ---> percentile  50.00 =    1.387
    sockperf: ---> percentile  25.00 =    1.366
    sockperf: ---> <MIN> observation =    1.309


Note the additional VMA header on both the client and server  

**Average latency:**  
**Over O.S is 6.612 usec**  
**Over VMA 1.420 usec**  

#### Note: 
These machine are running with a fresh OS install, no hardware or OS tuning. With tuning the average and outliers results will reduce further.  

### Basic tuning:  
1. How to run process on specific CPU that belongs to the relevant  NUMA:  
 1. Start mst tool (already installed with MLNX_OFED): `mst start`  
 1. Check which NUMA related to your device: `mst status –v`  

Example:

    [root@r-host144 ~]# mst status -v
    MST modules:
    ------------
        MST PCI module loaded
        MST PCI configuration module loaded
    PCI devices:
    ------------
    DEVICE_TYPE             MST                           PCI       RDMA    NET                              NUMA
    ConnectX3Pro(rev:0)   /dev/mst/mt4103_pci_cr0   81:00.0   mlx4_0  net-eth18,net-eth17    1

* The above output shows that ConnectX3Pro installed next to NUMA 1  

  1. Check which CPU’s related to the specific NUMA: `lscpu`  

Example:

    [root@r-host144 ~]# lscpu
    NUMA node0 CPU(s):     0-13,28-41
    NUMA node1 CPU(s):     14-27,42-55
      
* The above output shows that:  
CPU’s 0-13 & 28-41 related to NUMA 0  
CPU’s 14-27 & 42-55 related to NUMA 1  

  1. Since we want to use Numa 1 we should run on one of the following CPU’s:  
`14-27 & 42-55`

  1. In order to run VMA process on specific CPU use taskset command:  
    1. Server side: `LD_PRELOAD=libvma.so taskset -c 15 sockperf sr -i < MLX IP interface >`  
    1. Client side: `LD_PRELOAD=libvma.so taskset -c 15 sockperf pp -i < IP of FIRST machine MLX interface >`  

* In this example we use CPU 15 that belongs to NUMA 1  
* You can also use “numactl –hardware”  

3. VMA parameter - Tuning RX calls with `VMA_RX_POLL`:
  1. For blocking sockets only, control the number of times to poll on RX path for ready packets before going to sleep (wait for interrupt in blocked mode).

* For best latency, use -1 for infinite polling.
* For low CPU usage use 1 for single poll.
* Default value is 100000

Command line example:  
Server: `VMA_RX_POLL=-1  LD_PRELOAD=libvma.so taskset -c 15   sockperf sr -i 17.209.13.142`  
Client: `VMA_RX_POLL=-1  LD_PRELOAD=libvma.so taskset -c 15  sockperf pp -i 17.209.13.142 -t 5`  


### Machine BIOS configurations:  

Each machine have its own BIOS parameters.  
Read your vendor tuning guide.  
Generally, you should look for the following:  

1. Enable Max performance mode  
1. Enable Turbo mode  
1. Power modes – disable C-states and P-states, don’t let the CPU sleep on idle  
1. Hyperthreading – there is no right answer if you should have it on or off  
_ON_ means you’ll have more CPU to handle kernel tasks, so the amortized cost will be smaller for each CPU.
_OFF_ means you don’t share cache with other CPUs, so cache utilization is better.  
Basically, if all of your system jitter is under control, it will be better turned-off, if not keep it on.  
1. Disable SMI interrupts.  
Look for “Processor Power and Utilization Monitoring” and “Memory Pre-Failure Notification” SMIs.  
The OS is not aware of these interrupts, so the only way you might be able to notice them is by reading the CPU msr register.  
You need to carefully read your vendor BIOS tuning guide, as the vendors tend to hide these options, so you will not be able to access them unless pressing some key-combination while in the BIOS menu.  


### Further Reading / Tuning  
Now VMA is working, it’s important to implement any server manufacturer and Linux distribution tuning recommendations for lowest latency.  

Few examples:
* HP server guide: [http://h10032.www1.hp.com/ctg/Manual/c01804533.pdf](http://h10032.www1.hp.com/ctg/Manual/c01804533.pdf)

* RedHat guide: [https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/pdf/Performance_Tuning_Guide/Red_Hat_Enterprise_Linux-7-Performance_Tuning_Guide-en-US.pdf](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/pdf/Performance_Tuning_Guide/Red_Hat_Enterprise_Linux-7-Performance_Tuning_Guide-en-US.pdf)

* VMA Performance Tuning Guide in Mellanox community: https://community.mellanox.com/docs/DOC-2797
* Understanding BIOS Configuration for Performance Tuning in Mellanox community: https://community.mellanox.com/docs/DOC-2488