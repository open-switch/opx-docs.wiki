This information describes the configuration required for OpenSwitch OPX operation.

### Configure Management interface IP address

Edit the `/etc/network/interfaces` file to configure the management IP address.

```
$ cat /etc/network/interfaces
# interfaces(5) file used by ifup(8) and ifdown(8)
# Include files from /etc/network/interfaces.d:
auto eth0
    iface eth0 inet static 
        address 10.11.133.40
        netmask 255.255.0.0
        gateway 10.11.133.254
$ service networking restart
```