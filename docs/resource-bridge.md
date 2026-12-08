# Resource Bridge

[Code & Installation Instructions](https://github.com/interoperability-control-modules/resource-bridge){ .md-button }

The Resource Bridge is the agent that moves data between devices across protocols. In OpenFMB vocabulary an *adapter*
connects a protocol-speaking device to the common bus. The [Message Bus Adapter](message-bus-adapter.md) does that
between the framework and a foreign bus, and the Resource Bridge does it between two devices behind the platform
driver: a SunSpec inverter and the IEEE 2030.5 server the platform serves for it, a real DNP3 outstation and the
Modbus unit a SCADA master polls, or a utility's 2030.5 controls and the inverter they are meant for.

A **bridge** has a source and a target, each a resource known to the [Interoperability Service](interoperability-service.md).
Every publication of the source device is turned into the target device's own points by the transform chain the
service chooses for the fields the message carries, and is written to the target through the platform driver. Telemetry
into a served device and control into a client-role device are the same operation. Which points the target accepts is
the business of its protocol interface, and refused points come back as errors on the bridge's result topic.

The service only answers mapping and transformation questions. The policy lives in the bridge:

* **Change-only writes.** A point is written only when it differs from what the target is known to hold. That
  knowledge comes from the target's own publications, from the bridge's successful writes until the device reports,
  and optionally from the driver's last-value query for points that are unknown or older than `stale_after` seconds.
  A point another writer changed is re-asserted by the next source message.
* **Echo suppression.** A publication that merely confirms a value the bridge wrote within `echo_window` seconds is
  not bridged back, so a pair of bridges between two devices does not loop.
* **Ordered curve batches.** Curve points are written batch by batch after the flat points, and a failed batch stops
  the sequence.
* **Per-point errors.** Errors are published with the chain's path and retention rather than raised mid-write.

## Ends and delivery

A plain resource is a *device* end: as a source it must lead to a canonical resource with a publication topic, as a
target to one with a write topic. An end marked `"bus": true` is a topic on the framework's own bus that carries
messages in the resource's alias format, such as an OpenFMB profile topic. This is how OpenFMB lives on the
framework bus: bridges translate between devices and OpenFMB profiles, and the [Message Bus Adapter](message-bus-adapter.md)
relays those topics to and from MQTT or NATS. See [OpenFMB Integration](openfmb.md).

A bridge's `delivery` policy says when the arrivals from the source become one message for the chain: `each` (every
arrival), `complete` (once every field the chain reads has arrived), `merge` (every arrival merged over the last
known values), `interval`, or `trigger` (when named fields change). Each result report records which fields were fresh,
merged or missing. Chains may read the target's own values, for example a SunSpec voltage reference expressed as a
percentage of the inverter's nominal voltage.

Ends can also be declared locally in the bridge's configuration instead of being resolved through the service.

## Interface

The agent runs under the identity `platform.resource_bridge`.

| Method              | Description                                                                                                  |
|---------------------|--------------------------------------------------------------------------------------------------------------|
| `list_bridges()`    | The configured bridges, their resolved ends and the chains used so far.                                      |
| `relay_message(bridge, message, headers=None)` | Pushes one message through a bridge as if its source had published it.                    |
| `write(uai, message, as_format=None)` | Writes a protocol message to the device a resource leads to and returns the result with the chain's path and retention. |
| `statistics()`      | Per bridge: messages, transform errors, writes, points written, skipped and refused, times of the last message and write, and target points another writer has moved. |
| `local_definitions()` | The definitions declared on bridge ends, for configuration tools.                                           |

## Configuration

```json
{
    "presentation_service": "platform.presentation",
    "driver": "platform.driver",
    "echo_window": 5.0,
    "stale_after": null,
    "bridges": [
        {"name": "pv_to_utility", "source": "site1/pv_inverter", "target": ["site1", "pv_sep2_server"]},
        {"name": "utility_to_pv", "source": "site1/pv_sep2_server", "target": "site1/pv_inverter",
         "points": ["DERControl_opModMaxLimW", "DERControl_opModFixedVar"]},
        {"name": "pv_reading", "source": "site1/pv_inverter",
         "target": {"uai": "openfmb/solarmodule/SolarReadingProfile/7d1a2b3c-0000-4000-8000-000000000001", "bus": true},
         "delivery": {"kind": "complete", "max_wait": 5}}
    ]
}
```

Bridges are normally created and monitored from the [Bridges tab of the configuration UI](configuration-ui.md), which
also shows each bridge's chain, retention and live counters.

## Requirements

* The platform core, version 2.0.0rc30 or later
* The Interoperability Service running as `platform.presentation`
* The platform driver (`platform.driver`) owning the devices at both ends
