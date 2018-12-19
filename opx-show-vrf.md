NAME
====

opx-show-vrf - Show VRF details

SYNOPSIS
========

**opx-show-vrf** \[ **-h** \] \[ **\--help** \] \[ **\--name** VRF name
\] \[ **\--list** \] \[ **\--summary** \]

DESCRIPTION
===========

This command displays namespaces(VRF) details.

OPTIONS
=======

-h, \--help

:   Print help text.

\--name VRF name

:   Display ports and routes present in given VRF name \--list Display
    existing VRF names. \--summary Display VRF name and ports present in
    it.

EXAMPLE
=======
```
    $ opx-show-vrf --name blue
    $ opx-show-vrf
    $ opx-show-vrf --list
    $ opx-show-vrf --summary
```

REPORTING BUGS
==============

To report any OPX software bugs, please refer to
https://github.com/open-switch/opx-docs/wiki/Report-bugs.


SEE ALSO
========

opx-config-vrf(1)