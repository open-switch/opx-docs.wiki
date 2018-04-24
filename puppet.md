# Puppet
Puppet is a configuration management tool used for deploying, configuring, and managing servers.

## Features

* Defines distinct configurations for each host, and continuously checks and confirms if the required configuration is in place and not altered on the host (if the host is altered, Puppet reverts back to the required configuration automatically)
* Dynamic scaling up and scaling down of machines
* Provides control over all of your configured machines using a centralized (master-server or repo-based) model so all changes are propagated automatically

## Sample OPX Puppet modules

- [BGP quagga module](https://github.com/open-switch/puppet-opx-examples/tree/master/modules/bgp_quagga)
- [Interface module](https://github.com/open-switch/puppet-opx-examples/tree/master/modules/interface)
- [LLDP module](https://github.com/open-switch/puppet-opx-examples/tree/master/modules/lldp)
- [OPX module](https://github.com/open-switch/puppet-opx-examples/tree/master/modules/opx)
- [Port mirroring module](https://github.com/open-switch/puppet-opx-examples/tree/master/modules/port_mirroring)
- [Route module](https://github.com/open-switch/puppet-opx-examples/tree/master/modules/route)

See [Puppet](https://puppet.com/) and [Puppet docs](https://puppet.com/docs) for more information.