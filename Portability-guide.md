OPX code is developed to be portable to various hardware platforms. Only a very small amount of code is platform-specific - most platform-specific capabilities are defined in configuration files located at system initialization time.

The switch abstraction interface (SAI) and system device interface (SDI) components contain network processing unit (NPU) and system device-specific codes. The existing components can be reused on platforms that share the same NPU and/or system devices.

The code for network adaptation services (NAS) and the platform adaptation service (PAS) components are hardware-independent. Porting the NAS and PAS components to a new platform involves creating new configuration and initialization script files for that specific platform.

