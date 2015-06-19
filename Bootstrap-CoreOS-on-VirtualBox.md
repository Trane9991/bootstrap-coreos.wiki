# Bootstrap CoreOS on VirtualBox

To bootstrap CoreOS on VirtualBox we need to accomplish next steps:

* [Install VirtualBox](https://www.virtualbox.org/wiki/Downloads)
* [download coreos_bootstrap.iso](https://s3-us-west-2.amazonaws.com/coreos-bootstrap/coreos_bootstrap.iso)
* Run VirtualBox and Create new VM

![VB](http://img.ctrlv.in/img/15/06/19/5584231aa59f5.jpg)

* Choosing **Type: Linux**, and **Version: Gentoo**(because CoreOS is based on Gentoo distribution)

![NewVM](http://img.ctrlv.in/img/15/06/19/55842393dac45.jpg)

* Choose how many memory you need(for testing purposes I prefer 1 Gb but it depends on number of containers that you are planning to run)

![VMRAM](http://img.ctrlv.in/img/15/06/19/558424cf854aa.jpg)

* Create Virtual Hard Drive(for testing 8 GB is enough but it can depend) 

![VM_HD](http://img.ctrlv.in/img/15/06/19/5584250906978.jpg)

* Choose Hard Drive VDI type

![VM_HD_TYPE](http://img.ctrlv.in/img/15/06/19/5584256b24695.jpg)

* Choose Hard Drive Dynamicly Allocated size

![VM_DG_SIZE_TYPE](http://img.ctrlv.in/img/15/06/19/558425c918fa7.jpg)

* Choose Hard Drive Maximum size

![VM_HD_SIZE](http://img.ctrlv.in/img/15/06/19/558426a0396fe.jpg)

* And push **Create button**

* Now, when you have created VM, go into **Settings**

![VM_Settings](http://img.ctrlv.in/img/15/06/19/558426f57cf92.jpg)

* Go into **Storage** page, and insert **coreos_bootstrap.iso** into virtual drive

![[VM_DISK]](http://img.ctrlv.in/img/15/06/19/5584277980c04.jpg)

* Also go into **Network** page, and make interface attached to **Bridged adapter** so Virtual Machine could be accessible from network, and can receive IP from local DHCP

![VM_NET](http://img.ctrlv.in/img/15/06/19/558427df72f68.jpg) 

* Press **OK** and start VM

![VM_Strat](http://img.ctrlv.in/img/15/06/19/5584289c2eed8.jpg)