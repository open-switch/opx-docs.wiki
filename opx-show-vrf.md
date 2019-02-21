### COMMAND

`opx-show-vrf` — Displays namespaces (VRF) configuration information

### SYNOPSIS

```
opx-show-vrf [-h,--help]
[--name <vrf>] 
[--list] 
```

### OPTIONS

| Option | Description |
|------------|-------------|
| `-h,--help` | Displays help text |
| `--name <vrf>` | Displays specific VRF details |
| `--list` | Displays existing VRF names |

### EXAMPLE

```
$ opx-show-vrf
$ opx-show-vrf --name blue
$ opx-show-vrf --list
```

### REPORT BUGS

To report any OPX software bugs, see [Report bugs](https://github.com/open-switch/opx-docs/wiki/Report-bugs).

### SEE ALSO

[opx-config-vrf](https://github.com/open-switch/opx-docs/wiki/opx-config-vrf)