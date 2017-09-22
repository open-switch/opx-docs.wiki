The network adaptation service (NAS) handles the networking functionality. The NAS daemon listens to netlink events for Layer 2 and Layer 3 configurations, and programs the NPU. You have two available methods for network configuration — using the CPS object library APIs or Linux commands (Linux native APIs).

## Using CPS APIs
- [Access control lists](https://github.com/open-switch/opx-docs/wiki/Access-control-lists-(ACLs)) — Physical port (NPU)
- [Quality of service](https://github.com/open-switch/opx-docs/wiki/Quality-of-service-(QoS)) — 802.1p, DSCP, WRED, CoPP

## Using Linux commands (Linux native APIs)
- [Interfaces](https://github.com/open-switch/opx-docs/wiki/Interfaces) — Physical, link aggregation, virtual local area network (VLAN), fanout (4x10G) using scripts
- [Layer 2 bridging](https://github.com/open-switch/opx-docs/wiki/Layer-2) — Link layer discovery protocol (LLDP), spanning-tree protocol (STP), VLAN
- [Layer 3 routing](https://github.com/open-switch/opx-docs/wiki/Layer-3) — Equal cost multi-path (ECMP), IPv4, IPv6, unicast

## Unavailable features using Linux commands
- Fanout interface configuration
- Layer 2 MAC address table configuration
- QoS and ACL configuration
- Port monitoring, sFlow configuration, and port and VLAN statistics (see [Monitoring](https://github.com/open-switch/opx-docs/wiki/Monitoring) for OPX Base monitoring commands)