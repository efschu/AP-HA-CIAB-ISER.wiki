ISCSI/iSER HA NVMe SAN
======================
active/passive high availability cluster in a box iser/iscsi san

1. [Requirements](#requirements)
   1. [Hardware](#hardware)
   1. [Software](#software)
   1. [Design](#design)
2. [Installation_Configuration](#installation_configuration)
    1. [SAN](#san)
    2. [Switch](#switch)
    3. [ESXi](#esxi)
3. [Tuning](#tuning)
4. [active both controllers active_passive_passive_active](#active-both-controllers-active_passive_passive_active)
5. [zfs-auto-snapshot](#zfs-auto-snapshot)
6. [some results](#some-results)

if you are aware of the difference between block i/o vs file i/o and do not want to use RoCE you may have a look here: https://github.com/ewwhite/zfs-ha/wiki ewwhite is using NFS, which is easier to install and to maintain
### Requirements

This guide describes the creation of a dual-node active/passive HA iSER/iSCSI SAN, focused on iSER (RDMA), but can be used for simple iSCSI too. It's just a writedown on what I have done on my particular hardware based of:

##### Hardware

-   SuperStorage 2029P-DN2R24L (dual node cluster-in-a-box for 24 U.2 Hot-swap dual-port NVMes)
-   node1 2x Intel(R) Xeon(R) Silver 4108 CPU @ 1.80GHz 16C/32T + 192GB 2400MHz DDR4 LRDIMM (primary node)
-   node2 2x Intel(R) Xeon(R) Bronze 3104 CPU @ 1.70GHz 12C/12T + 64GB 2133MHz DDR4 LRDIMM (“standby” node)
-   each node root disk Intel(R) Optane(R) SSD 800P 58GB M.2
-   each node has two internal nics directly connected “onboard” to each other, those are used for pacemaker/corosync
-   each node has IPMI and two “external” 10GbE nics, those are used for configuration/maintenance and doing fence_ipmilan (STONITH)
-   each node: 2x Mellanox ConnectX-3 Pro dual-ported 56GbE QSFP+
-   2x Mellanox 56GbE QSFP+ Switches (which does not support ECN, so I can only do RoCEv1)
-   10x Samsung SSD PM1725a - dual ported NVMe with PLP (power loss protection)
-   Mellanox ConnectX-4 VPI 100GbE on the initiator side

Power usage for dual active controller (performance-governor) RAIDZ(lz4), 5 disks each, total of 10 disks:
```
Max: 284W
Avg: 164W
Idle: 130W
```

##### Software

-   ubuntu 18.04 (4.15.0-50-generic)
-   MLNX_OFED_LINUX-4.3 (kernel inbox driver does not allow setting RoCE version, using version 4.5 brings up errors on building SCST, this maybe gets fixed in future)

```
Because all of my initiators and forsure the target would support RoCEv2, it automaticaly
handels RoCEv2, but my switches does not support ECN so I have to set RoCE version to 1 
on either initiator or target, but the inbox/OFED driver of my ConnectX4 cards on the esxi 
hosts does not support setting the RoCE version manualy, so we must use the linux OFED 
driver to set this correctly.
```

-   SCST 3.4

```
I'm using SCST over LIO because LIO is producing a lot of errors, which I wasnt able to debug,
I think LIO has some problems using RoCEv1 (which sounds unlogical, but it's the best idea I 
have). And forsure I'm using SCST over TGT, which I have tested and is working fine with RoCEv1,
but as the design of not beeing run in kernelspace it produces higher load/lower performance.
```

-   ZFS 0.8

```
for it's reliability and not bad performance
```

-   Pacemaker and Corosync for cluster configuration:

```
stonith:fence_ipmilan
ocf:heartbeat:IPaddr2
ocf:heartbeat:ZFS
ocf:heartbeat:scst_init
ocf:heartbeat:SCSTLun
```

#### Design

-   in situation of primary node *death* (or maintenance) the secondary (*standby*) node will STONITH on primary node and take over ZFS pools, IPs and *exports* the SCST targets
-   Lossless network either with Globalpause for L2 based RoCEv1 or with PFC (priority flow control) and ECN (explicit congestion notification) for L3 based RoCEv2
-   for HA I'm using two Switches, two Network cards each, to have at least one path left if the other dies
-   working cluster configuration with STONITH, this is important because ZFS is not cluster aware, so be sure (and test a lot!) there is no chance to have a split-brain situation

### Installation_Configuration

#### SAN

-   setup ubuntu on both nodes
-   install ZFS, either use *older* version of 18.04 repo

```
sudo apt-get install zfsutils-linux 
```

-   or add dkms ppa

```
sudo add-apt-repository ppa:jonathonf/zfs
sudo apt-get update
apt install zfs-dkms
```

-   download an install MLNX_OFED_LINUX-4.3 on both nodes
-   create/modify /etc/modprobe.d/mlx4_core.conf

```
options mlx4_core roce_mode=1
```

-   either download SCST sources or add the ppa on both nodes

```
add-apt-repository ppa:scst/3.4.x
apt-get update
apt-get install scstadmin scst-dkms
```

-   install RHEL cluster suite on both nodes

```
apt install pcs fence-agents
```

-   start pacemaker/corosync on both nodes

```
systemctl enable pcsd
systemctl enable corosync
systemctl enable pacemaker
systemctl start pcsd
```

-   I'd like to use ifupdown over netplan.io

```
sudo apt install ifupdown
sudo apt -y purge netplan.io
```



-   edit/create /etc/network/interface on both nodes, example configuration:
```
https://github.com/efschu/AP-HA-CIAB-ISER/blob/master/interface_primary
https://github.com/efschu/AP-HA-CIAB-ISER/blob/master/interface_secondary
```
-   note: for bringing up the interfaces correctly on boot I set some not used IP addresses


-   edit /etc/systemd/resolved.conf and uncomment the following line and change to your DNS on both nodes


```
DNS=8.8.8.8 1.1.1.1 8.8.4.4
```


-   restart resolved on both nodes

```
systemctl restart systemd-resolved.service
```

-   get ```ocf:heartbeat:ZFS``` on both nodes

```
cd /usr/lib/ocf/resource.d/heartbeat/
wget https://github.com/skiselkov/stmf-ha/raw/master/heartbeat/ZFS
chmod +x ZFS
```

-   I'm using a little modified version of ```ocf:heartbeat:SCSTLun``` create the file /usr/lib/ocf/resource.d/heartbeat/SCSTLun on both nodes (I have hardcoded the threads_num to my hardware, but you can do a little modification and use the output of nproc instead, therefor you must modify the following line and replace 32 with the output of nproc

```
echo 32 > "${ISCSI_BASE}/${OCF_RESKEY_target_iqn}/luns/${OCF_RESKEY_lun}/device/threads_num"
```
-   get ```ocf:heartbeat:SCSTLun``` on both nodes

```
wget https://raw.githubusercontent.com/efschu/AP-HA-CIAB-ISER/master/SCSTLun
chmod +x /usr/lib/ocf/resource.d/heartbeat/SCSTLun
```

-   get ```ocf:heartbeat:scst_init``` on both nodes

```
wget https://raw.githubusercontent.com/efschu/AP-HA-CIAB-ISER/master/scst_init
chmod +x /usr/lib/ocf/resource.d/heartbeat/scst_init
```

-   I found ```ocf:heartbeat:SCSTTarget``` script but it did not work, and after a while I skipped to debug and wrote my own script create /usr/lib/ocf/resource.d/heartbeat/scst_init on both nodes
-   this script only takes care of starting/stopping/monitoring scst, you have to setup your targets and portals configuration in /etc/scst.conf manualy on both nodes, change the target name/ip addresses to your specific

##### /etc/scst.conf

```
cd /etc/
wget https://raw.githubusercontent.com/efschu/AP-HA-CIAB-ISER/master/scst.conf
```
-   create your ZFS and zvols on primary node

```
zpool create RAIDZ -o ashift=13 -o autoexpand=on -o autoreplace=on -o cachefile=none -O compression=lz4 -O checksum=on -O recordsize=128k -O mountpoint=none raidz2 nvme-SAMSUNG_MZWLL3T2HMJP-00003_S3HANX0M200290 nvme-SAMSUNG_MZWLL3T2HMJP-00003_S3HANX0M200291 nvme-SAMSUNG_MZWLL3T2HMJP-00003_S3HANX0M200293 nvme-SAMSUNG_MZWLL3T2HMJP-00003_S3HANX0M200314 nvme-SAMSUNG_MZWLL3T2HMJP-00003_S3HANX0M200317 nvme-SAMSUNG_MZWLL3T2HMJP-00003_S3HANX0M200324 nvme-SAMSUNG_MZWLL3T2HMJP-00003_S3HANX0M200407 nvme-SAMSUNG_MZWLL3T2HMJP-00003_S3HANX0M200409 nvme-SAMSUNG_MZWLL3T2HMJP-00003_S3HANX0M200410 nvme-SAMSUNG_MZWLL3T2HMJP-00003_S3HANX0M200419 -f
```

-   if your data is important then you should set

```
zfs set sync=always RAIDZ
```

-   create your zvols

```
zfs create -b 32k -V 5450G -s RAIDZ/vol-lun1
zfs create -b 32k -V 5450G -s RAIDZ/vol-lun2
zfs create -b 32k -V 5450G -s RAIDZ/vol-lun3
zfs create -b 32k -V 5450G -s RAIDZ/vol-lun4
zpool export RAIDZ
```

-   set password for user hacluster on both nodes:

```
passwd hacluster
```

-   modify /etc/hosts on both nodes
```
10.10.253.1     san-master-heartbeat
10.10.253.2     san-slave-heartbeat
10.10.254.1     san-master
10.10.254.2     san-slave
```

-   create cluster on primary node

```
pcs cluster auth san-master san-slave
pcs cluster setup --start --name iser-san san-master,san-master-heartbeat san-slave,san-slave-heartbeat --force
```

-   I'm providing my config files for the cluster /var/lib/pacemaker/cib/cib.xml and /etc/corosync/corosync.conf (if you have setup/named everything like I did, you may copy/paste them to your nodes, but I recommend in setting it up manualy)

##### /etc/corosync/corosync.conf

-   /etc/corosync/corosync.conf



##### /var/lib/pacemaker/cib/cib.xml

-   /var/lib/pacemaker/cib/cib.xml


##### Cluster Configuration

-   I have not set everything on console, but on the mgmt webinterface which is on <https://x.x.x.x:2224/> with login hacluster/yourpassword
-   for basic setup do following (the ipaddr in fence_ipmilan must match your ipmi address of the corresponding node):

```
pcs property set no-quorum-policy=ignore
apt install ipmitool
pcs stonith create fence_ipmi_san-master fence_ipmilan pcmk_host_list="san-master" ipaddr="192.168.22.12" login=ADMIN passwd=ADMIN lanplus=true power_wait=4 delay=15 op monitor interval=30s
pcs stonith create fence_ipmi_san-slave fence_ipmilan pcmk_host_list="san-slave" ipaddr="192.168.22.13" login=ADMIN passwd=ADMIN lanplus=true power_wait=4 op monitor interval=30s
pcs property set stonith-enabled=true
pcs stonith level add 1 san-master fenc_ipmi_san-master
pcs stonith level add 1 san-slave fence_ipmi_san-slave
pcs constraint location add lc_ipmi_san-master fence_ipmi_san-master san-master -INFINITY
pcs constraint location add lc_ipmi_san-slave fence_ipmi_san-slave san-slave -INFINITY
pcs resource create enp24s0-ip IPaddr2 ip=10.10.101.11 cidr_netmask=24 nic=enp24s0 --group group-ips
pcs resource create enp134s0-ip IPaddr2 ip=10.10.103.11 cidr_netmask=24 nic=enp134s0 --group group-ips
```

-   those addresses are the ones your initiators do connect to

```
pcs resource create RAIDZ ZFS pool="RAIDZ" importargs="-d /dev/disk/by-id/" op start timeout="90" op stop timeout="90" --group=group-zfs
pcs resource create scst scst_init
pcs resource create lun1 SCSTLun target_iqn="iqn.2019-05.com.ubuntu:iSer.SAN" lun="1" path="/dev/zvol/RAIDZ/vol-lun1" handler="vdisk_blockio" device_name="ZFSVDISK-LUN1" additional_parameters="rotational=0;thin_provisioned=1;nv_cache=0;write_through=0" --group group-luns
pcs resource create lun2 SCSTLun target_iqn="iqn.2019-05.com.ubuntu:iSer.SAN" lun="2" path="/dev/zvol/RAIDZ/vol-lun2" handler="vdisk_blockio" device_name="ZFSVDISK-LUN2" additional_parameters="rotational=0;thin_provisioned=1;nv_cache=0;write_through=0" --group group-luns
pcs resource create lun3 SCSTLun target_iqn="iqn.2019-05.com.ubuntu:iSer.SAN" lun="3" path="/dev/zvol/RAIDZ/vol-lun3" handler="vdisk_blockio" device_name="ZFSVDISK-LUN3" additional_parameters="rotational=0;thin_provisioned=1;nv_cache=0;write_through=0" --group group-luns
pcs resource create lun4 SCSTLun target_iqn="iqn.2019-05.com.ubuntu:iSer.SAN" lun="4" path="/dev/zvol/RAIDZ/vol-lun4" handler="vdisk_blockio" device_name="ZFSVDISK-LUN4" additional_parameters="rotational=0;thin_provisioned=1;nv_cache=0;write_through=0" --group group-luns
```

-   now login to your cluster webinterface <https://x.x.x.x:2224/> with login hacluster/yourpassword
-   select your cluster name
-   under cluster properties-&gt;advanced settings set cluster-recheck-interval to 15s
-   under resources select group-ips and add/change following:

```
Resource Location Preferences
   Node/Rule   Score
    san-master   10
    san-slave    5
Resource Ordering Preferences
   Resource    Action  Before/After    Action
    group-zfs  starts  after group-ips starts
    group-zfs  stops   before  stops
Resource Colocation Preferences
   Resource    Together/Apart  Score
    group-luns Together    INFINITY 
    group-zfs  Together    INFINITY
    scst   Together    INFINITY
```

-   under resources select enp24s0-ip and add/change following:

```
Resource Meta Attributes
   Meta Attribute  Value
    failure-timeout    15s
```

-   under resources select enp134s0-ip and add/change following:

```
Resource Meta Attributes
   Meta Attribute  Value
    failure-timeout    15s
```

-   under resources select group-luns and add/change following:

```
Resource Location Preferences
   Node/Rule   Score
    san-master   10
    san-slave    5
Resource Ordering Preferences
   Resource    Action  Before/After    Action
    scst   starts  before  starts
    scst   stops   after group-luns stops
```

-   under resources select lun\* and add/change following:

```
Resource Meta Attributes
   Meta Attribute  Value
    failure-timeout    15s
```
-   under resources select group-zfs and add/change following:

```
Resource Location Preferences
   Node/Rule   Score
    san-master   10
    san-slave    5
Resource Ordering Preferences
   Resource    Action  Before/After    Action
    scst   stops   before  stops
    scst   starts  after group-zfs starts
```

-   under resources select RAIDZ and add/change following:

```
Resource Meta Attributes
   Meta Attribute  Value
    failure-timeout    15s
```

-   under resources select scst and add/change following:

```
Resource Location Preferences
   Node/Rule   Score
    san-master   10
    san-slave    5
```

-   note: you can set failure-timeout to 15s on groups instead of the single resources
-   ensure you have the following modules in your /etc/modules

```
ib_isert
ib_iser
scst
scst_vdisk
iscsi-scst
knem
```

-   reboot both nodes, your high availability SAN should be ready for production now (or your testing phase)

#### Switch

for L2 based RoCEv1 config

-   ensure your used ports do not have any VLAN configuration, have disabled PFC and enabled (global) flow control, set to ETH mode, set MTU size to 4200 and set the correct speed (i.e. 56Gb)

#### ESXi

-   ensure your Mellanox VPI Card is set to Eth mode
-   ensure rx tx pause is enabled (default)

```
esxcli network nic pauseParams list
```

-   add software iscsi adapter either on vsphere or on cli - just add, no configuration is needed (maybe a reboot is required)
-   add iSER adapter(s) on cli (maybe a reboot is required)

```
esxcli rdma iser add
```

-   ensure your iSER adapters are in your esxi storage adapter list
-   create a vmkernel standard-switch with one Port of your Mellanox Adapter (i.e. vmnic4)
-   set an ip of your cluster floating IP address range (i.e. 10.10.101.2)
-   set the vSwitch MTU size to 4200
-   set the Port MTU size to 4200
-   edit the iSER storage adapters and add the corresponding VMkernel port (each Port of your Mellanox Card will create a single iSER adapter, and you must link the corresponding VMkernel port, the naming scheme is not that obvious, if you select the wrong, esxi will fail and you can select the correct port by try and error)
-   edit the iSER storage adapters and change the following advanced options:

```
LoginTimeout 5
RecoveryTimeout 1
NoopTimeout 10
NoopInterval 1
```

-   edit the iSER storage adapters and add a dynamic target address which is corresponding to your vmkernel ip (i.e. 10.10.101.11 for 10.10.101.2)
-   repeat for all your adapters, and then refresh your adapters
-   now you should see your SCST LUNs under storage devices, create a new datastore -&gt; done, go drink a beer and be happy

### Tuning

This depends on your hardware, go play with the values

-   create/modify /etc/modprobe.d/zfs.conf - this settings I have taken for my NVMe disks

```
options zfs zfs_vdev_scheduler=none
options zfs zfs_vdev_async_write_min_active=8
options zfs zfs_vdev_async_write_max_active=64
options zfs zfs_vdev_sync_write_min_active=64
options zfs zfs_vdev_sync_write_max_active=128
options zfs zfs_vdev_sync_read_min_active=64
options zfs zfs_vdev_sync_read_max_active=128
options zfs zfs_vdev_async_read_min_active=64
options zfs zfs_vdev_async_read_max_active=128
options zfs zfs_vdev_scrub_min_active=48
options zfs zfs_vdev_scrub_max_active=128
options zfs zfs_txg_history=100
options zfs zfs_top_maxinflight=320
options zfs zfs_txg_timeout=5
options zfs zfs_prefetch_disable=0
options zfs zvol_threads=1024
options zio_dva_throttle_enabled=0
```

-   if your disks have PLP you can set

```
options zfs zfs_nocacheflush=1
```

-   because of the Xeon AVX offset reducing frequency some people report better performance in not using AVX and using SSSE3 instead because other tasks do have an impact on lowered frequency (I could not reproduce this behaviour), you can test it by hand

```
echo ssse3 > /sys/module/zcommon/parameters/zfs_fletcher_4_impl
echo ssse3 > /sys/module/zfs/parameters/zfs_vdev_raidz_impl
```

| implementation | gen_p | gen_pq | gen_pqr | rec_p | rec_q | rec_r | rec_pq | rec_pr | rec_qr | rec_pqr |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Intel(R) Xeon(R) Silver 4108 CPU @ 1.80GHz |
| original | 252038467 | 93470908 | 50508820 | 1375097249 | 235178995 | 29722391 | 60017673 | 14541020 | 14655778 | 9721056 |
| scalar | 1153159432 | 313401350 | 145217813 | 1335826781 | 421408487 | 290237067 | 204670656 | 165075788 | 95721184 | 82096685 |
| sse2 | 1846479447 | 893005699 | 503846177 | 2082629661 | 722557778 | 596639317 | 373365115 | 364470153 | 215107566 | 105573073 |
| ssse3 | 1885144098 | 900470163 | 500432546 | 2079999341 | 1231491773 | 949058991 | 714299255 | 642482567 | 469707027 | 361567408 |
| avx2 | 3441129871 | 1527697977 | 933656730 | 3794340903 | 2397350921 | 1984596681 | 1304995558 | 1215661830 | 907382331 | 699111770 |
| avx512f | 5283706486 | 1910185928 | 1080922542 | 5579916270 | 2042303324 | 1372180489 | 1019532712 | 911762884 | 576836916 | 409610740 |
| avx512bw | 5337043263 | 1962142999 | 1300240581 | 5645833248 | 3786952754 | 2722307804 | 1809537865 | 1769208925 | 1422959584 | 1046403373 |
| fastest | avx512bw | avx512bw | avx512bw | avx512bw | avx512bw | avx512bw | avx512bw | avx512bw | avx512bw | avx512bw |
| Intel(R) Xeon(R) Bronze 3104 CPU @ 1.70GHz |
| original | 170739197 | 44217877 | 22956850 | 624425191 | 107371441 | 16265579 | 27229612 | 8230228 | 8267235 | 5499852 |
| scalar | 766584240 | 152937934 | 66942399 | 764399324 | 190260862 | 166274320 | 93825300 | 95559295 | 54802606 | 47499600 |
| sse2 | 1193498332 | 437372514 | 230104601 | 1187866520 | 323530455 | 338013561 | 174301323 | 208846915 | 124750436 | 60384883 |
| ssse3 | 1190228675 | 437053366 | 230105739 | 1186707250 | 552054737 | 543218550 | 335073468 | 369739755 | 280637888 | 210078503 |
| avx2 | 2180627907 | 745302871 | 416391356 | 2142116678 | 1083173705 | 1137268631 | 612264786 | 693532441 | 531158733 | 405244069 |
| avx512f | 2554083102 | 928087533 | 485036431 | 2525119002 | 914704090 | 619670927 | 473661960 | 421055751 | 258080359 | 187427132 |
| avx512bw | 2551512373 | 945797983 | 581763618 | 2525744836 | 1698597850 | 1219972653 | 840483131 | 795844990 | 632036931 | 471744390 |
| fastest | avx512f | avx512bw | avx512bw | avx512bw | avx512bw | avx512bw | avx512bw | avx512bw | avx512bw | avx512bw |
| Intel(R) Celeron(R) CPU 1037U @ 1.80GHz |
| original | 227435757 | 118967685 | 46202376 | 665448554 | 117670881 | 18081596 | 41892143 | 9978007 | 9770283 | 6253233 |
| scalar | 752517266 | 170712661 | 75608014 | 746594321 | 216448494 | 145941099 | 111197604 | 88751917 | 51952096 | 45308805 |
| sse2 | 1358775062 | 475747643 | 247668256 | 1337167125 | 438347056 | 338514930 | 222947153 | 202363042 | 125217529 | 63075800 |
| ssse3 | 1362224766 | 475679195 | 247727092 | 1336512298 | 703883328 | 509146007 | 383637372 | 325364818 | 242026763 | 183359880 |

-   static IRQ assignments for the mellanox driver

```
wget https://raw.githubusercontent.com/efschu/AP-HA-CIAB-ISER/master/irqbalance.sh
chmod +x irqbalance.sh
./irqbalance.sh
```

-   you can play with the Mellanox tuning parameter if you have OFED installed, just type in bash either

```
mlnx_tune -p HIGH_THROUGHPUT
or
mlnx_tune -p LOW_LATENCY_VMA
```

-   set CPU governor to performance

```
sudo apt-get install cpufrequtils
echo 'GOVERNOR="performance"' | sudo tee /etc/default/cpufrequtils
sudo systemctl disable ondemand
```

-   because of the esxi io scheduler you can get better performance in using multiple LUNs over one big LUN (yes, even if they are located on the same ZFS)
-   esxi does not support *real* multipathing, but you can workaround this behaviour and increase performance by

```
esxcli storage nmp device list
esxcli storage nmp device set --device `<naa_id>` --psp VMW_PSP_RR
esxcli storage nmp psp roundrobin deviceconfig set --device `<naa_id>` --iops 1 --type iops
```

- for tcp based iscsi test if you get better iops with delay ack disabled for esxi: https://kb.vmware.com/s/article/1002598
- on the linux side:
```
echo 1 > /proc/sys/net/ipv4/tcp_low_latency
```

### [active both controllers active_passive_passive_active]

-   If you have multiple ZFS _arrays_ you can do some manual load balancing and split them across primary/secondary node with Resource Location Preferences, create a second ip-resource-group/zfs-group/lun-group, add a secondary scst target in scst.conf on both nodes and make the scst_init run on both nodes (clone) 
-   example configuration:
```
https://github.com/efschu/AP-HA-CIAB-ISER/blob/master/acitve-passive_passive-active_dual-zpool.cib.xml
https://github.com/efschu/AP-HA-CIAB-ISER/blob/master/acitve-passive_passive-active_dual-zpool.scst.conf
```
### zfs-auto-snapshot

-   for additional data protection you can use zfs-auto-snapshot, but be sure there is always space left on your dataset
```
apt install zfs-auto-snapshot
```
-   if you want to be sure in not overcommiting your dataset, you can use my zfs-auto-delete-snapshot script, which will start deleting snapshots starting with oldest one until free space limit is reached or no snapshots are left
```
apt install bc
cd /usr/local/sbin/
wget https://raw.githubusercontent.com/efschu/AP-HA-CIAB-ISER/master/zfs-auto-delete-snapshot.sh
chmod +x zfs-auto-delete-snapshot.sh
```
-   you can run it manualy or create a cron job
```
cd /etc/cron.d/
wget https://raw.githubusercontent.com/efschu/AP-HA-CIAB-ISER/master/zfs-auto-delete-snapshot
```

- for accessing VM data from the snapshots you **either** have to install vmfs-tools (which does only support VMFS**5** atm), clone the snapshot and mount it localy, then you can use scp e.g. to copy your VM data and access it **or** export it as seperate lun to an esxi host - you have to make a clone anyway
```
apt-get install vmfs-tools
zfs list -t snapshot
```
choose your snapshot e.g. RAIDZ/vol-lun2@zfs-auto-snap_hourly-something-something
```
zfs clone RAIDZ/vol-lun2@zfs-auto-snap_hourly-something-something RAIDZ/some-clone-name
mkdir /some-directory-name
vmfs-fuse /dev/zvol/RAIDZ/some-clone-name-part1 /some-directory-name/
cd /some-directory-name
ls
```
access the data you are looking for, then (optional) delete the clone
```
zfs destroy RAIDZ/some-clone-name
```

### [some results]
-   these test were done on 3-way esxi 6.7 cluster while the hosts were loaded quiet well (~70%), so these tests were not maxing out the san for 100% - but a good indicator on how it performs (on production) - the iometer bench was done from all three hosts parallel - except the single 4k latency run

single_4k_read


![single_4k_read](https://github.com/efschu/AP-HA-CIAB-ISER/raw/master/single_4k_read.JPG)


4k_rand_100_read


![4k_rand_100_read](https://github.com/efschu/AP-HA-CIAB-ISER/raw/master/4k_rand_100_read.JPG)


4k_rand_100_write


![4k_rand_100_write](https://github.com/efschu/AP-HA-CIAB-ISER/raw/master/4k_rand_100_write.JPG)


4k_seq_50_read


![4k_seq_50_read](https://github.com/efschu/AP-HA-CIAB-ISER/raw/master/4k_seq_50_read.JPG)


32k_rand_50_write


![32k_rand_50_write](https://github.com/efschu/AP-HA-CIAB-ISER/raw/master/32k_rand_50_write.JPG)


32k_rand_75_write


![32k_rand_75_write](https://github.com/efschu/AP-HA-CIAB-ISER/raw/master/32k_rand_75_write.JPG)


32k_seq_100_read


![32k_seq_100_read](https://github.com/efschu/AP-HA-CIAB-ISER/raw/master/32k_seq_100_read.JPG)


256k_rand_100_write


![256k_rand_100_write](https://github.com/efschu/AP-HA-CIAB-ISER/raw/master/256k_rand_100_write.JPG)


256k_seq_100_read


![256k_seq_100_read](https://github.com/efschu/AP-HA-CIAB-ISER/raw/master/256k_seq_100_read.JPG)


256k_seq_100_write


![256k_seq_100_write](https://github.com/efschu/AP-HA-CIAB-ISER/raw/master/256k_seq_100_write.JPG)


-   some single vm atto runs


pcie3x16_iser_silver_1_bw


![pcie3x16_iser_silver_1_bw](https://github.com/efschu/AP-HA-CIAB-ISER/raw/master/pcie3x16_iser_silver_1_bw.JPG)


pcie3x16_iser_silver_4_bw


![pcie3x16_iser_silver_4_bw](https://github.com/efschu/AP-HA-CIAB-ISER/raw/master/pcie3x16_iser_silver_4_bw.JPG)


pcie3x16_iser_silver_10_bw


![pcie3x16_iser_silver_10_bw](https://github.com/efschu/AP-HA-CIAB-ISER/raw/master/pcie3x16_iser_silver_10_bw.JPG)


pcie3x16_iser_silver_256_bw


![pcie3x16_iser_silver_256_bw](https://github.com/efschu/AP-HA-CIAB-ISER/raw/master/pcie3x16_iser_silver_256_bw.JPG)




-   my testlab initiator was based on old LGA1366 platform with 2x E5620 192GB ram esxi6.7 and a Mellanox Connect X4 VPI @ PCIe2 8x (in theroy the slot limitations are 4GB/s w/o overhead), all test were done with sync=always and compression=lz4 

![QD1](https://github.com/efschu/AP-HA-CIAB-ISER/raw/master/pcie2x8_iser_silver_1_bw_iser.JPG)

![QD10](https://github.com/efschu/AP-HA-CIAB-ISER/raw/master/pcie2x8_iser_silver_10_bw_iser.JPG)

![QD256](https://github.com/efschu/AP-HA-CIAB-ISER/raw/master/pcie2x8_iser_silver_256_bw_iser.JPG)

2 VMs parallel run
![QD256_2VMs_parallel](https://github.com/efschu/AP-HA-CIAB-ISER/raw/master/pcie2x8_iser_silver_256_bw_2_parallel.JPG)