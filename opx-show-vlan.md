NAME
====

opx-show-vlan - Display VLAN configuration

SYNOPSIS
========

**opx-show-vlan** \[ **-h** \] \[ **\--help** \] \[ **\--id** ID \] \[
**\--name** NAME \] \[ **\--ifindex** IFINDEX \] \[ **\--type** TYPE \]
\[ **\--summary** \]

DESCRIPTION
===========

This command prints the current configuration of a VLAN.

OPTIONS
=======

-h, \--help

:   Print help text.

\--id ID

:   Print the configuration information of the VLAN having the given ID.

\--name NAME

:   Print the configuration information of the VLAN having the given
    name.

\--ifindex IFINDEX

:   Print the configuration information of the VLAN having the given
    ifindex.

\--type TYPE

:   Print the configuration information of the VLAN(s) having the given
    type (data or management).

\--summary

:   Print a summary table, with each VLAN on a single line.

OUTPUT
======

VLAN ID

:   Displays the ID assigned to the VLAN.

Name

:   Displays the name assigned to the VLAN.

Interface Index

:   Displays the ifindex assigned to the VLAN.

Physical Address

:   Displays the Ethernet MAC address assigned to the VLAN.

Tagged Ports

:   Displays the list of tagged member ports of the VLAN. A tagged port
    accepts traffic for all the VLANs. It is also referred as a trunk
    port.

Untagged Ports

:   Displays the list of untagged member ports of the VLAN. An untagged
    port accepts traffic for the associated VLAN only. It is also
    referred as an access port.

Learning Mode

:   Displays the MAC learning mode configured on the VLAN.

MTU

:   Displays the current maximum transmission unit (MTU) of the vlan.

Type

:   Displays the type(data or management) of the VLAN.

EXIT STATUS
===========

If there is a syntax error in the given arguments, the exit status shall
be 2.\
If there is any other error, the exit status shall be 1.\
Otherwise, the exit status is 0.

EXAMPLE
=======
```
    $ ./opx-show-vlan --name br105
    br105
            VLAN ID:          105
            Name:             br105
            Interface index:  60
            Physical address: None
            Tagged ports:     e101-009-0
            Untagged ports:   None
            Type:             data
            Learning mode:    UNKNOWN
            MTU:              None

    $ ./opx-show-vlan --summary
    ID  | Name  | Type | Tagged ports | Untagged ports
    --------------------------------------------------
    101 | br101 | data | None         | None
    105 | br105 | data | e101-009-0   | None
```
REPORTING BUGS
==============

To report any OPX software bugs, please refer to
https://github.com/open-switch/opx-docs/wiki/Report-bugs.


SEE ALSO
========

opx-config-vlan(1)