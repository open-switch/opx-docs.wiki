NAME
====

opx-config-log - Configure logging and logging levels for different
modules

SYNOPSIS
========

**opx-configure-log** \[ **-h** \] \[ **\--help** \] \[ **enable** \] \[
**disable** \] \[ **\--module** MODULE \] \[ **\--level** LogLevel \] \[
**\--d** \]

DESCRIPTION
===========

This command enables and disables the logging for different modules

OPTIONS
=======

-h, \--help

:   Print help text.

enable

:   Enable the logging for a module.

disable

:   Disable the logging for a module.

\--module MODULE

:   Enable/Disable logging for a module. List of modules are
    {INTERFACE,ROUTE,NBR\_MGR,L2MAC,NAS\_L2,SYSTEM,NAS\_OS,NETLICAST\_SNOOP,QOS,NDI,CPS-EVT,DSAPI,CPS,PAS,NAS\_COM,BOARD,ACL}.


\--level LogLevel

:   Enable/Disable logging for a module with the log level. Log levels
    are {info,notice,warning,critical,error,debug,emerg,alert}. All the
    levels are enabled if the level argument is not specified.

\--d

:   Shows the logging modules enabled/disabled and the log level
    information

EXAMPLE
=======

     opx-config-log enable --module INTERFACE --level info
     opx-config-log enable --module ROUTE --level debug
     opx-config-log disable --module INTERFACE --level debug
     opx-config-log disable --module ROUTE --level debug
     opx-config-log enable --module PAS
     opx-config-log disable --module PAS

REPORTING BUGS
==============

To report any OPX software bugs, please refer to
https://github.com/open-switch/opx-docs/wiki/Report-bugs.

COPYRIGHT
=========

Copyright © 2018 Dell Inc. and its subsidiaries. All Rights Reserved.

SEE ALSO
========

opx-show-log(1)