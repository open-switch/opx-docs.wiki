# Puppet
Puppet is a model-driven, open-source configuration management tool which helps in the concept of infrastructure as code. It is written in Ruby DSL which helps convert a complete infrastructure in code format that can be easily managed and configured.

Puppet follows a client-server architecture:

- The **client** known as *agents* are the systems that need to be configured. Puppet agents communicate with the server and fetch configuration instructions, then apply the configuration on the system and send the status to the server.

- The **server**( known as the *master* can be used a a standalone application. Puppet can manage any system from scratch, starting from the initial configuration to the end-of-life of any particular machine.

>**NOTE**: See [Puppet 5.4 Reference Manual](https://puppet.com/docs/puppet/5.4/index.html) for the official documentation.

The modules in the directory contain sample manifests that facilitate the configuration of various features such as LLDP, interface, route, BGP (quagga), and port mirroring.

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