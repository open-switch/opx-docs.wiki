## Welcome to OpenSwitch OPX Wiki!

- [OpenSwitch OPX system overview](https://github.com/open-switch/opx-docs/wiki/OpenSwitch-OPX-system-overview)
- [OPX software releases](https://github.com/open-switch/opx-docs/wiki/OPX-releases)
- [Hardware support](https://github.com/open-switch/opx-docs/wiki/hardware-support)
- [OpenSwitch OPX contributor guide](https://github.com/open-switch/opx-docs/wiki/Contributor-guide)
- [Frequently asked questions (FAQs)](https://github.com/open-switch/opx-docs/wiki/FAQs)

### Install
- [Install OPX on Dell EMC ON-series platforms](https://github.com/open-switch/opx-docs/wiki/Install-OPX-on-Dell-EMC-ON-series-platforms)
- [Run virtual machine](https://github.com/open-switch/opx-docs/wiki/Run-virtual-machine)
- [OPX package operation](https://github.com/open-switch/opx-docs/wiki/OPX-package-operation)
- [OPX commands](https://github.com/open-switch/opx-docs/wiki/OPX-commands)
- [Hardware virtualization](https://github.com/open-switch/opx-docs/wiki/Hardware-virtualization)

### Build
- [Build ONIE installer image](https://github.com/open-switch/opx-onie-installer/blob/master/README.md)
- [OPX build](https://github.com/open-switch/opx-build)
- [Repositories](https://github.com/open-switch/opx-docs/wiki/Repositories)

### Configure
- [Network integration](https://github.com/open-switch/opx-docs/wiki/Network-integration)
  - [Interfaces](https://github.com/open-switch/opx-docs/wiki/Interfaces)
  - [Layer 2 bridging](https://github.com/open-switch/opx-docs/wiki/Layer-2)
  - [Layer 3 routing](https://github.com/open-switch/opx-docs/wiki/Layer-3)
  - [Port mirroring and sFlow](https://github.com/open-switch/opx-docs/wiki/Port-mirroring-and-sFlow)
  - [Access control lists (ACLs)](https://github.com/open-switch/opx-docs/wiki/Access-control-lists-(ACLs))
  - [Quality of service (QoS)](https://github.com/open-switch/opx-docs/wiki/Quality-of-service-(QoS))
- [FRRouting](https://github.com/open-switch/opx-docs/wiki/FRRouting)
  - [[FRRouting testing]]
- [[Containers]]
- [RADIUS](https://github.com/open-switch/opx-docs/wiki/RADIUS)
- [TACACS+](https://github.com/open-switch/opx-docs/wiki/TACACS)
- [Zero-touch provisioning (ZTP)](https://github.com/open-switch/opx-docs/wiki/Zero-touch-provisioning)
- [OPX porting guide](https://github.com/open-switch/opx-docs/wiki/OPX-porting-guide)

### Develop
- [Architecture](https://github.com/open-switch/opx-docs/wiki/Architecture)
  - [Network adaptation service (NAS)](https://github.com/open-switch/opx-docs/wiki/Network-adaptation-service)
  - [System device interface (SDI)](https://github.com/open-switch/opx-docs/wiki/System-device-interface)
  - [Run-time](https://github.com/open-switch/opx-docs/wiki/Run-time)
- [Application programming](https://github.com/open-switch/opx-docs/wiki/Application-programming)
  - [YANG object modeling](https://github.com/open-switch/opx-docs/wiki/YANG-object-modeling)
  - [YANG model reference](https://github.com/open-switch/opx-docs/wiki/YANG-model-reference)
  - [C header generated from YANG model](https://github.com/open-switch/opx-docs/wiki/C-header-generated-from-YANG-model)
  - [Programming examples](https://github.com/open-switch/opx-docs/wiki/Programming-examples)
  - [CPS application templates](https://github.com/open-switch/opx-docs/wiki/CPS-application-templates)

### Administer
- [[System utility commands]]
  - opx-alm-service
  - opx-chassis-beacon
  - opx-config-fanout
  - opx-config-switch
  - opx-config-vrf
  - opx-ethtool
  - opx-interface-beacon
  - opx_logging_cli
  - opx-show-alms
  - opx-show-env
  - opx-show-packages
  - opx-show-stats
  - opx-show-system-status
  - opx-show-transceivers
  - opx-show-version
  - opx-switch-log
  - opx-switch-profile
- [[Default XML configuration files]]
- [[Operations]]
- [[Monitoring]]
- [[Boot different ONIE mode]]
- [[Puppet open source]]

### Troubleshoot
- Debug port interfaces
- Layer 2 troubleshooting
- Layer 3 troubleshooting
- Log management
- Password recovery
- Port statistics

### Contribute
- [To OpenSwitch OPX](https://github.com/open-switch/opx-docs/wiki/Contribute-to-OpenSwitch-OPX)
- [To documentation](https://github.com/open-switch/opx-docs/wiki/Documentation-guide)
- [To OpenSwitch](http://governance.openswitch.net/governance/contributor-onboarding.html#contributing)
- [To report bugs](https://github.com/open-switch/opx-docs/wiki/Report-bugs)

### DevOps
- [Ansible](https://github.com/open-switch/opx-docs/wiki/ansible)
  - [ansible-role-opx-acl](https://github.com/open-switch/opx-docs/wiki/ansible-role-opx-acl)
  - [ansible-role-opx-mac](https://github.com/open-switch/opx-docs/wiki/ansible-role-opx-mac)
  - [ansible-role-opx-qos](https://github.com/open-switch/opx-docs/wiki/ansible-role-opx-qos)
  - [ansible-role-opx-system](https://github.com/open-switch/opx-docs/wiki/sample-opx-linux-role)
- [Chef](https://github.com/open-switch/opx-docs/wiki/chef)
  - [Sample BGP quagga cookbook](https://github.com/open-switch/chef-opx-examples/tree/master/cookbooks/bgp-quagga)
  - [Sample interface cookbook](https://github.com/open-switch/chef-opx-examples/tree/master/cookbooks/interface)
  - [Sample LLDP cookbook](https://github.com/open-switch/chef-opx-examples/tree/master/cookbooks/lldp)
  - [Sample port mirroring cookbook](https://github.com/open-switch/chef-opx-examples/tree/master/cookbooks/port-mirroring)
  - [Sample route cookbook](https://github.com/open-switch/chef-opx-examples/tree/master/cookbooks/route)
- [Puppet](https://github.com/open-switch/opx-docs/wiki/puppet)
  - [Sample BGP quagga module](https://github.com/open-switch/puppet-opx-examples/tree/master/modules/bgp_quagga)
  - [Sample interface module](https://github.com/open-switch/puppet-opx-examples/tree/master/modules/interface)
  - [Sample LLDP module](https://github.com/open-switch/puppet-opx-examples/tree/master/modules/lldp)
  - [Sample OPX module](https://github.com/open-switch/puppet-opx-examples/tree/master/modules/opx)
  - [Sample port mirroring module](https://github.com/open-switch/puppet-opx-examples/tree/master/modules/port_mirroring)
  - [Sample route module](https://github.com/open-switch/puppet-opx-examples/tree/master/modules/route)
- [Salt](https://github.com/open-switch/opx-docs/wiki/salt)
  - [Sample BGP quagga state](https://github.com/open-switch/salt-opx-examples/tree/master/bgp-quagga)
  - [Sample CLOS fabric state](https://github.com/open-switch/salt-opx-examples/tree/master/clos-fabric)
  - [Sample interface state](https://github.com/open-switch/salt-opx-examples/tree/master/interface)
  - [Sample LLDP state](https://github.com/open-switch/salt-opx-examples/tree/master/lldp)
  - [Sample port mirroring state](https://github.com/open-switch/salt-opx-examples/tree/master/port-mirroring)
  - [Sample route state](https://github.com/open-switch/salt-opx-examples/tree/master/route)

### OPX ecosystem
- Broadview (under development)
- Apstra (under development)

### Resources
- Join [Rocket.Chat conversation](https://chat.openswitch.net)
- Join [mailing list](mailto:ops-dev@lists.openswitch.net)
- Read [OpenSwitch OPX Installation Guide for Release 3.0.0](http://archive.openswitch.net/docs/3.0.0/openswitch_opx_300_install_guide.pdf) and [OpenSwitch OPX 3.0.0 Release Notes](http://archive.openswitch.net/docs/3.0.0/openswitch_opx_300_rel_notes.pdf)
- View [OpenSwitch OPX Configuration, Administration, and Developer Guides for Release 3.0.0](http://archive.openswitch.net/)

### Videos
- [Keynote: Open Networking 2.0 - Raising the Game for the Networking Industry](https://youtu.be/Eozh9dErmxc), ONS 2018
- [CTO Advisor: Interview with Inocybe at Open Networking Summit 2018](https://youtu.be/tfGVd7sE94g), OCP Summit 2018
- [Keynote: What a Year for Networking, Where Do We Go Next?](https://youtu.be/eY2cHHMzOZw), ONS 2018
- [Open Networking 2.0 - Disaggregated Software video](https://youtu.be/FZJaS0cLlVc), OCP Summit 2018
- [What is Composable Networking?](https://youtu.be/F6Gkn3_yf0g), Mobile World Congress 2018 Barcelona