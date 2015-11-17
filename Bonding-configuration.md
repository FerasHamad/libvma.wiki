For active-passive (mode=1), you can use fail_over_mac=0 or fail_over_mac=1.

For active-active (mode=4), use fail_over_mac=0.

For vlan over bond, use fail_over_mac=0 for traffic to be offloaded.


When configuring active-active bond on the host, there are two options:

1. Do it automatically using ifcfg files

2. Do it manually by this specific order:
 * modprobe bonding mode=4 miimon=100 fail_over_mac=0 
 * ifconfig bond0 up
 * ifenslave bond0 \<list_of_slaves\>
 * ifconfig bond0 \<bond_ip\>
 
 Note that assigning the IP to the bond interface happens after adding the slaves.
