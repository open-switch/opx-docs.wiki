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

    $ opx-ethtool

### Enable logging

    $ opx_logging_cli

### View current alarms

    $ opx-show-alms

### View environmental system components information

    $ ops-show-env

### View detailed OPX package information

    $ opx-show-packages

### View detailed statistics of a physical port

    $ opx-show-stats

### View system status information

    $ opx-show-system-status

### View temperature and signal strength

    $ opx-show-transceivers

### View software version information

    $ opx-show-version

### Enable SAI-specific logs

    $ opx-switch-log