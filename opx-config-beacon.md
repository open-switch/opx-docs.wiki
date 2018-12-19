NAME
====

opx-config-beacon - Turn chassis or interface beacon LED on or off

SYNOPSIS
========

**opx-config-beacon** \[ ****-h** \| **\--help**** \] \[ **\--port** port-list \] {**on** | **off**}

DESCRIPTION
===========

This command turns on or off the beacon LED on the chassis front panel
or the given port(s).

OPTIONS
=======

-h, \--help

:   Print help text.

\--port* port-list*

:   Specify front panel Ethernet interface(s) to configure. A
    *port-list* is a comma-separated list of 1 one more ranges. Each
    range is either a single interface, or a pair of interfaces of the
    form *from*..*to*, which specifies all interfaces from *from* to
    *to* inclusive. Examples are:

e101-001-0 - Expands to e101-001-0

e101-001-0,e101-010-0 - Expands to e101-001-0,e101-010-0

e101-001-0,e101-004-0..e101-006-0 - Expands to
e101-001-0,e101-004-0,e101-005-0,e101-006-0

If the port list is not specified, the chassis beacon LED is set.

EXIT STATUS
===========

If there is a syntax error in the given arguments, the exit status shall
be 2.\
If the command fails to set the beacon LED, the exit status shall be 1.\
Otherwise, the exit status is 0.

EXAMPLE
=======

    $ opx-config-beacon on

REPORTING BUGS
==============

To report any OPX software bugs, please refer to
https://github.com/open-switch/opx-docs/wiki/Report-bugs.