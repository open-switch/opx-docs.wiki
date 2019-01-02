### NAME

`opx-show-log` — Displays the module(s) summary and log-levels enabled

### SYNOPSIS

```
opx-show-log [-h,--help] 
[--module <module>]
```

### OPTIONS

* `-h,--help` — Displays help text

* `--module <MODULE>` — Module name to display the log-levels enabled. List of
    modules:
    * `INTERFACE`
    * `ROUTE`
    * `NBR_MGR`
    * `L2MAC`
    * `NAS_L2`
    * `SYSTEM`
    * `NAS_OS`
    * `NETLICAST_SNOOP`
    * `QOS`
    * `NDI`
    * `CPS-EVT`
    * `DSAPI`
    * `CPS`
    * `PAS`
    * `NAS_COM`
    * `BOARD`
    * `ACL`

### EXAMPLE

```
$ opx-show-log <enter>
$ opx-show-log --module INTERFACE
```

### REPORT BUGS

To report any OPX software bugs, see [Report bugs](https://github.com/open-switch/opx-docs/wiki/Report-bugs).

### SEE ALSO

[opx-config-log](https://github.com/open-switch/opx-docs/wiki/opx-config-log)