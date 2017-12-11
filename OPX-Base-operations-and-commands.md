This information describes the standard Linux Debian distribution operation and commands for the OPX Base package.

## Log into switch
The default _admin_ username is part of the Linux `sudo` group for executing privilege commands. The default password is _admin_ but you must change the password the first-time you log into the device. Before continuing, verify you have connected to the serial console on the device.

## Mangement interface
The Management port name is **eth0**, and the Management interface is configured to automatically obtain its IP address using DHCP by default. You can change the behavior by modify the `/etc/network/interfaces` file with the following parameters:

    auto eth0
    iface eth0
    inet static address 10.11.133.40
    netmask 255.255.0.0
    gateway 10.11.133.254

After modifying the interfaces file, restart the networking service:

    $ service networking restart

## Manage system services
Use the `service <servicename> status` command to check the status of the service. The command output indicates if the service is up and running or inactive. You can also use the `systemctl` command to check the service status.

    $ service snmpd status
      snmpd.service - LSB: SNMP agents
      Loaded: loaded (/etc/init.d/snmpd)
      Active: active (running) since Wed 2016-02-17 02:16:06 UTC; 2h 39min ago
      CGroup: /system.slice/snmpd.service
              └─930 /usr/sbin/snmpd -Lsd -Lf /dev/null -u snmp -g snmp -I -smux ...  

### Stop service

    $ service snmpd stop
    $ service snmpd status
      snmpd.service - LSB: SNMP agents
      Loaded: loaded (/etc/init.d/snmpd)
      Active: inactive (dead) since Wed 2016-02-17 05:00:27 UTC; 3s ago
      Process: 3370 ExecStop=/etc/init.d/snmpd stop (code=exited, status=0/SUCCESS)

### Start service

    $ service snmpd start
    $ service snmpd status
      snmpd.service - LSB: SNMP agents
      Loaded: loaded (/etc/init.d/snmpd)
      Active: active (running) since Wed 2016-02-17 05:00:39 UTC; 1s ago
      Process: 3370 ExecStop=/etc/init.d/snmpd stop (code=exited, status=0/SUCCESS)
      Process: 3395 ExecStart=/etc/init.d/snmpd start (code=exited, status=0/SUCCESS)
      CGroup: /system.slice/snmpd.service
              └─3399 /usr/sbin/snmpd -Lsd -Lf /dev/null -u snmp -g snmp -I -smux...

### Restart service

    $ service snmpd restart
    $ service snmpd status
      snmpd.service - LSB: SNMP agents
      Loaded: loaded (/etc/init.d/snmpd)
      Active: active (running) since Wed 2016-02-17 05:00:46 UTC; 1s ago
      Process: 3407 ExecStop=/etc/init.d/snmpd stop (code=exited, status=0/SUCCESS)
      Process: 3412 ExecStart=/etc/init.d/snmpd start (code=exited, status=0/SUCCESS)
      CGroup: /system.slice/snmpd.service
              └─3416 /usr/sbin/snmpd -Lsd -Lf /dev/null -u snmp -g snmp -I -smux..

## OPX Base utility commands

> **Note**: Use `source etc/opx/opx-environment.sh` in advance before using any of these commands.

### Fan-out native 40G ports to 4x10G interfaces

Using a breakout cable, you can split a 40GbE physical port into four (quad) 10GbE SFP+ ports (if supported by the NPU). Each 4x10G port is represented by a Linux interface with a fan-out field in the interface name that identifies the 4x10G port.

Use the `opx-config-fanout` command to configure fan-out interfaces. This command allows you to fan-out a 40GbE port or disable the fanned-out 4x10G configuration and return the physical port to 40G operation. 

Use true to enable 4x10G fan-out on a 40GbE port; use false to disable 4x10G fan-out on a 40GbE port.

    opx-config-fanout portID [true | false]

#### Example

    $ opx-config-fanout e101-005-0 true
    Key: 1.20.1310766.1310754.1310755.1310756.1310757.
    base-port/physical/unit-id = 0
    base-port/physical/phy-media = 1
    base-port/physical/front-panel-number = 0
    base-port/physical/loopback = 0
    base-port/physical/hardware-port-id = 45
    base-port/physical/npu-id = 0
    base-port/physical/fanout-mode = 4
    base-port/physical/breakout-capabilities  =  4,2
    base-port/physical/port-id = 45
    base-port/physical/slot-id = 0
    Deleting.. e101-005-0
    Completed...

    Creating interface e101-005-1
    Creating interface e101-005-2
    Creating interface e101-005-3
    Creating interface e101-005-4
    Successfully created interfaces...

### Toggle interface port LED

    $ opx-chassis-beacon

### Set and get values for different switching entities

    $ opx-config-switch

### View interface statistics and transceiver information

You can display statistics and media information from a Linux interface which maps to a physical port. The output is a subset of the `opx-show-stats` output for the same physical port interface. 

    opx-ethtool [-v | -e | -s | -S]



### Enable logging

    $ opx_logging_cli

### View current alarms

    $ opx-show-alms

### View environmental system components information

    $ ops-show-env

### View detailed OPX package information

    $ opx-show-packages

### View detailed statistics of a physical port

You can display port statistics for all or a specified Linux interface which maps to physical ports. Enter a filter_list value to display specified statistics. 

    opx-show-stats if_stat [iface_name] {filter_list}

You can display statistics from all or a specified VLAN. Enter a filter_list value to display specified statistics.

    opx-show-stats vlan_stat [vlan_ifname] {filter_list}

You can delete or clear port statistics for all or a specified Linux interface — command does not support deleting VLAN statistics.

    opx-show-stats clear [iface_name]

#### View e101-001-0 port stats

    $ opx-show-stats if_stat e101-001-0
    Key:
    base-stats/interface/ip/in-discards = 0
    base-stats/interface/ether-octets = 13442942147
    base-stats/interface/ether-out/pkts-64-octets = 0
    base-stats/interface/ether-collisions = 0
    base-stats/interface/ether-in/pkts-4096-to-9216-octets = 0
    base-stats/interface/ether-in/pkts-1024-to-1518-octets = 0
    base-stats/interface/ipv6-out-mcast-pkts = 0
    base-stats/interface/if/in-octets = 0
    base-stats/interface/ether-jabbers = 0
    base-stats/interface/if-out-multicast-pkts = 36295
    base-stats/interface/ether-out/pkts-256-to-511-octets = 0
    base-stats/interface/if-out-errors = 0
    base-stats/interface/ether-rx-no-errors = 0
    base-stats/interface/ether/pkts-512-to-1023-octets = 0
    base-stats/interface/ether/pkts-64-octets = 0
    base-stats/interface/ether/pkts-1024-to-1518-octets = 13125220
    base-stats/interface/ipv6/out-discards = 0
    base-stats/interface/if/out-octets = 13442942147
    base-stats/interface/ether-in/pkts-256-to-511-octets = 0
    base-stats/interface/if/out-ucast-pkts = 13125220
    base-stats/interface/ether-fragments = 0
    base-stats/interface/ether-crc-align-errors = 0
    base-stats/interface/ipv6-in-mcast-pkts = 0
    base-stats/interface/ether-out/pkts-65-to-127-octets = 34014
    base-stats/interface/if-out-broadcast-pkts = 0
    base-stats/interface/ether-drop-events = 0
    base-stats/interface/if/in-ucast-pkts = 0
    base-stats/interface/ether-out/pkts-128-to-255-octets = 2281
    base-stats/interface/ether-in/pkts-2048-to-4095-octets = 0
    base-stats/interface/ether-tx-oversize-pkts = 0
    base-stats/interface/ether/pkts-256-to-511-octets = 0
    base-stats/interface/ether-multicast-pkts = 36295
    base-stats/interface/ether-out/pkts-4096-to-9216-octets = 0
    base-stats/interface/ether/pkts-128-to-255-octets = 2281
    base-stats/interface/ether-in/pkts-128-to-255-octets = 0
    base-stats/interface/time-stamp = 1455586392
    base-stats/interface/ip-in-receives = 0
    base-stats/interface/ether-rx-oversize-pkts = 0
    base-stats/interface/ether-oversize-pkts = 0
    base-stats/interface/ether-out/pkts-1024-to-1518-octets = 13125220
    base-stats/interface/if-in-errors = 0
    base-stats/interface/ether-out/pkts-512-to-1023-octets = 0
    base-stats/interface/if/in-non-ucast-pkts = 0
    base-stats/interface/ether-in/pkts-65-to-127-octets = 0
    base-stats/interface/ether/pkts-65-to-127-octets = 34014
    base-stats/interface/if/in-discards = 0
    base-stats/interface/ipv6-in-receives = 0
    base-stats/interface/if/out-non-ucast-pkts = 36295
    base-stats/interface/ipv6/in-discards = 0
    base-stats/interface/ether-tx-no-errors = 13161515
    base-stats/interface/ether-broadcast-pkts = 0
    base-stats/interface/if-in-broadcast-pkts = 0
    base-stats/interface/if/out-discards = 0
    base-stats/interface/ether-out/pkts-1519-to-2047-octets = 0
    base-stats/interface/ether-out/pkts-2048-to-4095-octets = 0
    base-stats/interface/ether-pkts = 13161515
    base-stats/interface/ether-in/pkts-1519-to-2047-octets = 0
    base-stats/interface/ether/pkts-4096-to-9216-octets = 0
    base-stats/interface/ether-undersize-pkts = 0
    base-stats/interface/if-in-unknown-protos = 0
    base-stats/interface/if-out-qlen = 0
    base-stats/interface/if-in-multicast-pkts = 0
    base-stats/interface/ether-in/pkts-64-octets = 0
    base-stats/interface/ether-in/pkts-512-to-1023-octets = 0 

#### View VLAN stats

    $ opx-show-stats vlan_stat br1
    Key:
    base-stats/vlan/time-stamp:  1455586573
    base-stats/vlan/in-octets:  16381983058
    base-stats/vlan/in-pkts:  16101053
    base-stats/vlan/out-octets:  55146334258
    base-stats/vlan/out-pkts:  67419926 

#### Clear port stats

    $ opx-show-stats clear e101-001-0
    Success 

### View system status information

    $ opx-show-system-status

### View temperature and signal strength

    $ opx-show-transceivers

### View software version information

    $ opx-show-version

### Enable SAI-specific logs

    $ opx-switch-log