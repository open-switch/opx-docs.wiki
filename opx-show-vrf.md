### COMMAND

`opx-show-vrf` — Displays namespaces (VRF) configuration information

### SYNOPSIS

```
opx-show-vrf [-h,--help]
[--name <vrf>] 
[--list] 
[--summary]
```

### OPTIONS

| Option | Description |
|------------|-------------|
| `-h,--help` | Displays help text |
| `--name <vrf>` | Displays ports and routes present in given VRF name |
| `--list` | Displays existing VRF names |
| `--summary` | Displays VRF name and ports present |

### EXAMPLE

```
$ opx-show-vrf --name blue
$ opx-show-vrf
$ opx-show-vrf --list
$ opx-show-vrf --summary
```

### REPORT BUGS

To report any OPX software bugs, see [Report bugs](https://github.com/open-switch/opx-docs/wiki/Report-bugs).

### SEE ALSO

[opx-config-vrf](https://github.com/open-switch/opx-docs/wiki/opx-config-vrf)