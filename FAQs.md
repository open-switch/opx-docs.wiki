### Q: What is OpenSwitch OPX Base?
**A**: The OpenSwitch OPX Base system is an innovative operating system for network systems. It uses an unmodified Linux kernel and standard distribution to take advantage of rich ecosystem, and also provide flexibility in customizing your system according to your network needs.

***

### Q: What is SAI? 
**A**: SAI stands for _switch abstraction interface_ and is a common API that is supported by many switch ASIC vendors. OPX Base uses the SAI to program multiple ASIC platforms naturally.

***

### Q: Is OPX Base a Linux distribution?
**A**: OPX Base is Linux-based but not a distribution by itself. OPX Base runs on Debian Jessie and has also been ported to Ubuntu (as a snap).

***

### Q: How do I build an ONIE installer image?
**A**: The build process is fully automated (see [OpenSwitch ONIE installer](https://github.com/open-switch/opx-onie-installer/blob/master/README.md) and [opx-build](https://github.com/open-switch/opx-build) for complete information.

***

### Q: How do I build an OPX Base image?
**A**: Follow the [OpenSwitch build system](https://github.com/open-switch/opx-docs/wiki/OpenSwitch-build-system) instructions to produce an OpenSwitch OPX Base image.

***

### Q: How do I get the OPX Base source code?
**A**: OPX Base is fully open-sourced at GitHub, and distributed under an Apache license. It is maintained as multiple repositories, instead of a single large repo for manageability reasons (see [Repositories](https://github.com/open-switch/opx-docs/wiki/Repositories) for a complete listing).

***

### Q: Why are certain SAI implementations only distributed in binary form?
**A**: SAI defines the common API supported by multiple ASIC vendors. The SAI implementation depends on each individual vendor's SDK, which may not be open-sourced itself. Depending on the vendor's license model, OPX Base may or may not be allowed to open source the SAI implementation.

***
### Q: Which hardware platforms and ASIC chipsets are you running OPX Base on?
**A**: The current release of OPX Base supports Dell S6000-ON devices only. Future implementations will support various devices and platforms.

***
### Q: Does OPX Base have it's own hardware?
**A**: OPX Base is purely a software solution.

***
### Q: How can I port OPX Base to a new device?
**A**: See the [OPX Base porting guide](https://github.com/open-switch/opx-docs/wiki/OPX-porting-guide) for complete information.

***
### Q: How can I contribute to OPX Base?
**A**: OPX Base welcomes collaboration with the community in many different capacities. See [Contribute to OPX Base](https://github.com/open-switch/opx-docs/wiki/Contribute-to-OpenSwitch-OPX-Base), [Contribute to OpenSwitch](http://governance.openswitch.net/governance/contributor-onboarding.html#contributing), and [Report bugs](https://github.com/open-switch/opx-docs/wiki/Report-bugs) for complete information.