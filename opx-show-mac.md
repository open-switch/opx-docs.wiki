NAME
====

opx-show-mac - Display FDB configuration (single entry)

SYNOPSIS
========

**opx-show-mac** \[ **-h** \] \[ **\--help** \] \[ **\--mac** MAC \] \[
**\--vlan** VLAN \]

DESCRIPTION
===========

This command prints the current configuration of single FBD entry if MAC
and VLAN are passed

OPTIONS
=======

-h, \--help

:   Print help text.

\--mac

:   Specify the MAC address in : format (e.g. 00:11:22:33:44:55).

\--vlan

:   Specify the VLAN id.

OUTPUT
======

MAC Addr

:   Displays the MAC address.

VLAN

:   Displays the VLAN id.

IF-Index

:   Displays the kernel ifindex of the port.

Port

:   Displays the front panel Ethernet interface

Actions

:   Displays the actions (forward/drop/trap/log) for this FDB entry.

Static

:   Displays whether the entry is static (True/False).

EXIT STATUS
===========

0 if OK, 1 if minor problems (e.g., syntax error, wrong perameters
passed), 2 if serious trouble (e.g., the CPS commit fails).

EXAMPLE
=======

    $opx-show-mac --mac 00:00:12:34:56:87 --vlan 200
    MAC Addr          | VLAN | IF-Index | Port       | Actions | Static
    -------------------------------------------------------------------
    00:00:12:34:56:87 | 200  | 26       | e101-014-0 | Forward | True

LIMITATION
==========

Only single entry can be displayed when both MAC and VLAN are provided.

REPORTING BUGS
==============

To report any OPX software bugs, please refer to
https://github.com/open-switch/opx-docs/wiki/Report-bugs.

SEE ALSO
========

opx-config-mac(1)