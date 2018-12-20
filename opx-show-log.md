### NAME

`opx-show-log` — Display the Module name and the logging level enabled

### SYNOPSIS

```
opx-show-log [-h,--help] 
[--module <MODULE>]
```

### DESCRIPTION

This shows the summary of modules and the log levels enabled.

### OPTIONS

```
-h,--help

:   Print help text.

--module <MODULE>

:   Pass the module name to display the log levels enabled. List of
    modules are:
    INTERFACE
    ROUTE
    NBR_MGR
    L2MAC
    NAS_L2
    SYSTEM
    NAS_OS
    NETLICAST_SNOOP
    QOS
    NDI
    CPS-EVT
    DSAPI
    CPS
    PAS
    NAS_COM
    BOARD
    ACL
```

### EXAMPLE

```
$ opx-show-log <enter>
$ opx-show-log --module INTERFACE
```

### REPORTING BUGS

To report any OPX software bugs, see [Report bugs](https://github.com/open-switch/opx-docs/wiki/Report-bugs).

### SEE ALSO

[opx-config-log](https://github.com/open-switch/opx-docs/wiki/opx-config-log)