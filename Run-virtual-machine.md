You can use virtualization software to evaluate and test OPX Base. A virtual machine (VM) uses the same software binaries as those executed on S6000-ON devices. The only exceptions are the hardware abstraction layer components — the system device interface (SDI) and switch abstraction interface (SAI) implementations.

When you install virtualization software on a VM platform, the installer replaces the SDI and SAI components with their VM-specific counterparts. The virtualization environment allows you to simulate and test various network topologies using OPX Base.

The virtualization infrastructure simulates hardware events and functionality:

- Temperature sensor readings
- Power supply unit (PSU) and fan tray events (removal/insertion)
- Small form factor (SFF) device events (removal/insertion)

##  Select virtual machine software
We recommend using Oracle VM VirtualBox Manager to virtualize or test OPX Base. Go to [VirtualBox](https://www.virtualbox.org/) to download the virtual machine software, then see [Install on Linux hosts](https://www.virtualbox.org/manual/ch02.html#install-linux-host) to verify your current system meets all installation requirements.

You can also use VMware Workstation Player (free version), or VMware Workstation Pro if you have a current paid license.

## Install VirtualBox from Debian package
NEED STEPS FROM DEVELOPMENT

See [Install OPX Base](https://github.com/open-switch/opx-docs/wiki/Install-OPX-Base-on-Dell-S6000-ON-platform) for complete installation information.