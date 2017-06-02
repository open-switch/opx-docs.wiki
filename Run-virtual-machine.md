You can use virtualization software to evaluate and test OPX Base. A virtual machine (VM) uses the same software binaries as those executed on S6000-ON devices. The only exceptions are the hardware abstraction layer components — the system device interface (SDI) and switch abstraction interface (SAI) implementations. 

The OPX VM executable is an automated tool that allows for rapid setup and running of an OPX VM instance. The `opx_vagrant.tgz` compressed file contains `opx_base.box` and the Vagrant configuration file.

Here's what you need to do:

- Install VirtualBox on the platform of your choice
- Create virtual machine
- Connect to Vagrant box

## All host platforms
Install [VirtualBox](https://www.virtualbox.org/), then ensure the installed directory is added to the PATH and `VT-x` is enabled in the BIOS for all CPUs.

## Microsoft Windows only
**1**. Install [OpenSSH](https://winscp.net/eng/docs/guide_windows_openssh_server) and ensure the installed directory is added to the PATH.

> **NOTE**: OpenSSH is only required to connect to the VM — no need to run an SSH server.

**2**. Install [pscp](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) and ensure the installed directory is added to the PATH.

## Create virtual machine
All host files work identical for Windows, Linux, and Mac OS X. Use the examples to create, delete, restart, delete all instances, or restart a session. Use the `--help` option with all commands to view available options. 

**1**. Download the OPX VM for your specific host platform:

  * [vm.exe](http://dell-networking.bintray.com/opx-images/opx-vm-tools/2.1.1/vm.exe) — Windows host (Windows 7)
  * [lvm](http://dell-networking.bintray.com/opx-images/opx-vm-tools/2.1.1/lvm) — Linux host (Ubuntu 16.04 LTS)
  * [mvm](http://dell-networking.bintray.com/opx-images/opx-vm-tools/2.1.1/mvm) — Mac OS X host (Mac OS Sierra 10.12.3 only)

**2**. Copy the host-specific executable to a local directory.

#### Create VM instance — Windows
Create new VM with GUI terminal session:

    vm.exe create <vm-name> --gui 

Get specific `.iso` and `.bin` files:

    vm.exe create vm1 --iso http://dell-networking.bintray.com/opx-images/onie-kvm_x86_64-r0.iso --bin  https://dell-networking.bintray.com/opx-images/opx-onie-installer_1.1_amd64.bin

Use local file copies:

    vm.exe create vm1 --iso c:\temp\onie-kvm_x86_64-r0.iso --bin c:\opx-onie-installer_1.1_amd64.bin

#### Delete VM instance — Windows

    vm.exe delete <vm-name>

#### Restart VM instance — Windows

    vm.exe restart <vm-name>

#### Delete all VM instances — Windows

    vm.exe cleanVms

#### Power off VM session — Windows

    vm.exe poweroff <vm-name>

## Connect to Vagrant box

**1**. Copy the [OPX Vagrant](http://dell-networking.bintray.com/opx-images/opx-vm-tools/2.1.1/opx_vagrant.tgz) package to the desired directory.

**2**. Initialize the Vagrant environment.

    vagrant init 

**3**. Decompress the `.tgz` file which contains the Vagrant box and configuration file.

    tar xvzf opx_vagrant_1_1.tgz

**4**. Create and configure the Vagrant box — ignore the shared folder warning.

    vagrant up

**5**. Connect to the Vagrant box via SSH and access the shell.

    vagrant ssh