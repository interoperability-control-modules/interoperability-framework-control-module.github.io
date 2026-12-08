# Message Bus Adapters

[Code & Installation Instructions](https://github.com/interoperability-control-modules/message-bus-adapter){ .md-button }

The Message Bus Adapter is an agent of the framework platform that relays data between the internal framework message bus and a
foreign message bus, such as an OpenFMB bus running on [MQTT](mqtt.md) or [NATS](nats.md). It is the component that
allows the [Interoperability Service](interoperability-service.md) and the control agents to exchange data with
devices and applications that live on an external publish/subscribe bus, as shown on the
[OpenFMB Integration](openfmb.md) page.

The adapter itself is bus-agnostic. The connection to a specific bus technology is provided by a **protocol proxy**,
a separate process managed by the adapter through the `protocol-proxy` library. Two proxy implementations are
currently available:

| Bus  | Protocol proxy                                                                          | Client library |
|------|-----------------------------------------------------------------------------------------|----------------|
| MQTT | [lib-protocol-proxy-mqtt](https://github.com/interoperability-control-modules/lib-protocol-proxy-mqtt) | paho-mqtt      |
| NATS | [lib-protocol-proxy-nats](https://github.com/interoperability-control-modules/lib-protocol-proxy-nats) | nats-py        |

## How it works

The adapter starts a protocol proxy manager for the configured `bus_type` and launches one proxy process per remote
broker. The remote bus's topics exist on the framework's own bus under the same names. A topic carries the JSON form
of the alias format registered for it, with message headers that identify the encoding and the OpenFMB message type,
and the adapter only re-serialises:

* **Remote to local.** When a proxy receives a message from the remote bus, it forwards it to the adapter. The adapter
  looks up the alias registered as exactly that topic in the [Interoperability Service](interoperability-service.md),
  decodes the payload with the alias's encoding (JSON or protobuf), and republishes it on the same topic on the
  framework bus. Topics that are not registered exactly are dropped rather than matched by prefix.
* **Local to remote.** Topics listed in `local_subscriptions` are served for as long as the adapter runs: any
  publication on them by another agent is encoded as the alias declares and sent to the remote bus. Neither MQTT nor
  NATS tells a publisher who is listening, so the topics are declared rather than discovered.

The translation between a device's own data and the OpenFMB profile on the bus is done by the
[Resource Bridge](resource-bridge.md), which has an OpenFMB profile topic as one end of a bridge, or by any other
OpenFMB-aware agent. The adapter itself contains no protocol-specific mapping logic. Earlier versions also
transformed and wrote devices in a "translate" mode; that mode was removed in favour of the Resource Bridge.

## Interface

The adapter runs with the VIP identity `platform.bus_adapter` and exports the following RPC methods for local agents:

| Method                                           | Description                                                                                                                     |
|--------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| `list_remotes()`                                 | Returns the `unique_remote_id` of every configured remote bus.                                                                   |
| `subscribe(unique_remote_id, topics)`            | Instructs the proxy identified by `unique_remote_id` to subscribe to the given topics (or subjects) on the remote bus. Messages received on those topics are relayed to the local bus as described above. |
| `publish(unique_remote_id, topic, payload)`      | Publishes a JSON-serializable payload to a topic on the remote bus through the identified proxy.                                  |

Payloads cross the link between adapter and proxy in a JSON envelope. Binary (protobuf) payloads are hex-encoded
on that link and published as raw bytes on the remote bus.

A `unique_remote_id` is `[bus_type, name]` when the adapter entry has a `name`, otherwise `[bus_type, host, port]`
for MQTT and `[bus_type, servers]` for NATS. Only remotes present in the configuration can be addressed.

## Configuration

The adapter is configured with a JSON document specifying the bus type and a list of remote bus connections. For an
MQTT bus:

```json
{
  "bus_type": "mqtt",
  "proxy_registration_timeout": 30,
  "adapters": [
    {"name": "site_broker", "host": "broker.example.org", "port": 1883},
    {"host": "10.0.0.5", "port": 8883, "keepalive": 30}
  ]
}
```

| Parameter                    | Required | Type   | Default | Description                                                                                         |
|------------------------------|----------|--------|---------|-----------------------------------------------------------------------------------------------------|
| `bus_type`                   | true     | string |         | Type of the foreign bus, `mqtt` or `nats`. Resolved to the plugin `protocol_proxy.protocol.<bus_type>`. |
| `adapters`                   | true     | list   |         | One entry per remote broker. Every field except `name` is passed to the proxy process as a command line argument, so the fields must match the proxy's parameters; see [MQTT](mqtt.md) and [NATS](nats.md). Fields left unset are not sent, so the proxy's own defaults apply. |
| `adapters[].name`            | false    | string |         | Optional handle used to form the `unique_remote_id`.                                                |
| `adapters[].local_subscriptions` | false | list   |         | Remote topics served from local data, as described above. Not passed to the proxy.                  |
| `adapters[].remote_subscriptions` | false | list  |         | Topics the proxy subscribes to on the remote bus as soon as it is up, equivalent to calling `subscribe` at start-up. Exact topics are preferred; wildcard entries are accepted with a warning. |
| `definitions`                | false    | object |         | Remote topic to a resource declared in this configuration instead of resolved through the service.   |
| `proxy_registration_timeout` | false    | number | `30`    | Seconds to wait for a newly launched proxy process to register with the adapter.                    |

A proxy is launched for every configured adapter when the configuration is loaded, and the adapter stays idle with a
warning until a `bus_type` is configured. Changing `bus_type` at runtime is not supported; restart the agent instead.

Store the configuration in the platform's configuration store, or edit it from the [Bridges tab of the configuration UI](configuration-ui.md).

## Requirements

* Python >= 3.10
* The platform core, version 2.0.0rc30 or later
* `protocol-proxy` >= 2.0.0rc1 and at least one protocol proxy implementation ([MQTT](mqtt.md) or [NATS](nats.md))
* A running [Interoperability Service](interoperability-service.md) for topic resolution
* `icm-lib-resources` with its `openfmb` extra when any alias uses protobuf encoding

## Installation

[icmstack](icm-stack.md) installs and starts the adapter together with a broker (`icmstack start bus-adapter`). To install it by hand, install the protocol proxy for the bus you intend to use,

```shell
pip install git+https://github.com/interoperability-control-modules/lib-protocol-proxy-mqtt   # or lib-protocol-proxy-nats
```

then install the `message-bus-adapter` package into the platform's environment and start it as an agent with the identity `platform.bus_adapter`. Its state is shown on the **Agents** tab of the [configuration UI](configuration-ui.md) and by `icmstack status`.
