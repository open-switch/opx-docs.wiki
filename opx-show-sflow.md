NAME
====

opx-show-sflow - Display Sflow configuration and status

SYNOPSIS
========

**opx-show-sflow** \[ **-h** \] \[ **\--help** \] \[ **\--id** ID \] \[
**\--port** PORT \] \[ **\--direction** ( **ingress** \| **egress**
**ingress\_egress** ) \]

DESCRIPTION
===========

This command prints the current configuration and status of Sflow
sessions

OPTIONS
=======

-h, \--help

:   Print help text.

\--id

:   Session identifier

\--port

:   Specify front panel Ethernet interface

\--direction

:   Specify the direction (ingress/egress/ingress\_egress)

OUTPUT
======

Id

:   Displays the Sflow session ID.

Direction

:   Displays the direction (ingress/egress/ingress\_egress) on which the
    packet sampling is configured

Rate

:   Displays the Sampling rate. One packet out of \<Rate\> no of packets
    to be sampled through this session.

Port

:   Displays the front panel Ethernet interface the session is enabled
    on.

EXIT STATUS
===========

0 if OK, 1 if minor problems (e.g., syntax error, wrong perameters
passed), 2 if serious trouble (e.g., the CPS commit fails).

EXAMPLE
=======
```
    $opx-show-sflow --summary
    Session ID | Direction | Rate  | Port
    -------------------------------------------
    2          | egress    | 14000 | e101-012-0
    1          | ingress   | 10000 | e101-010-0

    $opx-show-sflow --id 2
    Session ID=2
            Direction: egress
            Rate:      14000
            Port:      e101-012-0
```
REPORTING BUGS
==============

To report any OPX software bugs, please refer to
https://github.com/open-switch/opx-docs/wiki/Report-bugs.

SEE ALSO
========

opx-config-sflow(1)