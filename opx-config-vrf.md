### COMMAND

`opx-config-vrf` — Creates namespace (VRF) and add or remove ports to it. This command also supports VRF route leaking.

### SYNOPSIS

```
opx-config-vrf [-h,--help]
{create | delete | add | remove}
[--name <vrf>] 
[--ports <port-names>]
```

### OPTIONS

| Option | Description |
|------------|-------------|
| `-h,--help` | Displays help text |
| `create` | Creates a new VRF |
| `delete` | Deletes an existing VRF |
| `add` | Adds port(s) to the port-list of a VRF |
| `remove` | Removes port(s) from the port-list of a VRF |
| `--name <vrf>` | VRF name |
| `--ports <port-names>` | Ports to be part of VRF |

### EXIT STATUS

If an invalid port is specified, the exit status shall be 1.\
Otherwise, the exit status is 0.

### EXAMPLE

#### Create VRF
```
$ opx-config-vrf create --name blue --port e101-001-0,e101-004-0
```

#### Remove VRF ports
```
$ opx-config-vrf remove --name red --port e101-001-0,e101-002-0
```

#### Delete VRF
```
$ opx-config-vrf delete --name red
```
> **NOTE**: You must remove ports from the VRF before deleting the ports.

#### VRF route leaking

Inter-VRF route leaking allows you to leak static routes that you configure in a default or non-default VRF instance that is available to other VRF instances.

> **NOTE**: OPX does not support specifying a next-hop IP address in the static route for leaking. Routes can be leaked by specifying the interface name in a static route.

```
opx-config-route create --vrf_name blue --dst 11.1.1.0/24 --nh_vrf_name red --ifname v-e101-001-0
```

To view the static route, use `opx-show-route --vrf_name blue`.

### REPORT BUGS

To report any OPX software bugs, see [Report bugs](https://github.com/open-switch/opx-docs/wiki/Report-bugs).

### SEE ALSO

[opx-show-vrf](https://github.com/open-switch/opx-docs/wiki/opx-show-vrf)