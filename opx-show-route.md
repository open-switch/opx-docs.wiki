NAME
====

opx-show-route - Show static route

SYNOPSIS
========

**opx-config-route** \[ **-h** \] \[ **\--help** \] \[ **\--vrf\_name**
VRF name \]

DESCRIPTION
===========

This command displays static routes in the existing namespaces(VRF).

OPTIONS
=======

-h, \--help

:   Print help text.

\--vrf\_name vrf

:   VRF name

EXAMPLE
=======

    $ opx-show-route --vrf_name blue
    $ opx-show-route

REPORTING BUGS
==============

To report any OPX software bugs, please refer to
https://github.com/open-switch/opx-docs/wiki/Report-bugs.

SEE ALSO
========

opx-config-route(1)