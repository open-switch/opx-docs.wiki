# Salt
Salt (also referred to as SaltStack) is a Python-based open source configuration management software and remote execution agent. Salt supports the *infrastructure as code* approach to deployment and cloud management.

Salt has two main components:

- The **Salt master** (server) is the location where users interact with all Salt minions (client); all Salt minions are subscribed to the Salt master.

- The **Salt minion** (client) nodes are the minions (such as OPX devices) that are managed by the Salt master. The Salt minion is installed on each client (OPX device) and the Salt master IP is configured in the minion.

The Salt master acts as a hub for configuration data — the Salt master stores all modules, states, formulas, and templates. The Salt key describes each subscribed minion that is managed by the Salt master.

>**NOTE**: See [About SaltStack](https://saltstack.com/about/) and [SaltStack Documentation](https://docs.saltstack.com/en/latest/) for complete information.

## Sample OPX Salt states

- [BGP quagga state](https://github.com/open-switch/salt-opx-examples/tree/master/bgp-quagga)
- [CLOS fabric state](https://github.com/open-switch/salt-opx-examples/tree/master/clos-fabric)
- [Interface state](https://github.com/open-switch/salt-opx-examples/tree/master/interface)
- [LLDP state](https://github.com/open-switch/salt-opx-examples/tree/master/lldp)
- [Port mirroring state](https://github.com/open-switch/salt-opx-examples/tree/master/port-mirroring)
- [Route state](https://github.com/open-switch/salt-opx-examples/tree/master/route)