# Sample Linux role for OpenSwitch OPX

This sample role facilitates the configuration of various networking features supported using Linux commands in OPX. This role currently supports lldp, ipv4/v6 unicast routing, arp and neighbor table updates, STP, and ECMP configurations.

The opx-system role requires an SSH connection for connectivity to an OPX device. You can use any of the built-in Dell EMC Networking OS connection variables.

## Installation

```
ansible-galaxy install open-switch.ansible-role-opx-system
```

## Role Variables

- Role is abstracted using the *ansible_net_os_name* variable that needs the value "openswitch"
- Any role variable with a corresponding state variable set to absent negates the configuration of that variable
- Setting an empty value for any variable negates the corresponding configuration
- Variables and values are case-sensitive

| Key        | Type                      | Description                                             | 
|--|--|--|--|
| `opx_lldp` | dictionary        | Configures LLDP parameters (see `opx_lldp.*`)         |
| `opx_lldp.tx-interval` | integer         | Configures the LLDP transmit-delay         |
| `opx_lldp.tx-hold` | integer         | Configures the LLDP transmit-hold         |
| `opx_lldp.fast-start-enable` | string: present,absent | Enables/disables the LLDP fast-start mechanism (default=present) |
| `opx_lldp.fast-start-tx-interval` | integer         | Configures the LLDP fast-transmit delay         |
| `opx_route_v4` | list         | Configures add/delete parameters for static entries to the IPv4 routing table (see `opx_route_v4.*`)    |
| `opx_route_v4.ip_and_mask` | string (required)        | Configures the IPv4 address for route operation (192.168.11.1/24 format)    |
| `opx_route_v4.interface` | string       | Configures the interface name to be used for route add operation; if value is unspecified, the *nexthop_ip* must be provided for adding a route   |
| `opx_route_v4.nexthop_ip` | list (of IPs)         | Configures a list of IP addresses of the next router in the routing path (192.168.11.3 format); more than one IP address in the list is used to configure ECMP (multiple paths) with same weightage using the `ip route add` command    |
| `opx_route_v4.state` | string: present,absent | Specifies whether to add or remove an entry; if unspecified, the value is set to *present* by default  |
| `opx_route_v6` | list        | Configures add/delete parameters for static entries to the IPv6 routing table (see`opx_route_v6.*`)   |
| `opx_route_v6.ipv6_and_mask`| string (required)        | Configures an IPv6 address for route operation (2001:4898:5808:ffa2::1/126 format)   |
| `opx_route_v6.interface` | string         | Specifies the interface name to be used for route add operation    |
| `opx_route_v6.state` | string: present,absent | Specifies whether to add or remove an entry; if unspecified, the value is set to *present* by default  |
| `opx_arp` | list       | Configures add/delete parameters for static entries to the ARP table (see `opx_arp.*`)    |
| `opx_arp.ipv4_address` | string (required)        | Configures an IPv4 address     |
| `opx_arp.mac_address` | string        | Configures a MAC address   |
| `opx_arp.state` | string: present,absent | Specifies whether to add or remove an entry; if unspecified, the value is set to *present* by default  |
| `opx_neigh` | list         | Configures add/delete parameters for static entries to the neighbor table (see `neigh_config.*`)    |
| `opx_neigh.ipv6_address`| string (required)       | Configures an IPv6 address    |
| `opx_neigh.interface` | string (required)        | Configures an interface name of the IPv6 address provided    |
| `opx_neigh.mac_address` | string        | Configures a MAC address   |
| `opx_neigh.state` | string: present,absent | Specifies whether to add or remove an entry; if unspecified, the value is set to *present* by default  |
| `opx_stp` | list         | Configures STP on/off on the specified bridge names (see `opx_stp.*`) |
| `opx_stp.bridge` | string (required)       | Specifies the bridge name    |
| `opx_stp.state` | string: present,absent | Enables/disables STP on a bridge; if unspecified, the value is set to *present* by default |

```
Note: Asterisk (*) denotes the default value if none is specified. 
```

Connection Variables
--------------------

Ansible Dell EMC Networking roles require the following connection information to establish 
communication with the nodes in your inventory. This information can exist in
the Ansible group_vars or host_vars directories, or in the playbook itself.



|         Key | Required | Choices    | Description                              |
| ----------: | -------- | ---------- | ---------------------------------------- |
|        host | yes      |            | Hostname or address for connecting to the remote device over the specified ``transport``. The value of this key is the destination address for the transport. |
|        port | no       |            | Port used to build the connection to the remote device. If the value of this key does not specify the value, the value defaults to 22. |
|    username | no       |            | Configures the username that authenticates the connection to the remote device. The value of this key authenticates the CLI login. If this key does not specify a value, the value of environment variable ANSIBLE_NET_USERNAME is used instead. |
|    password | no       |            | Specifies the password that authenticates the connection to the remote device. If this key does not specify the value, the value of environment variable ANSIBLE_NET_PASSWORD is used instead. |
|   authorize | no       | yes, no*   | Instructs the module to enter privileged mode on the remote device before sending any commands. If this key does not specify the value, the value of environment variable ANSIBLE_NET_AUTHORIZE is used instead. If not specified, the device attempts to execute all commands in non-privileged mode.|
|   auth_pass | no       |            | Specifies the password to use if required to enter privileged mode on the remote device. If ``authorize`` is set to no, then this key is not applicable. If this key does not specify the value, the value of environment variable ANSIBLE_NET_AUTH_PASS is used instead. |


```
Note: Asterisk (*) denotes the default value if none is specified.
```

Dependencies
------------

The ansible-role-opx-system role is built on modules included in the core Ansible code.
These modules were added in Ansible version 2.4.0.

Example Playbook
----------------

The following example uses the open-switch.ansible-role-opx-system role to setup lldp, IPv4/IPv6 static routes, ARP and Neighbor table static entries, ecmp and stp.
The example creates a ``hosts`` file with the switch details and corresponding variables. The hosts file should define the variable `` ansible_net_os_name `` with ``openswitch``. 
It writes a simple playbook that only references the ansible-role-opx-system role. 
By including the role, you automatically get access to all of the tasks to configure linux features. 


Sample ``hosts`` file:
 
    leaf1 ansible_host= <ip_address> ansible_net_os_name="openswitch" ansible_ssh_user=<login> ansible_ssh_pass=<pwd> 
    
Sample ``host_vars/leaf1``:

    opx_lldp:
        tx-interval: 30
        tx-hold: 2
        fast-start-enable: true
        fast-start-tx-interval: 2
    opx_route_v4:
        - ip_and_mask: 10.18.0.0/24
          interface: e101-001-0
          nexthop_ip:
            - 10.16.1.3
            - 10.17.1.3
        - ip_and_mask: 10.18.0.0/24
          interface: e101-001-0
          state: absent
    opx_route_v6:
        - ipv6_and_mask: 0::0/0
          interface: eth0
        - ipv6_and_mask: 0::0/0
          state: absent
    opx_arp:
        - ipv4_address: 10.16.204.2
          mac_address: 00:0c:29:c0:94:bb
        - ipv4_address: 10.16.204.2
          state: absent
    opx_neigh:
        - ipv6_address: fec0::3
          mac_address: 02:01:02:03:04:03
          interface: eth0
        - ipv6_address: fec0::3
          interface: eth0
          state: absent
    opx_stp:
        - bridge: br100
        - bridge: br100
          state: absent
 
Simple playbook to setup system, ``leaf.yaml``:

    - hosts: leaf1
      roles:
         - { role: open-switch.ansible-role-opx-system, when: ansible_net_os_name is defined and ansible_net_os_name == "openswitch" }


Then run with:

    ansible-playbook -i hosts leaf.yaml
