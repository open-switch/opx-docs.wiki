You can use virtualization software to evaluate and test OPX Base. A virtual machine (VM) uses the same software binaries as those executed on S6000-ON devices. The only exceptions are the hardware abstraction layer components — the system device interface (SDI) and switch abstraction interface (SAI) implementations.

When you install virtualization software on a VM platform, the installer replaces the SDI and SAI components with their VM-specific counterparts. The virtualization environment allows you to simulate and test various network topologies using OPX Base.

The virtualization infrastructure simulates hardware events and functionality:

- Temperature sensor readings
- Power supply unit (PSU) and fan tray events (removal/insertion)
- Small form factor (SFF) device events (removal/insertion)

## Requirements
- Workstation or laptop with a minimum of 4 GB RAM and at least 64 GB disk space available — additional RAM may be required to run more than one VM (each one uses 2 GB RAM and 16 GB disk space at run-time)
- Windows or Linux for the host system and VirtualBox 5.0.x or higher (or VMware Workstation 12 or higher) for the environment
- 64-bit x86 CPU with 1.3 GHz or faster core speed (dual-core recommended)
- Ethernet network interface connected to your network
- Open virtual appliance (OVA) OPX Base file — contains a bootable ONIE image
- Binary software image for OPX Base

##  Select virtualization software
We recommend using Oracle VM VirtualBox Manager to virtualize or test OPX Base. Go to [VirtualBox](https://www.virtualbox.org/) to download the virtualization software, then see [Install on Linux hosts](https://www.virtualbox.org/manual/ch02.html#install-linux-host) to verify your current system meets all installation requirements.

> **NOTE**: You can also use Workstation Pro if you have a current paid license.

## Run OPX VM instance
The OPX VML tool allows you to setup and run an OPX virtual machine instance.

**1**. Download and install [VirtualBox](https://www.virtualbox.org) and insure the installed directory is added to the PATH.

**2**. Ensure `VT-x` is enabled in the BIOS for all CPUs.

See [Install OPX Base](https://github.com/open-switch/opx-docs/wiki/Install-OPX-Base-on-Dell-S6000-ON-platform) for complete installation information.