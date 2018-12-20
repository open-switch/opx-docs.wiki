### NAME

`opx-show-alms` — Show active alarms

### SYNOPSIS

```
opx-show-alms [-h,--help]
```

### OPTIONS

```
-h,--help

:   Print help text.
```

### DESCRIPTION

This command shows the currently active alarms. Alarms are displayed as:

```
timestamp1 message1
timestamp2 message2
...
timestampN messageN
```

where _timestamp_ indicates when the condition occurred.

### EXAMPLE

```
$ opx-show-alms
2018-06-12 11:11:39.607066 PSU 1 absent
2018-06-12 11:12:04.805768 Fan tray 2 absent
```

### REPORTING BUGS

To report any OPX software bugs, see [Report bugs](https://github.com/open-switch/opx-docs/wiki/Report-bugs).

### SEE ALSO

[opx-alm-service](https://github.com/open-switch/opx-docs/wiki/opx-alm-service)