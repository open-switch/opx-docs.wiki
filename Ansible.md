# Ansible
Ansible is a helpful tool that allows you to create groups of machines, describe how these machines should be configured, or what actions should be taken on them. Ansible issues all commands from a central location to perform these task.

No other client software is installed on the node machines. Ansible uses SSH to connect to the nodes, and only needs to be installed a a control machine (the machine from which you run commands). It is a simple solution to a complicated problem.

## Benefits

Ansible modules allow organizations to use open source tools to minimize costly engineering overhead, and help reduce the time and effort required to design, provision, and manage networks:

- **Simple** — simple syntax written in YAML called _playbooks_. YAML is a human-readable data serialization language, is very simple, and does not need coding skills. 
* **Agentless** — completely agentless. There are no agents/software or additional firewall ports that you need to install on the client systems or hosts which you want to automate. You do not have to separately setup a management infrastructure which includes managing your entire systems, network, and storage.
* **Powerful and flexible** — powerful features that can enable you to model even the most complex IT workflows including end-to-end configuration automation from bare metal switches
* **Efficient** — no extra software on your server means more resources for your applications

See [Ansible Network Automation](https://www.ansible.com/network-automation) and [Ansible docs](http://docs.ansible.com/ansible/list_of_network_modules.html) for more information.