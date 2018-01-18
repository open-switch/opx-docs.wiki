The following features are included in release 2.1.0. New feature contributions will be aligned to the roadmap or included in future releases.

## Release 2.1.0
- Dell EMC Networking support: S3048-ON, S4048-ON/S4048T-ON, S6000-ON/S6010-ON
- CPS API network configuration:
  - Interfaces — PHY, VLAN, LAG, fanout
  - Layer 2 bridging — LLDP, MAC, STP, VLAN
  - Layer 3 routing — ECMP, IPv4, IPv6, unicast
  - ACLs — NPU
  - QoS — 802.1p, DSCP, WRED, CoPP
  - Monitoring — sFlow, port, VLAN stats
- YANG object modeling support
- Client and server application support for object events
- System and port LED support
- Beacon LED support
- Digital optics monitoring including system alarms with thresholds
- Quagga support
- Hardware and software virtualization support
- Bare metal switch provisioning using DHCP
- Vendor-specific ASIC support

## Release 2.2.0
- Added support for Dell EMC Networking Z9100-ON, S4148F-ON, S4128T-ON, S4148FE-ON, and S4148T-ON switches
- Switch port profiles or the S4148F-ON, S4148FE-ON, and S4148T-ON switches — determines the set of front-panel ports to be enabled and the supported breakout modes on those enabled ports. Change the port profile on a switch to customize uplink and the availability of front-panel data ports. 
- IGMP snooping — Internet group management protocol (IGMP) snooping uses information in IGMP packets to generate a forwarding table that associates ports with multicast groups. Incoming multicast frames are then forwarded only to interested receivers. To optimize bandwidth use, multicast packets are addressed with multicast MAC addresses that represent a group of devices instead of one unique device.
- IPv6 enhancements:
  - Enable the generation of error messages for IPv6 packets with unreachable destinations
  - Enable IPv6 duplicate address discovery (DAD) to determine if an autoconfigured IPv6 link-local address is unique before assigning it to an interface
  - Enable processing hop-by-hop options in IPv6 packet headers
- Management virtual routing and forwarding (VRF) — to segregate management protocol instances from the data plane, assign a front-panel port to the management VRF and configure the port to act as a host interface.