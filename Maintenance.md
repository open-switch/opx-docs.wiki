This information describes how to manage Linux packages and system services.

### Manage Linux packages

Use standard Linux utilities to manage Linux packages. These utilities provide a simple way to retrieve and install packages from multiple sources using the Linux command line.

Before installing a package, you must first configure the IP address of the Management port (see [[Operations]]).

> **NOTE**: Ensure that the URLs in the sources list configuration files point to the proper repository before installing a Linux package.

Use the `apt-get update` command before installing a package, and use the `dpkg —s package_name` command to check the installation status of a particular package.