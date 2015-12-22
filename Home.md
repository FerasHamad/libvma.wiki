### Introduction
Mellanox's Messaging Accelerator (VMA) boosts performance for message-based and streaming applications such as those found in financial services market data environments and Web2.0 clusters. It allows application written over standard socket API
to run over Ethernet and/or Infiniband from user-space with full network stack bypass. The result is a reduction in latency by as much as 300%, an increase in application throughput by as much as 200%, higher packets rates and better CPU utilization as compared to applications running on standard Ethernet or InfiniBand interconnect networks.

### GA Release
Binary rpm's of VMA are distributed as as an integral part of the MLNX_OFED installation package (install with '--vma' flag).  
Download and install latest VMA GA release rpm as part of [MLNX_OFED GA package from Mellanox.com](http://www.mellanox.com/page/products_dyn?product_family=26&mtag=linux_sw_drivers).  
If needed check the [download archive](Downloads-(Archive)) page.

### Source Distribution  
Pull the latest stable VMA source tag from [github releases](https://github.com/Mellanox/libvma/releases) and follow the VMA [build instruction](Build-Instruction).

### Technical Support
Have a question? please open a [github issue](https://github.com/Mellanox/libvma/issues) or contact support@mellanox.com. You can also ask in our VMA [discussion list](http://groups.google.com/group/libvma-dev).

### Additional Information
* Main VMA page on Mellanox.com: http://www.mellanox.com/vma/
* Check out the rest of the Wiki pages in this project