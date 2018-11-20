This use case describes how to use Puppet to configure systems — each system is connected to a server.

![](https://github.com/open-switch/opx-docs/blob/master/images/oe_puppet.png)

**1**. Install the Puppet master on an external server and configure it to manage systems running the software by following the instructions at www.puppetlabs.com.

**2**. Install and configure the Puppet agent on both systems by following the instructions at www.puppetlabs.com.

**3**. Verify if the Puppet master can communicate with the Puppet agents through the management network.