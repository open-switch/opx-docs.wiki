`opx-alm-service` contains an example of a Python application that registers for events. See [opx-alm-service](https://github.com/open-switch/opx-alarm/blob/master/scripts/bin/opx-alm-service) for more information.

`cps_api_events_unittest.cpp` contains an example of a C++ application that registers for events. See [cps_api_events_unittest.cpp](https://github.com/open-switch/opx-cps/blob/master/src/unit_test/cps_api_events_unittest.cpp) for more information.

`cps_send_event.py` contains an example of publishing events in Python. See [cps_send_event.py](https://github.com/open-switch/opx-cps/blob/master/scripts/bin/cps_send_event.py) for more information.

`cps_api_events_unittest.cpp` contains an example of publishing events in C++. See [cps_api_events_unittest.cpp](https://github.com/open-switch/opx-cps/blob/master/src/unit_test/cps_api_events_unittest.cpp) for more information.

## Register events

**1**. Import the CPS object Python library.

    import cps

**2**. Create a handle to connect to the event service.

    handle = cps.event_connect()

**3**. Register a key with the event service to receive notification when an event is published.

    cps.event_register(handle, cps.key_from_name('observed','dell-base-if-cmn/if/interfaces/interface'))
    while True:
      # wait for the event
      obj = cps.event_wait(handle)
      print obj

See [register_for_events.py](https://github.com/open-switch/opx-docs/blob/master/examples/register_for_events.py) to view the Python application example, or see [register_for_events.c](https://github.com/open-switch/opx-docs/blob/master/examples/register_for_events.c) to view the C application example.

## Publish events
> **NOTE**: The CPS Python API does not support a function to register a callback for published events.

**1**. Import the CPS and CPS object Python library.

    import cps
    import cps_utils

**2**. Create a handle to connect to the event service.

    handle = cps.event_connect()

**3**. Create a CPS object.

    obj = cps_utils.CPSObject('dell-base-if-cmn/if/interfaces/interface',qual='observed', data= {"ifindex":23})

**4**. Publish the CPS object.

    cps.event_send(handle, obj.get())

See [publish_events.py](https://github.com/open-switch/opx-docs/blob/master/examples/publish_events.py) to view the Python application example, or see [publish_events.c](https://github.com/open-switch/opx-docs/blob/master/examples/publish_events.c) to view the C application example.