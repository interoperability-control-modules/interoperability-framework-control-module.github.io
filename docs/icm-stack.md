# icmstack

[Code & Installation Instructions](https://github.com/interoperability-control-modules/icm-stack){ .md-button }

`icmstack` is a single command-line tool that installs, starts and stops the Interoperability Framework: the
platform and its web service, the framework agents, the [configuration UI](configuration-ui.md), a message broker and
the simulated end devices used to test and demonstrate the framework. It replaces the manual set-up of the
platform, agents and UI when you want a working system quickly, and it is the
easiest way to reproduce the [test cases](test-cases.md) on your own machine.

## Quick start

```shell
git clone https://github.com/interoperability-control-modules/icm-stack
pip install ./icm-stack
icmstack doctor          # what this machine has and lacks
icmstack up minimal      # a platform with the UI, from an empty directory
```

`icmstack up` asks for what it needs and starts the components in dependency order. When it finishes, open the UI
address it prints and sign in with the web user you chose.

## Commands

| Command                       | Description                                                                                        |
|-------------------------------|----------------------------------------------------------------------------------------------------|
| `icmstack`                    | A menu of what is installed and running; pick a component or a preset.                             |
| `icmstack up [PRESET]`        | Installs and starts a preset. What already exists is kept, so stopping and starting preserves devices. |
| `icmstack up --fresh [PRESET]`| The same from empty configuration stores: a new set-up rather than a restart (asks first; `-y` agrees). |
| `icmstack down`               | Stops everything of the profile in reverse dependency order.                                       |
| `icmstack status`             | One line per component.                                                                            |
| `icmstack start NAME…` / `stop NAME…` | Starts or stops components, and what they need after asking.                              |
| `icmstack logs NAME [-f]`     | Shows or follows a component's log.                                                                |
| `icmstack doctor`             | Reports the tools and images the machine has and lacks.                                            |
| `icmstack config`             | Shows the recorded answers of the profile.                                                         |
| `icmstack wire`               | Wires the showcase data paths between devices (`wire --list` shows them).                          |

Every input is a question with a default in brackets, and Enter accepts it. Answers are recorded in the profile
(`~/.icmstack/<profile>/answers.toml`) and offered as the default next time. A question can be answered on the command
line (`--instance-name site1`) or in the environment (`ICMSTACK_INSTANCE_NAME`), in which case it is not asked, and
`--yes` takes the default for whatever is still open. Secrets are never stored.

## Presets

| Preset     | Contents                                                                                                   |
|------------|------------------------------------------------------------------------------------------------------------|
| `minimal`  | Platform, web service, platform driver, Interoperability Service, the UI and one fake device, registered.   |
| `demo`     | `minimal` plus the [Resource Bridge](resource-bridge.md), the [Message Bus Adapter](message-bus-adapter.md), an MQTT broker, a SunSpec device and an OpenFMB party. The SunSpec device's readings are wired to an OpenFMB profile on the broker, and the OpenFMB controls back. |
| `matrix`   | `demo` plus the container devices in both roles (client and server), with every showcase path wired.       |
| `showroom` | Everything running and nothing registered, so a demonstration starts from the Devices tab of the UI.        |
| `ui-dev`   | The UI against its built-in fake platform, with no platform at all.                                         |

## Components

* **Framework:** `platform`, `web`, and the agents `driver`, `interop`, `resource-bridge`, `bus-adapter`, `rtc`
  and `scheduler`, plus `ui` and `broker`.
* **Simulated end devices:** the pure-Python `sunspec-device`, `modbus-sim`, `openfmb-party` and `fake-device`, and
  the container devices `dnp3-outstation` and `dnp3-master` (the reference binaries of the IEEE 1815.2 test tool) and
  `sep2-server` and `sep2-client` (Go implementations of IEEE 2030.5). Each registers itself with the platform. The
  two parties that need a device the platform serves (`dnp3-master`, `sep2-client`) are started with `icmstack start`
  when a path needs them. See [Test Cases](test-cases.md#simulated-end-devices).

## Agent sources

By default the agents are installed from PyPI. `--agent-source checkout` installs them from working copies instead,
which is the mode for developing the framework itself.
