Using a breakout cable, you can split a 40GbE physical port into four (quad) 10GbE SFP+ ports, or a 100GbE port into four 25GbE SFP28 ports (if supported by the NPU). Each fanned-out port is represented by a Linux interface with a fanout field in the interface name that identifies the fanned-out port.

> **The fanout configuration can be saved persistently over reboots if you edit the `/etc/opx/startup/config-interfaces` file on the target.**

For instance, you can fanout a 40GbE port, then return the physical port to 40G operation.

    opx-config-fanout portID <mode> <interface_speed>

#### Fanout e101-005-0 port

```
$ opx-config-fanout e101-001-0 4x1 10g
Deleting.. e101-001-0
Completed...
Creating interface e101-001-1
Creating interface e101-001-2
Creating interface e101-001-3
Creating interface e101-001-4
Successfully created interfaces...
```

#### Unconfigure fanout e101-005-0 port

```
# opx-config-fanout e101-001-0 1x1 40g
Deleting.. e101-001-1
Deleting.. e101-001-1
Deleting.. e101-001-1
Deleting.. e101-001-2
Deleting.. e101-001-1
Deleting.. e101-001-3
Deleting.. e101-001-3
Deleting.. e101-001-4
Completed...
```

#### Persistence

To persist fanout settings across reboots, refer to the self-documented `/etc/opx/startup/config-interfaces` file on the target. A copy can also be found in the `opx-platform-config` repository [here](https://github.com/open-switch/opx-platform-config/blob/master/common/etc/opx/startup/config-interfaces).

