### NAME

`opx-config-vrf` — Create or update VRF

### SYNOPSIS

```
opx-config-route [-h,--help]
[create | delete | set | add | remove] 
[--name <vrf>] 
[--ports <port-names>]
```

### DESCRIPTION

This command creates namespace (VRF) and add or remove ports to it.

### OPTIONS

* `-h,--help` — Print help text

* `create` — Create a new VRF

* `delete` — Delete an existing VRF

* `set` — Set the ports to the port-list of a VRF

* `add` — Add port(s) to the port-list of a VRF

* `remove` — Remove port(s) from the port-list of a VRF

* `--name <vrf>` — VRF name

* `--ports <port-names>` — Ports to be part of VRF

### EXIT STATUS

If an invalid port is specified, the exit status shall be 1.\
Otherwise, the exit status is 0.

### EXAMPLE

```
$ opx-config-vrf create --name blue --port e101-001-0,e101-004-0
$ opx-config-vrf delete --name blue
```

### REPORTING BUGS

To report any OPX software bugs, see [Report bugs](https://github.com/open-switch/opx-docs/wiki/Report-bugs).

### SEE ALSO

[opx-show-vrf](https://github.com/open-switch/opx-docs/wiki/opx-show-vrf)