You can use virtualization software to evaluate and test OPX Base. A virtual machine (VM) uses the same software binaries as those executed on S6000-ON devices. The only exceptions are the hardware abstraction layer components — the system device interface (SDI) and switch abstraction interface (SAI) implementations.

When you install virtualization software on a VM platform, the installer replaces the SDI and SAI components with their VM-specific counterparts. The virtualization environment allows you to simulate and test various network topologies using OPX Base.

The virtualization infrastructure simulates hardware events and functionality:

- Temperature sensor readings
- Power supply unit (PSU) and fan tray events (removal/insertion)
- Small form factor (SFF) device events (removal/insertion)

##  Setup and run VM instance

**1**. Add `opx-apt` to _/etc/apt/sources.list_, update, then install in `opx-dell-vm`.

    echo "deb http://dl.bintray.com/open-switch/opx-apt jessie main" | sudo tee -a /etc/apt/sources.list
    sudo apt-get update
    sudo apt-get install -y --force-yes opx-dell-vm

**2**. Verify the installed directory is added to the PATH, then verify `VT-x` is enabled in the BIOS for all CPUs.

**3**. Copy the executable to a local directory, then create an instance.

    sudo lvm.exe create <vm-name> --gui 

**4**. (Optional) Restart the instance.

    sudo lvm.exe restart <vm-name>

**5**. (Optional) Delete the instance.

    sudo lvm.exe delete <vm-name>

**6**. (Optional) Power off the VM session.

    sudo lvm.exe poweroff <vm-name>

**7**. (Optional) Delete all existing VM instances.

    sudo lvm.exe cleanVms

## Install OPX Base
See [Install OPX Base](https://github.com/open-switch/opx-docs/wiki/Install-OPX-Base-on-Dell-S6000-ON-platform) for complete installation information.