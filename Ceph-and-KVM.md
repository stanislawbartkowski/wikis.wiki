# Ceph 

https://ceph.io/

Ceph storage platform requires a bunch of nodes and disk to run but for testing, it is possible to set up a small training cluster using KVM and single machine.<br>

Testing machine: 16GB, 8 cores.<br>

# KVM cluster

https://computingforgeeks.com/install-and-configure-ceph-storage-cluster-on-centos-linux/

Every node is installed as minimal CentOS-* and 20 GB local disk.<br>
Follow design described there but obviously scale down the size of the nodes. <br>

| Node | RAM | CPU 
| --- | --- | --- |
| cephadmin | 2GB | 1 |
| cephmon01 | 2GB | 1 |
| cephmon02 | 2GB | 1 |
| cephmon03 | 2GB | 1 |
| cephosd01 | 4GB | 2 |
| cephosd02 | 4GB | 2 |
| cephosd02 | 4GB | 2 |

For every osd node, create and attach an additional disk. The disk can be created either manually or from KVM GUI.<br>

> qemu-img create -f qcow2 DISKOSD01.qcow2 20G<br>

# Installation

Follow the instruction in the article.<br>

https://computingforgeeks.com/install-and-configure-ceph-storage-cluster-on-centos-linux/

Steps in summary.<br>

* Run installation on *cepgadmin* node.
* Setup passwordless root connection from *cephadmin* node to all other nodes. <br>
* Share the same copy of /etc/hosts on all nodes.
* Install *epel*, *ansible* and *git*.<br>
* Test passwordless connection: *ansible all -m ping*
* Run: *pip3 install -r requirements.txt*
* 