VMA Quick Start Guide (January 2016)
This guide gather the best practice how to implement step by step VMA offloading in your setup.
This guide was tested on two HP DL-380 servers with RH7.1, x86_64 connected to Ethernet Mellanox switch.


Preconditions:
* 2 Machines – one for the server roll and second as a client. 
* Management interfaces configured with an IP and machines can ping each other.
* Physical installation of Mellanox Card in your machines.
* Verify by "lspici | grep Mellanox" that your system recognized Mellanox HCA.
            Example output:
[root@r-host141 0]# lspci |grep Mell
81:00.0 Network controller: Mellanox Technologies MT27520 Family [ConnectX-3] 



