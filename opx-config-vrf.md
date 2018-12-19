NAME
====

opx-config-vrf - Create or update VRF

SYNOPSIS
========

**opx-config-route** \[ **-h** \] \[ **\--help** \] \[
**create/delete/add/remove** \] \[ **\--name** VRF name \] \[
**\--ports** Port names \]

DESCRIPTION
===========

This command creates namespace(VRF) and add or remove ports to it.

OPTIONS
=======

-h, \--help

:   Print help text.

\--name vrf

:   VRF name

\--ports *port-names*

:   Specify ports to be part of VRF

EXIT STATUS
===========

If an invalid port is specified, the exit status shall be 1.\
Otherwise, the exit status is 0.

EXAMPLE
=======

    $ opx-config-vrf create --name blue --port e101-001-0,e101-004-0
    $ opx-config-vrf delete --name blue

REPORTING BUGS
==============

To report any OPX software bugs, please refer to
https://github.com/open-switch/opx-docs/wiki/Report-bugs.


SEE ALSO
========

opx-show-vrf(1)