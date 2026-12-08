# Configuration UI

[Code & Installation Instructions](https://github.com/interoperability-control-modules/resource-config){ .md-button }

The configuration UI (`resource-config`) is a browser application for setting up and watching the Interoperability
Framework on a running platform. It shows the framework's configuration the way an operator thinks about it:
resources and the aliases that present them, the devices behind the platform driver, the data formats and transforms
that connect them, the bridges that move data between devices and onto external buses, and the agents that do the
work. Nothing is edited in place. Every change is staged as a **pending change**, checked, and applied to the
platform's configuration store in one step.

The UI holds no identity on the platform's message bus. It signs in with the platform web user, keeps the web
service's tokens on the server side, and reaches everything through a RESTful API.

## Tabs

Figure: The Resources tab. The left column lists resources by source or by target, the centre shows the selected resource with its source device, aliases, static parameters and consumers, and the right column shows health and checks. {#resource-config-resources}

![](images/resource-config/resources.png)

**Resources.** The tree of resources known to the [Interoperability Service](interoperability-service.md). A
canonical resource is a real source of data, usually a device of the platform driver; an alias presents a resource in
another format, for example a SunSpec inverter as an OpenFMB solar reading profile. The card for a resource shows where
its data comes from, how it is encoded, every alias that presents it, and who consumes it (bridges and agents). A
resource nothing consumes is flagged. "+ Resource" and "+ Alias" create new ones, and the chain report of an alias
shows the transforms its data passes through and how much of the source survives them.

Figure: The Devices tab with a served IEEE 1815.2 outstation. {#resource-config-devices}

![](images/resource-config/devices.png)

**Devices.** Every device the platform driver polls or serves, as a tree by topic. The device card shows the
polling and publishing settings and the protocol's own remote configuration, rendered from layout hints that each
protocol interface supplies. The right column shows driver health: the state of the remote, failed polls, the last
error, and for a served outstation its stored curves. The registry grid below edits the device's points, including
the `Transform` column, which is checked as you type with the same library the driver uses. Registries can be
switched, copied, imported and exported as CSV.

*Discover* scans a reachable device and proposes the device, its registry and the matching resource definitions: a
SunSpec Modbus device is read through its model chain, a DNP3 outstation by an integrity poll, and an IEEE 2030.5
server by its resource tree. "+ Device" adds a device from a registry file, an existing registry or an empty one, and
can compose a served IEEE 1815.2 outstation from the function groups of the standard.

**Formats.** The data formats the service knows, bundled and local, with their fields.

Figure: The Transforms tab. Bundled transforms are read-only until modified; local ones are editable. {#resource-config-transforms}

![](images/resource-config/transforms.png)

**Transforms.** The conversion edges between formats. A transform's page lists each output key with its source path
and functions, its retention (the share of source fields that reach the output) and its mapped and null fields. A
pattern being edited can be checked against the service's expression compiler before it is saved, and bundled edges
can be modified, which replaces the bundled edge with a local one.

Figure: The Bridges tab showing a device bridge and the chain that resolves it. {#resource-config-bridges}

![](images/resource-config/bridges.png)

**Bridges.** The [Resource Bridges](resource-bridge.md) that copy data from one device or bus topic to another, and
the remote topics of the [Message Bus Adapter](message-bus-adapter.md) that connect the framework to MQTT or NATS
brokers. For each bridge the page shows its two ends, the chain that resolves between them with its retention, the
write policy, delivery policy and the live counters of the bridge (messages, writes, points written and skipped,
transform errors, and points another writer has moved away from the intended value).

Figure: The Agents tab. {#resource-config-agents}

![](images/resource-config/agents.png)

**Agents.** The framework's agents on the platform, with their state and health and start, stop, restart, enable and
disable. Each agent's configuration is generated from the agent's own model, so a form is offered for every setting
the agent understands, with the raw JSON a click away.

**Pending changes.** The badge at the top right counts staged changes. The page lists them with their effect, and
applying them writes the configuration store. The UI detects changes made elsewhere and refreshes its model, and the
status bar shows the store version and when it was last refreshed.

## Running it

```shell
pip install resource-config
resource-config --platform-url https://platform.example:8443 --platform-name site1
```

Open `http://127.0.0.1:8600/` and sign in with the platform web user. Settings come from `RESOURCE_CONFIG_*`
environment variables or a JSON file, and include the platform's address and instance name, the TLS verification
setting, and the identities of the service, driver, Resource Bridge and bus adapter.

The platform's web service must be configured for the UI: it needs an RSA certificate for HTTPS, a web user, write
access to the configuration store, and an RPC allow-list naming the service and Resource Bridge methods the UI calls.
The repository's README lists each method and what stops working without it. [icmstack](icm-stack.md) performs the
whole set-up, including the UI, in one command.

## Requirements

* Python >= 3.10
* A platform web service with the REST API enabled
* The Interoperability Service, Platform Driver and Resource Bridge agents for the corresponding tabs; the
  Message Bus Adapter for remote topics
