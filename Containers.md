Containers let you package application code/binary as well as its dependencies such as file system, registry, and network. Advantages include consistency across development, test, and production.

## Orchestration tools
Using containers in production requires management and infrastructure features:
- Container cluster deployment and management
- Scheduling and automation
- Container placement and management
- Service discovery and networking
- Monitoring and logging

The technologies that provide these services are known as _container orchestrators_. There are two major open source container orchestration technologies available:
- [Docker Swarm](https://docs.docker.com/engine/swarm/) — cluster management integrated with the Docker Engine including integrated networking and volumes, failover and high availability, flexible container scheduling, node discovery, and plugin support
- [Kubernetes](https://kubernetes.io/) — automatic resource management, service discovery and load balancing, automated rollouts, secret and configuration management, and storage orchestration support

Additional technologies are available including [Ansible](https://www.ansible.com/) for configuration management and provisioning, [Grafana](https://www.grafana.com) for monitoring and analytics, and [Kibana](https://www.elastic.co/products/kibana) for analytics and visualization. 

> **NOTE**: Only Kubernetes is tightly bound to containers.
