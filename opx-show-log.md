### NAME

`opx-show-log` — Display log configuration and status

### SYNOPSIS

```
opx-show-log [-h,--help] 
```

### DESCRIPTION

This command prints the current configuration and status.

### OPTIONS

```
-h,--help

:   Print help text.

```

### EXIT STATUS

If there is a syntax error in the given arguments, the exit status shall
be 2.\
If there is any other error, the exit status shall be 1.\
Otherwise, the exit status is 0.

### EXAMPLE

``` 
$ opx-show-log
```

### REPORTING BUGS

To report any OPX software bugs, see [Report bugs](https://github.com/open-switch/opx-docs/wiki/Report-bugs).

### SEE ALSO

[opx-config-log](https://github.com/open-switch/opx-docs/wiki/opx-config-log)