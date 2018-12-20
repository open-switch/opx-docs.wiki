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
    modules are
    {INTERFACE,ROUTE,NBR\_MGR,L2MAC,NAS\_L2,SYSTEM,NAS\_OS,NETLICAST\_SNOOP,QOS,NDI,
    CPS-EVT,DSAPI,CPS,PAS,NAS\_COM,BOARD,ACL}.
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