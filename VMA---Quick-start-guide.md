VMA Quick Start Guide (January 2016)
This guide gather the best practice how to implement step by step VMA offloading in your setup.
This guide was tested on two HP DL-380 servers with RH7.1, x86_64 connected to Ethernet Mellanox switch.


**Preconditions:**
* Two Machines – one for the server roll and second as a client. 
* Management interfaces configured with an IP and machines can ping each other.
* Physical installation of Mellanox Card in your machines.
* Verify by "lspici | grep Mellanox" that your system recognized Mellanox HCA.
            Example output:
[root@r-host141 0]# lspci |grep Mell
81:00.0 Network controller: Mellanox Technologies MT27520 Family [ConnectX-3] 

**Steps:**

1. Download the latest MLNX-OFED from:
	http://www.mellanox.com/page/products_dyn?product_family=26&mtag=linux_sw_drivers

* Scroll to the bottom of the page, and select the Download tab.
* Select MLNX_OFED version and your distribution. 
* Download the MLNX_OFED<version>.tgz file (NOT the iso if possible).
* This will open a new window, read the agreement and check “I Have Read the Above” box (bottom of the page).
* Click “I accept”.
* Your download should start.



