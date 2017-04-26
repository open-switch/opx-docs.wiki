Zero-touch provisioning (ZTP) allows network devices to be quickly deployed in large-scale environments, without manual intervention. OpenSwitch OPX provides a number of configurable bootstrap operation workflows that extend beyond loading a configuration and an ONIE boot image.

## Features
- Image and file system validation and standardization
- Automated configuration file generation and application
- Connectivity validation and topology based auto-provisioning

## Before you start

Ensure that the switch has access to the following resources:

- DHCP server which contains the path to the software image location and configuration files on the network
- Access to the HTTP/TFTP/FTP server on which the software image and configuration files are stored

## Configure ZTP