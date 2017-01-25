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
