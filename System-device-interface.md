The system device interface (SDI) API provides an abstraction of all hardware devices that realize a switching platform — except for network processors. This allows the upper software layers to be independent of lower level hardware details. The platform abstraction service (PAS) component is the main user of the SDI API. The SDI is implemented as a library and the PAS provides process context for execution.

The SDI API defines the following:

- **Entities** — aggregate resources into higher level abstractions
- **Resources** — represent hardware devices that an entity aggregates

Entities represent physical objects that can be replaced or represented as a single unit — power supply units (PSU), fan trays, and the system board. Entities are identifiable with unique part numbers.

> **NOTE**: Entities and resources are defined in the `sdi_entity.h` file, located in the _opx-sdi-api/inc_ repository.

## Design concepts
The SDI component implements the SDI API. Since the ADI API is an abstract layer, any other SDI implementation that provides the functions, entities, and resources defined in the SDI API can theoretically be used. 

To illustrate how entities and resources are related to one another, consider the case of a _fan tray_ unit.  The SDI API represents the fan tray unit as an _entity_ — this is the only object that an application (PAS) interacts with. Internally the SDI implementation for the fan tray entity of a specific hardware platform may aggregate the following:

- **Fan-specific resources** — provided by a fan controller device driver
- **Fan tray presence** — provided by a CPLD or GPIO pin (optional)
- **Fan tray LED failure** — provided by a CPLD pin (optional)

Other platforms and/or fan tray devices may also provide _temperature sensors_. In this case, a temperature sensor resource is also added to the fan tray.
