This information provides a list of all OPX repositories which are mapped to architecture components. Each repository contains a README file that provides a detailed description of the repository. Also listed are example Ansible roles for provisioning OPX and Chef, Puppet, and Salt examples.

> **IMPORTANT: The SAI implementation is provided as a set of binary shared object libraries which contain proprietary third-party code and cannot be open sourced.**

| Respository | Description |
|------------|-------------|
| [opx-alarm](https://github.com/open-switch/opx-alarm) | Alarm definitions |
| [opx-base-model](https://github.com/open-switch/opx-base-model) | YANG model definitions |
| [opx-build](https://github.com/open-switch/opx-build) | OPX image build information |
| [opx-common-utils](https://github.com/open-switch/opx-common-utils) | Common utilities and OS wrapper |
| [opx-core](https://github.com/open-switch/opx-core) | OPX core files |
| [opx-cps](https://github.com/open-switch/opx-cps) | CPS object library |
| [opx-db-sql](https://github.com/open-switch/opx-db-sql) | SQL database implementation |
| [opx-docs](https://github.com/open-switch/opx-docs) | OPX documentation |
| [opx-logging](https://github.com/open-switch/opx-logging) | Log functions — syslog |
| [opx-manifest](https://github.com/open-switch/opx-manifest) | Manifest files |
| [opx-nas-acl](https://github.com/open-switch/opx-nas-acl) | ACL implementation |
| [opx-nas-common](https://github.com/open-switch/opx-nas-common) | Common utilities used by NAS modules |
| [opx-nas-daemon](https://github.com/open-switch/opx-nas-daemon) | Main NAS daemon source file and packet I/O implementation |
| [opx-nas-interface](https://github.com/open-switch/opx-nas-interface) | Device interface support — ports, VLAN, LAG, and so on |
| [opx-nas-l2](https://github.com/open-switch/opx-nas-l2) | Layer 2 functionality support — STP, and so on |
| [opx-nas-l3](https://github.com/open-switch/opx-nas-l3) | Layer 3 functionality — routing, and so on |
| [opx-nas-linux](https://github.com/open-switch/opx-nas-linux) | Linux native API mediation layer |
| [opx-nas-ndi](https://github.com/open-switch/opx-nas-ndi) | NDI implementation — middleware to access the SAI API |
| [opx-nas-ndi-api](https://github.com/open-switch/opx-nas-ndi-api) | NDI API definitions |
| [opx-nas-platform-s6000](https://github.com/open-switch/opx-nas-platform-s6000) | Deprecated |
| [opx-nas-platform-vm](https://github.com/open-switch/opx-nas-platform-vm) | Deprecated |
| [opx-nas-qos](https://github.com/open-switch/opx-nas-qos) | QoS functionality |
| [opx-onie-installer](https://github.com/open-switch/opx-onie-installer) | OpenSwitch ONIE installer |
| [opx-pas](https://github.com/open-switch/opx-pas) | PAS daemon implementation |
| [opx-platform-config](https://github.com/open-switch/opx-platform-config) | Platform adaptation description files |
| [opx-sai-common](https://github.com/open-switch/opx-sai-common) | Deprecated |
| [opx-sai-common-utils](https://github.com/open-switch/opx-sai-common-utils) | Deprecated |
| [opx-sai-vm](https://github.com/open-switch/opx-sai-vm) | SAI implementation for OpenSwitch simulator/virtual machine |
| [opx-sdi-api](https://github.com/open-switch/opx-sdi-api) | Deprecated (consolidated with opx-sdi-sys)|
| [opx-sdi-device-drivers](https://github.com/open-switch/opx-sdi-device-drivers) | Deprecated (consolidated with opx-sdi-sys)|
| [opx-sdi-framework](https://github.com/open-switch/opx-sdi-framework) | Deprecated (consolidated with opx-sdi-sys)|
| [opx-sdi-sys](https://github.com/open-switch/opx-sdi-sys) | High-level SDI device aggregation functionality |
| [opx-sdi-sys-vm](https://github.com/open-switch/opx-sdi-sys-vm) | Deprecated (consolidated with opx-sdi-sys)|
| [opx-snmp](https://github.com/open-switch/opx-snmp) | SNMP agent implementation |
| [opx-system-utils](https://github.com/open-switch/opx-system-utils) | Tools and services for monitoring system status and telemetry |
| [opx-test](https://github.com/open-switch/opx-test) | Basic PAS, NAS, and CPS check |
| [opx-tmpctrl](https://github.com/open-switch/opx-tmpctl) | Temperature control implementation |
| [opx-tools](https://github.com/open-switch/opx-tools) | OPX tools |

| DevOps support | Description |
|------------|-------------|
| [ansible-role-opx-acl](https://github.com/open-switch/ansible-role-opx-acl) | Sample Ansible role to provision OPX ACL table | Example Ansible role to provision OPX MAC address table |
| [ansible-role-opx-mac](https://github.com/open-switch/ansible-role-opx-mac) | Sample Ansible role to provision OPX MAC address table |
| [ansible-role-opx-qos](https://github.com/open-switch/ansible-role-opx-qos) | Sample Ansible role to provision OPX QoS tables |
| [ansible-role-opx-system](https://github.com/open-switch/ansible-role-opx-system) | Sample Ansible role to provision OPX via Linux utilities |
| [chef-opx-examples](https://github.com/open-switch/chef-opx-examples) | Sample Chef cookbooks to configure BGP quagga, interface, LLDP, port mirroring, and route | 
| [puppet-opx-examples](https://github.com/open-switch/puppet-opx-examples) | Sample Puppet modules to configure BGP quagga, interface, LLDP OPX, port mirroring, and route |
| [salt-opx-examples](https://github.com/open-switch/salt-opx-examples) | Sample Salt states to configure BGP quagga, CLOS fabric, interface, LLDP, port mirroring, route |    