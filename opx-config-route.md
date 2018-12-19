NAME
====

opx-config-route - Configure static route

SYNOPSIS
========

**opx-config-route** \[ **-h** \] \[ **\--help** \] \[
**create/delete/set** \] \[ **\--vrf\_name** VRF name \] \[ **\--nh**
Next hop address \] \[ **\--dst** Destination address \]

DESCRIPTION
===========

This command creates and deletes static routes in the given
namespace(VRF).

OPTIONS
=======

-h, \--help

:   Print help text.

\--vrf\_name vrf

:   VRF name

\--nh *next-hop-address*

:   Specify next hop address.

\--dst *destination-adress*

:   Specify a destination address

EXIT STATUS
===========

If an invalid address is specified, the exit status shall be 1.\
Otherwise, the exit status is 0.

EXAMPLE
=======

    $ opx-config-route create --vrf_name default --dst 192.168.10.2/24 --nh "127.0.0.1 127.0.0.2"
    $ opx-config-route set --vrf_name default --dst 192.168.10.2 --nh "127.0.0.1 127.0.0.3"
    $ opx-config-route del --vrf_name default --dst 192.168.10.2

REPORTING BUGS
==============

To report any OPX software bugs, please refer to
https://github.com/open-switch/opx-docs/wiki/Report-bugs.

SEE ALSO
========

opx-show-route(1)