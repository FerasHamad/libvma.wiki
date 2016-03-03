This page will help you get VMA installed and running on a clean RHEL-7.2 with the inbox drivers coming from Redhat.  
Meaning, you will not need any additional MLNX_OFED driver besides what you get from Redhat and the latest VMA copy.

#### 1. Install RHEL-7.2
Follow the installation guide from Redhat  
  
#### 2. Verify a ConnectX-3 Pro is connected properly
 
    $ lspci | grep Mellanox
    02:00.0 Network controller: Mellanox Technologies MT27520 Family [ConnectX-3 Pro]

#### 3. Install Prerequisites:  
Basic drivers for user space access for Ethernet and Infiniband:  

    yum groupinstall -y Infiniband
    yum install libmlx4

You may also need the following: 

    yum install rdma
    dracut -f
    systemctl enable rdma

Additional devel packages for libvma compilation:  

    yum install libibverbs-devel.x86_64
    yum install librdmacm-devel.x86_64

Important! Don’t use libnl-devel, use libnl3-devel:  

    yum --setopt=group_package_types=optional install libnl3-devel  

NOTE: You may need to edit "/etc/yum.repos.d/redhat.repo" and enable "rhel-7-server-optional-rpms" if the above command does not work. Do not be tempted to use libnl-devel !
  
#### 4. Download libvma source:
    git clone https://github.com/Mellanox/libvma.git
    cd libvma

#### 5. Build libvma and install:
    ./autogen.sh
    ./configure --prefix=/usr
    make -j
    make install
    ldconfig
  
#### 6. Configure and load driver modules for ConnectX3:
    echo options mlx4_core log_num_mgm_entry_size=-1 >> /etc/modprobe.d/mlnx.conf
    modprobe -rv mlx4_en mlx4_ib mlx4_core
    modprobe -v mlx4_en mlx4_ib mlx4_core rdma_ucm

NOTES: ConnectX4/LX inbox drivers coming in RHEL-7.3.
       You may need to put this in a boot script, as some kernels do not load the mlx4 driver with the correct parameters at boot

#### 7. Memory settings for high performance and RDMA
Configure huge-pages for better libvma performance:  

    echo 1000000000 > /proc/sys/kernel/shmmax
    echo 800 > /proc/sys/vm/nr_hugepages

Relax memlock restrictions for users allowing more direct memory mapping for HW.  
Create file _/etc/security/limits.d/rmda.conf_ with the following:  

     # configuration for rdma tuning
     *       soft    memlock         unlimited
     *       hard    memlock         unlimited
     # rdma tuning end

Enable new limit for the user.  
You will need to logout and back in and then run:  

    ulimit -l unlimited

#### 8. Disable firewall service:
    service firewalld stop

#### 9. Load libvma and run the app (as _root_):
    LD_PRELOAD=libvma.so <test_app>

#### 9. For running as _user_ (as non _root_ user):
Set cap_net_raw for the executable. For example to use sockperf:  

    setcap cap_net_raw=ep /usr/bin/sockperf

Set special permission for library (SET_UID) and place in standard location (which libvma is now already). These steps are required when using LD_PRELOAD with capabilities set on executable.

    chmod u+s /usr/lib64/libvma.so.7.0.14
