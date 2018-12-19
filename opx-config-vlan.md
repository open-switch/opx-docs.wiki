NAME
====

opx-config-vlan - Configure VLAN

SYNOPSIS
========

**opx-config-vlan** \[ **-h** \] \[ **\--help** \] \[ **\--id** ID \] \[
**\--type** (**data** \| **mgmt**) \] \[ **\--ports** port-list \] \[
**\--taggedports** port-list \] **\<commands\>**

DESCRIPTION
===========

This command creates and deletes a VLAN. It also sets various attributes
of a VLAN.

OPTIONS
=======

-h, \--help

:   Print help text.

\--id ID

:   A numeric and unique ID of the VLAN.

\--type (data \| mgmt)

:   Type of the VLAN. It could be a data or a management VLAN.

    data - VLAN that carries data traffic.
    mgmt - VLAN that carries switch management traffic.

<!-- -->

\--ports *port-list*

:   Specify a list of front panel Ethernet ports to configure as
    untagged ports. An untagged port accepts traffic for the associated
    VLAN only. It is also referred as an access port. *port-list* is a
    comma-separated list of single or a range of interfaces. Each range
    is either a single interface, or a pair of interfaces of the form
    *from*..*to*, which specifies all interfaces from *from* to *to*
    inclusive. Examples are:

e101-001-0 - Expands to e101-001-0

e101-001-0,e101-010-0 - Expands to e101-001-0,e101-010-0

e101-001-0,e101-004-0..e101-006-0 - Expands to
e101-001-0,e101-004-0,e101-005-0,e101-006-0

If the port list is not specified, all Ethernet front-panel ports are
configured.

\--taggedports *port-list*

:   Specify a list of front panel Ethernet ports to configure as tagged
    ports. A tagged port accepts traffic for all VLANs. It is also
    referred as a trunk port. *port-list* is a comma-separated list of
    single or a range of interfaces. Each range is either a single
    interface, or a pair of interfaces of the form *from*..*to*, which
    specifies all interfaces from *from* to *to* inclusive. Examples
    are:

e101-001-0 - Expands to e101-001-0

e101-001-0,e101-010-0 - Expands to e101-001-0,e101-010-0

e101-001-0,e101-004-0..e101-006-0 - Expands to
e101-001-0,e101-004-0,e101-005-0,e101-006-0

If the port list is not specified, all Ethernet front-panel ports are
configured.

COMMANDS
========

One of the below mandatory commands needs to be provided.

**create**

:   Create a new VLAN

**delete**

:   Delete an existing VLAN

**set**

:   Set the ports (blocked and unblocked) of a VLAN, to the given
    value(s)

**add**

:   Add some blocked or unblocked port(s) to the port-list of a VLAN

**remove**

:   Remove some blocked or unblocked port(s) from the port-list of a
    VLAN

EXIT STATUS
===========

If there is a syntax error in the given arguments, the exit status shall
be 2.\
If there is any other error, the exit status shall be 1.\
Otherwise, the exit status is 0.

EXAMPLE
=======

    $ opx-config-vlan create --id 101 --ports e101-002-0 --taggedports e101-003-0..e101-005-0
    $ opx-config-vlan set --id 101 --ports e101-003-0,e101-005-0
    $ opx-config-vlan delete --id 101

REPORTING BUGS
==============

To report any OPX software bugs, please refer to
https://github.com/open-switch/opx-docs/wiki/Report-bugs.


SEE ALSO
========

opx-show-vlan(1)