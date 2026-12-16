# NODUS Architecture Proposal — Simple Deployment Model

**Status:** Proposed; awaiting explicit owner approval  
**Scope:** Architecture and deployment design only. Do not treat this as approval to implement.

## 1. Recommendation

Build NODUS as **one system with one React frontend, one backend application, one shared library, and firmware for the devices that need it**.

Energy, Water, Climate, and Automation are features/modules inside the applications, not separate services. Deploy the software modules together as one product. Deploy firmware separately to each physical device, selecting the firmware modules that device needs. Connect devices to the backend using one documented device contract and a single local message broker.

Start on the available Debian PC. Keep the system local-first and avoid microservices, Kubernetes, separate databases per module, or a dynamic plugin system. Add complexity only when a measured product need justifies it.

## 2. Simple system diagram

```mermaid
flowchart LR
  subgraph Site["NODUS site"]
    Devices["Sensor / controller devices<br/>module firmware for each target"]
    Broker["Local MQTT broker"]
    App["NODUS application<br/>React dashboard + backend modules"]
    DB[("One database")]
    User["Browser"]

    Devices <-->|"telemetry, status, commands"| Broker
    Broker <-->|"validated device messages"| App
    App <--> DB
    User <-->|"web UI, API, live updates"| App
  end
  Internet["Internet (optional)"] -. "updates / secured remote access only" .-> Site
```

The diagram shows deployment responsibilities, not a required programming language or container count. The frontend can be built as static files and served by the backend, so the first installation can have one application deployment. The broker and database are supporting services, not separate NODUS modules. Internet access is not required for local monitoring and control.

## 3. What is a module?

- **Functional module:** A product area with domain-specific behavior and screens, such as Energy, Water, Climate, or Automation.
- **Physical device:** A meter, sensor/controller board, gateway, or actuator with a unique identity and one or more capabilities.
- **Firmware target:** A build for a particular device/board. It combines only the firmware modules and hardware drivers needed by that device.

One module can use many devices. One device can report capabilities used by multiple modules. For example, a controller with a temperature sensor, water-meter pulse input, and relay can provide data to Climate and Water and receive an Automation command. The device is registered once; its capabilities and installation assignments connect it to the relevant modules.

Do not create a separate server or React application for each functional module. Do not force different boards to run one universal firmware image.

## 4. Repository layout

```text
.
├── frontend/                 # One React dashboard
│   └── src/
│       ├── app/              # Application shell, navigation, routes
│       ├── features/         # Energy, Water, Climate, Automation, Devices
│       └── shared/           # Reusable UI pieces
├── backend/                  # One backend application
│   └── src/
│       ├── api/              # Dashboard API and live updates
│       ├── devices/          # Registration, capabilities, commands, health
│       ├── measurements/     # Ingestion and historical queries
│       ├── modules/          # Energy, Water, Climate, Automation logic
│       └── infrastructure/   # Database and MQTT adapters
├── shared/                   # One small shared library
│   ├── contracts/            # Message/API definitions
│   └── types/                # IDs, units, common data types
├── firmware/
│   ├── common/               # Small, proven reusable firmware components
│   ├── modules/              # Energy, Water, Climate, Control capabilities
│   └── targets/              # ESP32-C3, other boards, Linux gateways
├── deployment/               # Local deployment and safe example settings
├── scripts/                  # Build, validation, and maintenance tasks
└── docs/
```

The tree is a guide, not a request to create empty folders. `shared/` is the canonical source for cross-component message definitions. Keep domain calculations in `backend/modules/`; only genuinely shared types belong in `shared/`. Firmware targets can use the same schema directly where practical or be checked against it with contract tests.

## 5. How a module is connected

Use the same integration path for each measurement/control module:

1. **Define its contract:** Add the module's metric names, units, quality states, and any commands to `shared/contracts/`.
2. **Implement device support if needed:** Add or reuse a firmware module and select it in each relevant device target. Not every module needs new firmware; a vendor meter or existing gateway may already provide the data.
3. **Register the device:** Assign a unique device identity, credentials, capabilities, and installation/asset location. The server associates each capability with the relevant functional module.
4. **Send and receive messages:** Devices publish measurements and health to the local broker. The backend validates and stores incoming messages. Commands flow back through the broker, and devices report their outcome.
5. **Add backend behavior:** Implement the domain logic in the existing backend module. It consumes validated measurements and publishes well-defined events or query results for other modules.
6. **Add the dashboard feature:** Add screens to the existing React application and use the backend API. No separate frontend deployment is created.
7. **Test and release:** Test message compatibility, module behavior, and hardware integration. Deploy the updated NODUS application as one release; flash/update firmware only on the affected device targets.

Modules should not call each other's private functions or read each other's database tables. For example, Automation uses an Energy-owned reading/event such as “active power is above threshold,” with its timestamp and quality, instead of querying Energy's internal storage. Initially, use simple in-process backend events and APIs; do not add an internal message broker.

### Example device message

```json
{
  "device_id": "site-device-id",
  "capability": "water_pulse_counter",
  "observed_at": "2026-12-16T00:00:00Z",
  "sequence": 42,
  "value": 1234,
  "unit": "pulse",
  "quality": "valid"
}
```

This is an illustration, not a finalized schema. Commands must have a target capability, unique ID, expiry, and an explicit device result. Never treat delivery of a command as proof that an actuator operated.

## 6. Module-by-module deployment and connection

| Module | Device/firmware deployment | Backend and dashboard deployment | How it connects |
|---|---|---|---|
| **Energy** | Flash the selected energy acquisition firmware onto each supported meter/controller target. Keep board drivers and measurement hardware-specific code in the target. | Add Energy calculations, history queries, and screens to the existing backend/frontend. They ship with the whole NODUS application release. | Register meter channels/circuit assignment. The device publishes current measurements and quality through the broker; the backend stores and interprets them. Publish Energy readings/events for dashboards and Automation. |
| **Water** | Flash pulse counting/level sensing only onto devices with the relevant input/sensor; alternatively integrate a supported existing meter/gateway. | Add flow/volume/level handling and Water screens to the existing applications. | Register the meter/level capability and its asset/location. Send pulse counts or supported flow measurements. Backend calculates volume/flow as defined by the meter contract and exposes it to the UI and Automation. |
| **Climate** | Flash the sensor acquisition module on each climate node. A single device may report several locations/sensors if that matches the hardware. | Add climate history and location views to the existing applications. | Register sensor capability and room/location; publish timestamped temperature/humidity measurements and health. Backend stores them and exposes history/current values. |
| **Automation** | No dedicated firmware is required for schedules/rules. Flash actuator/control support on the target device that actually drives a relay or other actuator. Device-local interlocks stay on the device. | Add rule evaluation, schedules, and action status to the existing backend/frontend. | Automation subscribes to approved domain events/queries, evaluates a rule, and sends an authorized expiring command to the target device capability. The device reports accepted/rejected/completed/failed status. |

### What gets deployed when a module changes?

- **Backend or dashboard change:** Build and deploy the single NODUS application. All enabled modules are included; do not install or start an individual module service.
- **Firmware change:** Build the affected hardware targets and update only devices requiring that firmware. A firmware rollout is separate from the backend release.
- **Contract change:** Update the shared definition, compatibility tests, and all affected consumers. Deploy in a compatible order; do not assume every device updates at once.
- **Configuration-only change:** Update the device/module configuration through the authenticated platform path; avoid reflashing if the firmware already supports the capability.
- **New physical device:** Provision identity, register its capabilities and installation assignment, connect it to the site network/broker, then verify telemetry and health in the Devices view.

## 7. Initial installation

Recommended first deployment: one Debian PC on the local network running a single NODUS application, one database, and one MQTT broker. Docker Compose is a practical way to start/stop and upgrade these components together, but it is not a requirement to split the application by module. Keep persistent database data separate from disposable application containers and keep credentials out of the repository.

Initial setup sequence:

1. Install the local application, database, and broker on the Debian host.
2. Create the first administrator and configure device credentials and network access.
3. Build/flash a low-risk sensor target and register its identity/capability.
4. Confirm measurements appear in the backend and dashboard, including timestamps and invalid/stale status.
5. Test restart and network loss; devices must reconnect safely and actuators must follow their defined local safe behavior.
6. Configure backup and test restoring the database before relying on long-term history.

Keep the database and broker inaccessible from the public internet. If remote access becomes necessary, make that a separate, explicitly secured decision. Use TLS and unique device credentials for a product deployment; do not ship shared credentials in firmware.

## 8. Data and safety essentials

Keep four measurement stages distinguishable:

- **Raw:** what the sensor/meter reports, including acquisition details where useful.
- **Calibrated:** a physical value with units and a referenced calibration revision.
- **Derived:** a calculated value with algorithm/version and input provenance.
- **Aggregated:** a time-window summary with explicit interval and method.

Device health and diagnostics (offline, sensor fault, firmware version) are status, not zero-valued measurements. Preserve event time and server receipt time; represent quality and gaps rather than fabricating values. Retention and sampling rates remain decisions to make after requirements and storage capacity are known.

For Energy, a current transformer alone does not provide true active power or energy; use an appropriate isolated metering design and validate against a reference. Never connect mains directly to an ESP board or unisolated ADC. Water measurement choice depends on the installed meter and pipe; test pressure loss and low-flow accuracy before permanent installation. Actuator safe state and local interlocks must be defined per device and hazard; NODUS must not replace certified protection or life-safety systems.

## 9. Keep complexity proportional

Start with a modular backend application, one frontend, one database, one broker, and independently built firmware targets. Avoid separate services per module, distributed internal events, multiple databases, dynamic plugins, Kubernetes, and a generic automation language until a concrete need appears.

If the whole application later becomes too large to release or operate as one unit, split only the proven boundary. Keep the same contracts so a module can move without changing its device or UI integration model.

## 10. Decisions still needed

Before implementation, confirm:

1. Which module and one physical device should be the first end-to-end trial?
2. Which exact Energy measurements are required: current only, active power, power factor, or energy?
3. What water meter, pipe, and well sensors are available at the target site?
4. What sampling rate, accuracy, retention, and acceptable data gaps are needed?
5. Which device targets are required first, and can they support secure credentials and firmware recovery?
6. What must each actuator do when the network/server or its sensor is unavailable?
7. Is remote access required, or is local-network access sufficient?

This proposal remains awaiting explicit owner approval. Do not create application directories, firmware projects, deployment configuration, or install dependencies until approval.
