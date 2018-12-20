### NAME

`opx-config-mirror` — Configure Mirroring feature

### SYNOPSIS

```
opx-configure-mirror [-h,--help]
[--src_intf <SRC_INTF>] 
[--dest_intf <DEST_INTF>] 
[--direction (ingress | egress | ingress_egress)] 
[--id <ID>] 
[--vlan <VLAN>] 
[--type (span | rspan)]
```

### DESCRIPTION

This command creates and configures various attributes of a mirroring
session.

### OPTIONS

```
-h,--help

:   Print help text.

--src_intf

:   Specify the port name (such as front panel Ethernet interface) as the
    source interface for this mirroring session.

--dest_intf

:   Specify the port name (such as front panel Ethernet interface) as the
    destination interface for this mirroring session.

--direction (ingress | egress | ingress_egress)

:   Configure the direction for the mirroring session.

--id

:   Specify the session ID for updating a mirroring session.

\--vlan

:   Specify the VLAN for RSPAN session. This VLAN has special properties
    and cannot be assigned to any access ports. It works by mirroring
    the traffic from the source ports of an RSPAN session onto a VLAN
    that is dedicated for the RSPAN session. This VLAN is then trunked
    to other switches, allowing the RSPAN session traffic to be
    transported across multiple switches

--type ( span | rspan )

:   Configure the Mirroring session type.
```

### EXIT STATUS

0 if OK, 1 if minor problems (syntax error, wrong perameters passed)\ 
2 if serious trouble (the CPS commit fails)

### EXAMPLE

```
$ opx-config-mirror create --src_intf e101-012-0 --dest_intf e101-013-0 --direction ingress --type span
$ opx-config-mirror set --id 4  --dest_intf e101-014-0 --direction ingress_egress --src_intf e101-012-0
$ opx-config-mirror create --src_intf e101-009-0 --dest_intf e101-010-0 --direction ingress --vlan 700 --type rspan
```

### REPORTING BUGS

To report any OPX software bugs, see [Report bugs](https://github.com/open-switch/opx-docs/wiki/Report-bugs).

### SEE ALSO

[opx-show-mirror](https://github.com/open-switch/opx-docs/wiki/opx-show-mirror)