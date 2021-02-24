## Setting Up VirtualBox and Vagrant on Windows or Mac

If you do not have access to a Linux machine and need to run Singularity on Windows or Mac, use this tutorial go set up a Vagrant-based Linux instance. The steps we outline for Vagrant setup and installation are based on the Singularity documentation found here: https://sylabs.io/guides/3.5/admin-guide/installation.html 

Our containers are built on Singularity v3.5, so we recommend users refer to the documentation for that version.

Following basic installation of Vagrant, we recommend additional steps for binding a local folder to the VM instance to facilitate running CERR container pipelines. 

## 1.	Install the following prerequisites: 
### Windows
* 	[Git for Windows](https://gitforwindows.org/)
* 	[VirtualBox](https://www.virtualbox.org/wiki/Downloads) (Vagrant is compatible with VirtualBox versions 4.0.x, 4.1.x, 4.2.x, 4.3.x, 5.0.x, 5.1.x, 5.2.x, 6.0.x, and 6.1.x)
* 	[Vagrant for Windows](https://www.vagrantup.com/downloads.html)
* [Vagrant Manager for Windows](https://www.vagrantmanager.com/downloads/)

### Mac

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


