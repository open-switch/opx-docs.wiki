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
All host files work identical for Windows, Linux, and Mac OS X. Use the examples to create, delete, restart, delete all instances, or restart a session. Use the `--help` option with commands to view available options. 

**1**. Download the OPX VM for your specific host platform:

  * [vm.exe](https://archive.openswitch.net/vm-tools/2.2.0/vm.exe) — standalone executable for Windows host (Windows 7 and 10)
  * [lvm](https://archive.openswitch.net/vm-tools/2.2.0/lvm) — standalone executable for Linux host (tested Ubuntu 16.04 LTS)
  * [mvm](https://archive.openswitch.net/vm-tools/2.2.0/mvm) — standalone executable for Mac OS X host (Mac OS Sierra)

**2**. Copy the host-specific executable to a local directory.

**3**. Run the executable.

#### Create VM instance

    vm.exe create <vm_name> --gui 

#### Power off a VM session

    vm.exe poweroff <vm_name>

#### Restart an existing VM session

    vm.exe restart <vm_name>

#### Delete a specific VM

    vm.exe delete <vm_name>

#### Delete all existing VMs

    vm.exe cleanVms

The VM tool is able to download onie-recovery and onie-installer files from an URL. Users can optionally use local copies of these files. Here is a two examples:

Use URL to get a specific .iso and .bin files:

    vm.exe create vm1 --iso http://<your_url>/onie-kvm_x86_64-r0.iso --bin  https://<your_url>/OPX-installerXX_x86_64.bin

Use local copies of the files:

    vm.exe create vm1 --iso c:\temp\onie-kvm_x86_64-r0.iso --bin c:\opx-onie-installer.bin

## Connect to Vagrant box

**1**. Copy the [OPX Vagrant](https://archive.openswitch.net/vm-tools/2.2.0/opx_vagrant.tgz) package to the desired directory.

**2**. Initialize the Vagrant environment.

    vagrant init 

**3**. Decompress the `.tgz` file which contains the Vagrant box and configuration file.

    tar xvzf opx_vagrant_1_1.tgz

**4**. Create and configure the Vagrant box — ignore the shared folder warning.

    vagrant up

**5**. Connect to the Vagrant box via SSH and access the shell.

    vagrant ssh