# Ansible
Networking solutions are based on an open ecosystem, enabling organizations to chose from industry-standard network applications, network operating systems, and network hardware. These open networking solutions enable IT managers to build an application-agnostic infrastructure, and simplify data center management with standard automation tools like Ansible and standards-based platforms.

## Integration

Ansible modules enable IT administrators to configure and maintain statement of network platforms while running OpenSwitch OPX. Using Ansible to provision and manage your switches allows you to rapidly deploy new devices, change network configurations, and track running network device configurations against known baselines.

## Benefits

Ansible modules allow organizations to use open source tools to minimize costly engineering overhead, and help reduce the time and effort required to design, provision, and manage networks:

* **Agentless** — no new software to install on your switches
* **Powerful** — end-to-end configuration automation from bare metal switches
* **Flexible** — full support of Ansible model for networking commands, configuration, and facts

## Terminology

- **Control machine** — machine where Ansible is installed. This control machine is responsible for running provisioning on servers you are managing.
- **Inventory** — an initialization file that contains information about the servers you are managing
- **Playbook** — entry point for Ansible provisioning where the automation is defined through tasks using YAML format
- **Task** — a block that defines a single procedure to be run (such as installing a package)
- **Module** — typically abstracts a system task (such as dealing with packages or creating and changing files)
- **Role** — a pre-defined way of organizing playbooks and other files to facilitate sharing and reusing ports of provisioning
- **Facts** — global variables containing information about the system (such as network interfaces or operating systems)
- **Handlers** — triggers service status changes (such as restarting or stopping a service) 