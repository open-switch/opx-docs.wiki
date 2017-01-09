The system device interface (SDI) API provides an abstraction of all hardware devices that realize a switching platform — except for network processors. This allows the upper software layers to be independent of lower level hardware details. The platform abstraction service (PAS) component is the main user of the SDI API. The SDI is implemented as a library and needs a process context for execution, which is provided by the PAS.

The SDI API defines the following:

- _Entities_ — aggregate resources into higher level abstractions
- _Resources_ — represent hardware devices that an entity aggregates

Entities represent physical objects that can be replaced or represented as a single unit — power supply units (PSU), fan trays, and the system board. Entities are identifiable with unique part numbers.

> **NOTE**: Entities and resources are defined in the `sdi_entity.h` file, located in the _opx-sdi-api/inc_ repository.

