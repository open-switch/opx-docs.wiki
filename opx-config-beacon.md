 # opx-config-beacon(1) - Turn chassis or interface beacon LED on or off

# Synopsis
```
opx-config-beacon [-h | --help] [--port port-list] { on | off }
```

# Description

This command turns on or off the beacon LED on the chassis front panel or the given port(s).

# Options


* -h, --help
  Print help text.
* --port __port-list__
    * Specify front panel Ethernet interface(s) to configure.  A *port-list* is a comma-separated list of 1 one more ranges.  Each range is either a single interface, or a pair of interfaces of the form *from*..*to*, which specifies all interfaces from *from* to *to* inclusive.
    Examples are:
        * e101-001-0 - Expands to e101-001-0
        * e101-001-0,e101-010-0 - Expands to e101-001-0,e101-010-0
        * e101-001-0,e101-004-0..e101-006-0 - Expands to e101-001-0,e101-004-0,e101-005-0,e101-006-0
    * If the port list is not specified, the chassis beacon LED is set.

# Exit Status

If there is a syntax error in the given arguments, the exit status shall be 2.
If the command fails to set the beacon LED, the exit status shall be 1.
Otherwise, the exit status is 0.

# Example

```
    $ opx-config-beacon on
```

# Reporting Bugs

To report any OPX software bugs, please refer to https://github.com/open-switch/opx-docs/wiki/Report-bugs.
