## Setting Up Virtual Box and Vagrant on Windows

If you do not have access to a Linux machine and need to create a VM on Windows, use this tutorial. 

### 1.	Install the following prerequisites: 
* 	[Git for Windows](https://gitforwindows.org/)
* 	[Virtual Box](https://www.virtualbox.org/wiki/Downloads)
* 	[Vagrant](https://www.vagrantup.com/downloads.html)

### 2.	Setup Linux Ubuntu VM
* 	Open git bash in admin mode and find out what your current directory is:
        
        '$ pwd'


*	Create a directory called vm_singularity and cd into it

        '$ mkdir -p /c/work/containers/vm_singularity'

        '$ cd /c/work/containers/vm_singularity'


*	Initialize and Download the base image:

        '$ vagrant init sylabs/singularity-3.2-ubuntu-bionic64 --box-version 20190529.0.0'

This will create a Vagrant file in the vm_singularity folder. 


*	To sync a Windows Host folder with the VM, edit the Vagrant file and add the following just before the “end” at the bottom:

config.vm.synced_folder "vmfiles", "/vagrant", type: "smb"

And create a folder called vmfiles under vm_singularity

        '$ mkdir vmfiles'

* Copy the container to execute into this vmfiles directory. Everything under here is visible in the vagrant VM


* Install Virtual Box Guest Additions by installing the vagrant plugin for it:

'$ vagrant plugin install vagrant-vbguest'


* Start the Ubuntu VM:

'$ vagrant up'

You will be prompted for your Windows username and password.


* ssh into the VM

'$ vagrant ssh'



* Install Singularity 3.0 or above from (https://www.sylabs.io/guides/3.0/user-guide/quick_start.html)


