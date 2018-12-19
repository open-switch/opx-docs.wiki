NAME
====

opx-config-lag - Configure LAG

SYNOPSIS
========

**opx-config-lag** \[ **-h** \] \[ **\--help** \] \[ **\--name** NAME \]
\[ **\--mac-learn-mode** ( **drop** \| **disable** \| **hw** \|
**cpu\_log** \| **cpu\_trap**) \] \[ **\--blockedports** port-list \] \[
**\--unblockedports** port-list \] **\[\--enable \| \--disable\]**
**\<commands\>**

DESCRIPTION
===========

This command creates and deletes a LAG. It also sets various attributes
of a LAG.

OPTIONS
=======

-h, \--help

:   Print help text.

\--name NAME

:   Name of the LAG

\--mac-learn-mode (drop \| disable \| hw \| cpu\_trap \| cpu\_log)

:   MAC learning mode of the LAG. It takes one of the 5 possible values.
    By default it is set to \'disable\'.

    drop Drop packets with unkown source MAC address. Do not learn, Do
    not forward.

    disable Do not learn new source MAC address. Forward Based on
    destination MAC.

    hw Hardware Learning. Learn source MAC address. Forward based on
    destination.

    cpu\_trap Trap packets with unknown source MAC address to CPU. Do
    not learn. Do not forward.

    cpu\_log Trap packets with unknown source MAC address to CPU. Do not
    learn. Forward based on destination MAC.

\--blockedports* port-list*

:   Specify a list of front panel Ethernet ports to configure as blocked
    ports. A blocked port is a member port of the LAG that would not
    allow the traffic to flow through it. *port-list* is a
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

\--unblockedports* port-list*

:   Specify a list of front panel Ethernet ports to configure as
    unblocked ports. An unblocked port is a member port of the LAG that
    would allow the traffic to flow through it. *port-list* is a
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

\--enable \| \--disable

:   Set the admin status (enable or disable) of the LAG.

COMMANDS
========

One of the below mandatory commands needs to be provided.

**create**

:   Create a new LAG

**delete**

:   Delete an existing LAG

**set**

:   Set the ports (blocked and unblocked), admin status and MAC learning
    mode of a LAG, to the given value(s)

**add**

:   Add some blocked or unblocked port(s) to the port-list of a LAG

**remove**

:   Remove some blocked or unblocked port(s) from the port-list of a LAG

EXIT STATUS
===========

If there is a syntax error in the given arguments, the exit status shall
be 2.\
If there is any other error, the exit status shall be 1.\
Otherwise, the exit status is 0.

EXAMPLE
=======

```
    $ opx-config-lag create --name lag1 --blockedports e101-002-0 --unblockedports e101-003-0..e101-005-0
    $ opx-config-lag set --name lag1 --enable
    $ opx-config-lag delete --name lag1
```

LIMITATIONS
===========

Adding a port which is already a part of another LAG is not supported.

REPORTING BUGS
==============

To report any OPX software bugs, please refer to
https://github.com/open-switch/opx-docs/wiki/Report-bugs.

COPYRIGHT
=========

Copyright © 2018 Dell Inc. and its subsidiaries. All Rights Reserved.

SEE ALSO
========

opx-show-lag(1)