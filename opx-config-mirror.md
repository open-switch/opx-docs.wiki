NAME
====

opx-config-mirror - Configure Mirroring feature

SYNOPSIS
========

**opx-configure-mirror** \[ **-h** \] \[ **\--help** \] \[
**\--src\_intf** SRC\_INTF \] \[ **\--dest\_intf** DEST\_INTF \] \[
**\--direction** ( **ingress** \| **egress** **ingress\_egress** ) \] \[
**\--id** ID \] \[ **\--vlan** VLAN \] \[ **\--type** ( **span** \|
**rspan** ) \]

DESCRIPTION
===========

This command creates and configures various attributes of a mirroring
session.

OPTIONS
=======

-h, \--help

:   Print help text.

\--src\_intf

:   Specify the port name (i.e. front panel Ethernet interface) as the
    source interface for this mirroring session.

\--dest\_intf

:   Specify the port name (i.e. front panel Ethernet interface) as the
    destination interface for this mirroring session.

\--direction ( ingress \| egress \| ingress\_egress )

:   Configure the direction for the mirroring session.

\--id

:   Specify the session id for updating a mirroring session.

\--vlan

:   Specify the VLAN for RSPAN session. This VLAN has special properties
    and can\'t be assigned to any access ports. It works by mirroring
    the trafic from the source ports of an RSPAN session onto a VLAN
    that is dedicated for the RSPAN session. This VLAN is then trunked
    to other switches, allowing the RSPAN session traffic to be
    transported across multiple switches

\--type ( span \| rspan )

:   Configure the Mirroring session type.

EXIT STATUS
===========

0 if OK, 1 if minor problems (e.g., syntax error, wrong perameters
passed), 2 if serious trouble (e.g., the CPS commit fails).

EXAMPLE
=======

    $ opx-config-mirror create --src_intf e101-012-0 --dest_intf e101-013-0 --direction ingress --type span
    $ opx-config-mirror set --id 4  --dest_intf e101-014-0 --direction ingress_egress --src_intf e101-012-0
    $ opx-config-mirror create --src_intf e101-009-0 --dest_intf e101-010-0 --direction ingress --vlan 700 --type rspan

REPORTING BUGS
==============

To report any OPX software bugs, please refer to
https://github.com/open-switch/opx-docs/wiki/Report-bugs.

SEE ALSO
========

opx-show-mirror(1)