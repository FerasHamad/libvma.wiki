This page will help you get VMA installed and running on a clean RHEL-7.2 with the inbox drivers coming from Redhat.  
Meaning, you will not need any additional MLNX_OFED driver besides what you get from Redhat and the latest VMA copy.

#### 1. Install RHEL-7.2
Follow the installation guide from Redhat  
  
#### 2. Install Prerequisites:  
    yum groupinstall -y Infiniband
    yum install libibverbs-devel.x86_64
    yum install librdmacm-devel.x86_64
    yum install libmlx4
    yum --setopt=group_package_types=optional install libnl3-devel   (important! Don’t use libnl-devel, use libnl3-devel)
  
#### 3. Download libvma source:
    git clone https://github.com/Mellanox/libvma.git
    cd libvma

#### 4. Build libvma and install:
    ./autogen.sh
    ./configure --prefix=/usr
    make –j
    make install
    ldconfig
  
#### 5. Configure and load driver modules (for ConnectX3 family only):
    echo options mlx4_core log_num_mgm_entry_size=-1 >> /etc/modprobe.d/mlnx.conf
    modprobe -rv mlx4_en mlx4_ib mlx4_core
    modprobe -v mlx4_en mlx4_ib mlx4_core rdma_ucm

#### 6. Configure huge-pages for better libvma performance: 
    echo 1000000000 > /proc/sys/kernel/shmmax
    echo 800 > /proc/sys/vm/nr_hugepages

#### 7. Load libvma and run the app (as _root_):
    LD_PRELOAD=libvma.so <test_app>

#### 8. For running as _user_ (non _root_):
1. Set cap_net_raw for the executable. For example to use sockperf:
    setcap  cap_net_raw=ep /usr/bin/sockperf
2. When special capabilities are set, LD_PRELOAD can’t be used unless the library is in a standard location (which libvma is now already) and has a special permission – SET_UID:
    chmod u+s /usr/lib64/libvma.so.7.0.14