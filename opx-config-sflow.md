NAME
====

opx-config-sflow - Configure Sflow feature

SYNOPSIS
========

**opx-configure-sflow** \[ **-h** \] \[ **\--help** \] \[ **\--port**
PORT \] \[ **\--direction** ( **ingress** \| **egress**
**ingress\_egress** ) \] \[ **\--rate** RATE \] \[ **\--id** ID \]

DESCRIPTION
===========

This command creates and configures various attributes of a Sflow
session.

OPTIONS
=======

-h, \--help

:   Print help text.

\--port

:   Specify front panel Ethernet interface to configure.

\--direction ( ingress \| egress \| ingress\_egress )

:   Configure the packet sampling direction

\--rate

:   Configure the Sampling rate. One packet out of \<\--rate\> no of
    packets to be sampled through this session.

\--id

:   Set using this session id

EXIT STATUS
===========

0 if OK, 1 if minor problems (e.g., syntax error, wrong perameters
passed), 2 if serious trouble (e.g., the CPS commit fails).

EXAMPLE
=======

    $ opx-config-sflow create --port e101-019-0 --direction ingress --rate 1000
    $ opx-config-sflow set --id 7 --direction ingress_egress --rate 600

REPORTING BUGS
==============

To report any OPX software bugs, please refer to
https://github.com/open-switch/opx-docs/wiki/Report-bugs.

SEE ALSO
========

opx-show-sflow(1)