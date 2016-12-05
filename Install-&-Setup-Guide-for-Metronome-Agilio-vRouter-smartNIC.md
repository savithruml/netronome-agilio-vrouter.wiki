# Netronome SmartNic Install Guide

NOTE: This guide assumes that you have already inserted the Netronome NIC on the server

## On all nodes
* Install Ubuntu 14.04.4 on all the nodes in the setup
* Download Netronome (Agilio vRouter) package & copy to all the nodes
* Untar the copied file,

         (all-nodes)# tar -xvf Agilio_vRouter_Juniper_Drop_6.tar
         (all-nodes)# cd Agilio_vRouter_Juniper_Drop_6/
		
         (all-nodes)# tar -xvf ns-agilio-vrouter-fab_3.0.2.0-187.tgz
         (all-nodes)# tar -xvf agilio-vrouter_3.0.2.0_2016.11.15_build-187_3.13.0-68.tgz

         (all-nodes)# cd ns-agilio-vrouter-fab/
         (all-nodes)# dpkg -i contrail-install-packages_3.0.2.0-51~kilo_all.deb

         (all-nodes)# /opt/contrail/contrail_packages/setup.sh
         (all-nodes)# apt-get update

## On Netronome Compute Nodes

* Update Linux Kernel to the supported version

         (compute-nodes)# cd ../agilio-vrouter_3.0.2.0_2016.11.15_build-187_3.13.0-68/deps/
         (compute-nodes)# tar -xvf linux-3.13.0-68-generic-nfp.tgz
         (compute-nodes)# cd linux-3.13.0-68-generic-nfp/
         (compute-nodes)# ./setup.sh

* Update Grub & Reboot

         (compute-nodes)# vim /etc/default/grub

         Replace

         GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
                      with
         GRUB_CMDLINE_LINUX_DEFAULT="intel_iommu=on iommu=pt intremap=on"

         (compute-nodes)# update-grub
         (compute-nodes)# reboot

*
