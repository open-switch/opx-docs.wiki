OPX code is developed to be portable to various hardware platforms. Only a very small amount of code is platform-specific — most platform-specific capabilities are defined in configuration files located at system initialization time.

The switch abstraction interface (SAI) and system device interface (SDI) components contain network processing unit (NPU) and system device-specific codes. The existing components can be reused on platforms that share the same NPU and/or system devices.

The code for network adaptation services (NAS) and the platform adaptation service (PAS) components are hardware-independent. Porting the NAS and PAS components to a new platform involves creating new configuration and initialization script files for that specific platform.

The configuration for the temperature control (TC) component (architecturally) is in the software layer above the PAS — it also needs to be adapted to the thermal characteristics of new platforms.

All platform configuration files are stored in [opx-platform-config](https://github.com/open-switch/opx-platform-config). For each new platform, you must create a directory in the opx-platform-config repository, for example _dell/S6000/cfg_. The directory name follows the convention:

    <vendor_name>/<platform_name>/cfg

##Platform scripts
These scripts are called at platform initialization time and shutdown. The scripts can be adapted for new platforms and are optional depending on how developers decide to initialize or shutdown a given hardware platform.

###Platform initialization script
The platform initialization script is executed once at startup — it needs to be included in the `systemd` startup configuration. It can perform various tasks, such as CPLD initialization or SMBus controller initialization — depending on the platform. See [s6k_platform.sh](https://github.com/open-switch/opx-platform-config/blob/master/dell/S6000/cfg/s6k_platform.sh) for an example of a platform initialization script.

###Platform shutdown script
See [platform_shutdown.sh](https://github.com/open-switch/opx-platform-config/blob/master/dell/S6000/cfg/lib/systemd/system-shutdown/platform_shutdown.sh) for an example of a platform shutdown script.

##SDI component portability information
Porting the SDI component to a new hardware platform includes:

- Creating SDI configuration files for the new platform
- Implementing new low-level device drivers (if the new hardware platform has previously unsupported hardware modules)

##NPU porting information
OPX uses SAI API 0.9.4 currently.

##SAI portability — using a compatible Broadcom NPU
A Broadcom-compatible SAI binary (SAI API 0.9.4 compatible) is available in binary form. Its current version supports Trident-II, Maverick, and Tomahawk Broadcom chipsets.

You need to create a SAI initialization file (`init.xml`) which is required by the OPX SAI BCM implementation. This file contains parameter definitions including:

- Port LED information
- Logical port description
- NPU traffic scheduler configuration
- Number of lanes per port (correspond to logical ports in breakout modes)
- Number of physical and logical ports for the NPU (logical ports corresponding to breakout modes)

See [init.xml](https://github.com/open-switch/opx-platform-config/blob/master/dell/S6000/cfg/sai/init.xml) for an example of a SAI initialization file.

##Using a new NPU
You have the following options when porting to a new NPU:

- Obtain a SAI implementation compatible with the current API version (0.9.4) for the particular NPU (alternatively, SAI API 0.9.6 and SAI API 1.0 will be supported in the future)
- Develop a separate implementation of the NDI API (part of the NAS) to adapt a SAI implementation not compatible with API version 0.9.4, or a completely different vendor SDK

###NAS porting information
See [cfg](https://github.com/open-switch/opx-nas-platform-s6000/tree/master/cfg) for example NAS porting information.