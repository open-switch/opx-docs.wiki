### NAME

`opx-config-log` — Configure logging and logging levels for different
modules

### SYNOPSIS

```
opx-configure-log [-h,--help] 
[enable] [disable] 
[--module <MODULE>] 
[--level <LogLevel>] 
[--d]
```

### DESCRIPTION

This command enables and disables the logging for different modules.

### OPTIONS

* `-h,--help` — Print help text

* `enable` — Enable the logging for a module

* `disable` — Disable the logging for a module

* `--module <MODULE>` — Enable/disable logging for a module. List of modules are:
    * `INTERFACE`
    * `ROUTE`
    * `NBR_MGR`
    * `L2MAC`
    * `NAS_L2`
    * `SYSTEM`
    * `NAS_OS`
    * NETLICAST_SNOOP`
    * `QOS`
    * `NDI`
    * `CPS-EVT`
    * `DSAPI`
    * `CPS`
    * `PAS`
    * `NAS_COM`
    * `BOARD`
    * `ACL`

* `--level <LogLevel>` — Enable/disable logging for a module with the log-level. All levels are enabled if the level argument is not specified. List of log levels are:
    are:
    * `info`
    * `notice`
    * `warning`
    * `critical`
    * `error`
    * `debug`
    * `emerg`
    * `alert`

* `--d` — Shows the logging modules enabled/disabled and the log-level
    information

### EXAMPLE

```
$ opx-config-log enable --module INTERFACE --level info
$ opx-config-log enable --module ROUTE --level debug
$ opx-config-log disable --module INTERFACE --level debug
$ opx-config-log disable --module ROUTE --level debug
$ opx-config-log enable --module PAS
$ opx-config-log disable --module PAS
```

### REPORTING BUGS

To report any OPX software bugs, see [Report bugs](https://github.com/open-switch/opx-docs/wiki/Report-bugs).

### SEE ALSO

[opx-show-log](https://github.com/open-switch/opx-docs/wiki/opx-show-log)