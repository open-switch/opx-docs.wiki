Zero-touch provisioning (ZTP) allows you to provision new ONIE-enabled devices in your network automatically (without manual intervention) for quick deployment in large-scale environments. When you physically connect an ONIE-enabled device  to the network and boot it with a default factory configuration, it attempts to upgrade the software automatically and installs a configuration file from the network. 

ONIE-enabled devices use information that you configure on a dynamic host configuration protocol (DHCP) server to locate the necessary software image and configuration files on the network or to find the script to execute. If you do not configure the DHCP server to provide this information, the ONIE-enabled devices boots with the software and default factory configuration.

## Features
- Image and file system validation and standardization
- Automated configuration file generation and application
- Connectivity validation and topology based auto-provisioning