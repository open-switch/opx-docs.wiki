## Features
- Provides an abstraction of hardware devices of network switch platforms in a Linux OS environment
- Uses standard open source software including an ONIE installer, and an unmodified Linux kernel based on Debian Jessie distribution
- Provides a robust and flexible programmatic API — control plane services (CPS)
- Accesses OpenSwitch networking features using either the Linux standard API or the CPS
- Provides a rich set of networking features including full access to the NPU ACL and QoS functionality using the CPS

## Application programming
Provides an object-centric API for application development to implement custom applications using a well-defined object model, and set of programmatic APIs. The object model is defined using YANG modeling, and the APIs support Python and C/C++ programming languages. See [`Application programming`](https://github.com/open-switch/opx-docs/wiki/Application-programming) for more information.

## Hardware virtualization
OPX Base software supports hardware virtualization (or simulation). Software simulation of basic hardware functionality is also provided (“white board”), and the higher layer software functionality can be developed and tested on generic PC/server hardware. See [Hardware virtualization](https://github.com/open-switch/opx-docs/wiki/Hardware-virtualization) for more information.

## Repositories
The repository structure is organized around the main architecture components:
- NAS and SAI
- PAS and SDI
- Infrastructure

## Limitations
> The S3048-ON, S4048-ON/S4048T-ON, S4128F-ON, S4148T-ON, S4148F-ON/S4148FE-ON/S4148T-ON, S6000-ON/S6010-ON, and Z9100-ON  series are currently supported in release 2.2.0. OpenSwitch software uses an earlier version of the SAI specification. The OpenSwitch implementation will be compliant to the future SAI API v1.0 when available.