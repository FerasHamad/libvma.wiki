VMA Quick Start Guide (January 2016)
This guide gather the best practice how to implement step by step VMA offloading in your setup.
This guide was tested on two HP DL-380 servers with RH7.1, x86_64 connected to Ethernet Mellanox switch.


#### **Preconditions:**
* Two Machines – one for the server roll and second as a client  
* Management interfaces configured with an IP and machines can ping each other  
* Physical installation of Mellanox Card in your machines  
  * Verify by "lspici | grep Mellanox" that your system recognized Mellanox HCA  
  Example:  
  `[root@r-host141 0]# lspci | grep Mellanox`  
  `81:00.0 Network controller: Mellanox Technologies MT27520 Family [ConnectX-3]`  

#### **Steps:**

1. Download the latest MLNX-OFED from: [http://www.mellanox.com/page/products_dyn?product_family=26&mtag=linux_sw_drivers](http://www.mellanox.com/page/products_dyn?product_family=26&mtag=linux_sw_drivers)
  * Scroll to the bottom of the page, and select the Download tab  
  * Select MLNX_OFED version and your distribution  
  * Download the MLNX_OFED<version>.tgz file (NOT the iso if possible)  
  * This will open a new window, read the agreement and check “I Have Read the Above” box (bottom of the page)  
  * Click “I accept"  
  * Your download should start  

1. Unpacking and Installing:  
  * Copy the download to test machines  
  * In the directory you have copied the software unpack the software:  
    `tar -xvf  MLNX_OFED_LINUX-<version>.tgz`  
  * Now change to the install directory and install the software you will need root access. E.g.  
    `cd MLNX_OFED_LINUX-<version>`  
    `./mlnxofedinstall --vma`  
  * Answer yes to questions and reboot when the install has finished  

3. Configure IP’s for MLNX interfaces on both sides, server and client and verify ping.

4. Verify libvma RPM installed:  
     `[root@r-host144 ~]# rpm -qa |grep libvma`  
     `libvma-utils-7.0.14-1.x86_64`  
     `libvma-7.0.14-1.x86_64`  
     `libvma-devel-7.0.14-1.x86_64` 

5. First let’s try running sockperf without VMA:  
  * On the first machine (Server side): `sockperf server`  
  * On the second (Client side): `sockperf ping-pong -i <IP of FIRST machine MLX interface>  -t <test duration>`  
  * Example:  
    * Server side:  
    `[root@r-host142 tmp]# sockperf sr`  
    `sockperf: == version #2.7-41.git241c4528ae75 ==`  
    `sockperf: [SERVER] listen on:`  
    `[ 0] IP = 0.0.0.0         PORT = 11111 # UDP`  
    `sockperf: Warmup stage (sending a few dummy messages)...`  
    `sockperf: [tid 17945] using recvfrom() to block on socket(s)`  
    * Client Side:  
    `[root@r-host144 tmp]#   sockperf pp -i 11.209.13.142`  
    `sockperf: == version #2.7-41.git241c4528ae75 ==`  
    `sockperf[CLIENT] send on:sockperf: using recvfrom() to block on socket(s)`  
    `[ 0] IP = 11.209.13.142   PORT = 11111 # UDP`  
    `sockperf: Warmup stage (sending a few dummy messages)...`  
    `sockperf: Starting test...`  
    `sockperf: Test end (interrupted by timer)`  
    `sockperf: Test ended`  
    `sockperf: [Total Run] RunTime=1.100 sec; SentMessages=82494; ReceivedMessages=82493`  
    `sockperf: ========= Printing statistics for Server No: 0`  
    `sockperf: [Valid Duration] RunTime=1.000 sec; SentMessages=75419; ReceivedMessages=75419`  
    `sockperf: ====> avg-lat=  6.612 (std-dev=2.864)`  
    `sockperf: # dropped messages = 0; # duplicated messages = 0; # out-of-order messages = 0`  
    `sockperf: Summary: Latency is 6.612 usec`  
    `sockperf: Total 75419 observations; each percentile contains 754.19 observations`  
    `sockperf: ---> <MAX> observation =  133.894`  
    `sockperf: ---> percentile  99.99 =   31.852`  
    `sockperf: ---> percentile  99.90 =   23.490`  
    `sockperf: ---> percentile  99.50 =   20.164`  
    `sockperf: ---> percentile  99.00 =   19.666`  
    `sockperf: ---> percentile  95.00 =   12.456`  
    `sockperf: ---> percentile  90.00 =   10.296`  
    `sockperf: ---> percentile  75.00 =    6.013`  
    `sockperf: ---> percentile  50.00 =    5.761`  
    `sockperf: ---> percentile  25.00 =    5.463`  
    `sockperf: ---> <MIN> observation =    5.042`  
 