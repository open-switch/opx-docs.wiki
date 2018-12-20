### NAME

`opx-show-route` — Show static route

### SYNOPSIS

```
opx-config-route [-h,--help]
[--vrf_name <VRF>]
```

### DESCRIPTION

This command displays static routes in the existing namespaces (VRF).

### OPTIONS

```
-h,--help

:   Print help text.

--vrf_name <VRF>

:   VRF name.
```

### EXAMPLE

```
$ opx-show-route --vrf_name blue
$ opx-show-route
```

### REPORTING BUGS

To report any OPX software bugs, see [Report bugs](https://github.com/open-switch/opx-docs/wiki/Report-bugs).

### SEE ALSO

[opx-config-route](https://github.com/open-switch/opx-docs/wiki/opx-config-route)