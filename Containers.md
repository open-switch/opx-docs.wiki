Containers let you package application code/binary as well as its dependencies such as file system, registry, and network. Advantages include consistency across development, test, and production.

## Orchestration tools
Using containers in production requires management and infrastructure features:
- Container cluster deployment and management
- Scheduling and automation
- Container placement and management
- Service discovery and networking
- Monitoring and logging

The technologies that provide these services are known as _container orchestrators_. There are two major open source container orchestration technologies available:
- [Docker Swarm](https://docs.docker.com/engine/swarm/) is an open-source system for cluster management integrated with the Docker Engine including scaling, load balancing, and service discovery
- [Kubernetes](https://kubernetes.io/) is an open-source system for automating deployment, scaling, and management of containerized applications

Additional technologies are available including [Ansible](https://www.ansible.com/) for configuration management and provisioning, [Grafana](https://www.grafana.com) for monitoring and analytics, and [Kibana](https://www.elastic.co/products/kibana) for analytics and visualization. Only Kubernetes is tightly bound to containers.
