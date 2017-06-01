You can use virtualization software to evaluate and test OPX Base. A virtual machine (VM) uses the same software binaries as those executed on S6000-ON devices. The only exceptions are the hardware abstraction layer components — the system device interface (SDI) and switch abstraction interface (SAI) implementations.

When you install virtualization software on a VM platform, the installer replaces the SDI and SAI components with their VM-specific counterparts. The virtualization environment allows you to simulate and test various network topologies using OPX Base.

The virtualization infrastructure simulates hardware events and functionality:

- Temperature sensor readings
- Power supply unit (PSU) and fan tray events (removal/insertion)
- Small form factor (SFF) device events (removal/insertion)

## VM setup
The OPX VM executable is an automated tool that allows for rapid setup and running of an OPX Base VM instance.

### Prerequisite — all host platforms

**1**. Install [VirtualBox](https://www.virtualbox.org/).

**2**. Ensure the installed directory is added to the PATH, and `VT-x` is enabled in the BIOS for all CPUs.

### Prerequisite — Microsoft Windows only
**1**. Install [OpenSSH](https://winscp.net/eng/docs/guide_windows_openssh_server) and ensure the installed directory is added to the PATH.

**2**. Install [OpenSSH](https://winscp.net/eng/docs/guide_windows_openssh_server) and ensure the installed directory is added to the PATH.

> **NOTE**: OpenSSH is only required to connect to the VM — there is no need to run an SSH server.

**3**. Install [pscp](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) and ensure the installed directory is added to the PATH.

## Create VM
All host files work identical for Windows, Linux, and Mac OS X. Use the examples to create, delete, restart, delete all instance, or restart a session. Use `lvm.exe --help` to view available options. 

**1**. Download the OPX VM for your specific host platform:

  * [vm.exe](http://dell-networking.bintray.com/opx-images/opx-vm-tools/2.1.1/vm.exe) — Windows host
  * [lvm](http://dell-networking.bintray.com/opx-images/opx-vm-tools/2.1.1/lvm) — Linux (Ubuntu) host
  * [mvm](http://dell-networking.bintray.com/opx-images/opx-vm-tools/2.1.1/mvm) — Mac OS X host

**2**. Copy the host-specific executable to a local directory.

#### Create VM instance — Linux

    lvm.exe create <vm-name> --gui 

#### Delete VM instance — Linux

    lvm.exe delete <vm-name>

#### Restart VM instance — Linux

    lvm.exe restart <vm-name>

#### Delete VM instances — Linux

    lvm.exe cleanVms

#### Power off VM session — Linux

    lvm.exe poweroff <vm-name>

## Setup OPX Vagrant box

**1**. Copy the [OPX Vagrant](http://dell-networking.bintray.com/opx-images/opx-vm-tools/2.1.1/opx_vagrant.tgz) package to the desired directory.

**2**. Run the Vagrant initialization file, decompress the file, then optionally delete the tgz file.

    vagrant init
    tar xvzf opx_vagrant_1_1.tgz

**3**. Create and initialize the Vagrant box — ignore the shared folder warning.

    vagrant up

**4**. Connect to the Vagrant box.

    vagrant ssh