# NODUS System Architecture Proposal

**Status:** Proposed — review and explicit owner approval required before implementation  
**Scope:** Initial product architecture and development foundation  
**Date:** 2026-12-15

This document is a design proposal, not an implementation specification. It distinguishes information supplied by the product owner from provisional assumptions and recommendations. Hardware selection, electrical installation, radio performance, and metering accuracy must be validated against the actual site and applicable local regulations before deployment.

## 1. Executive summary

Start NODUS as a **local-first, single-site system** with independently deployable edge devices and a **modular-monolith server**. Use MQTT for device telemetry and commands, a versioned message contract, PostgreSQL for configuration and historical measurements, a REST API plus server-sent events (SSE) for the web application, and Docker Compose on the available Debian PC for initial deployment.

Use the ESP32-C3 for simple connected sensor/control nodes where its I/O, radio, and memory are sufficient. Select measurement front ends for the measurement and safety requirements rather than assuming an ADS1115 is suitable for every signal. Prefer reading the household's existing water meter pulse output, where available; otherwise compare a properly installed inline meter against a site-tested clamp-on ultrasonic meter. Do not trade safety or metering quality for uniform hardware.

Keep domain logic organized by functional module inside the server and frontend, while sharing transport, identity, persistence, and UI infrastructure. Devices should continue safe local behavior when the server or internet is unavailable. Do not begin implementation until the owner has reviewed and explicitly approved this proposal and its unresolved decisions.

## 2. Requirements analysis

### 2.1 Confirmed from the product brief

| Area | Confirmed requirement or constraint |
|---|---|
| Product | A modular system that connects physical infrastructure to software and may evolve into a commercial product. |
| Functional scope | Energy, water, climate, and automation/control are planned; new functional modules should be possible later. |
| Measurements | Collect and retain historical readings, visualize current and historical data, and eventually identify abnormal conditions. |
| Hardware candidates | ESP32-C3, ESP8266, Raspberry Pi, ADS1115, SCT-013-000, and W5500 have been considered; none is a mandatory final selection. |
| Development | PlatformIO is preferred for firmware. Debian PC, Raspberry Pi, Linux, GitHub, VS Code, and the listed programming technologies are available. |
| Product qualities | Maintainability, reliability, interoperability, security, expandability, ease of installation, local operation, and incremental development matter. |
| Water constraint | Total household water monitoring should ideally avoid meaningful flow restriction and unnecessary pressure loss. |
| Safety | Electrical measurement and control must account for isolation, protection, and safe installation; no unsafe direct mains connection is acceptable. |
| Repository | The eventual repository organization must support module independence, shared infrastructure, clear domain ownership, and future contributors. |
| Delivery boundary | This task is architecture research/design only. No application or firmware source code, framework setup, or proposed directory structure implementation is in scope. |

### 2.2 Functional requirements

1. Ingest measurements from identified devices, preserving the measurement time, unit, quality, and source.
2. Provide device registration/configuration and a way to identify disconnected or unhealthy devices.
3. Store measurements for historical queries and expose them to a unified dashboard.
4. Support module-specific views and settings without fragmenting the overall user experience.
5. Dispatch authorized commands to actuators, report their outcomes, and keep safety-critical behavior local.
6. Permit future functional modules to add their own concepts and behavior through explicit contracts.
7. Support local installation and operation without a dependency on an external cloud service.

### 2.3 Non-functional requirements

- **Safety:** Hardware and firmware must fail to a documented safe state; measurement circuits must be appropriately isolated and protected.
- **Reliability:** A network or server outage must not cause uncontrolled actuation or lose all device operation.
- **Security:** Authenticate devices and users, restrict authorization, protect credentials, and update firmware securely.
- **Data integrity:** Clearly distinguish device event time from server receipt time and represent invalid, estimated, or missing measurements.
- **Maintainability:** Keep domain rules understandable and testable; avoid introducing distributed services before deployment needs demand them.
- **Extensibility:** Define stable versioned device and application contracts; avoid requiring every module to use identical sensors or controllers.
- **Installability:** Keep the initial deployment small enough for a single-site PC and provide recoverable configuration and backup.
- **Interoperability:** Prefer documented protocols and portable data formats at component boundaries.

### 2.4 Constraints, assumptions, and recommendations

**Known constraints:** The listed hardware is available for experimentation, the server host is not finalized, and the brief prefers PlatformIO. It does not specify the installation site, sensor ranges, accuracy targets, retention period, user count, or regulatory jurisdiction.

**Provisional assumptions (to confirm):**

- The first deployment serves one building/site and a small number of trusted household users.
- Devices and server can communicate over a managed local IP network.
- The Debian PC can run continuously and be protected by a UPS if continuity is important.
- Initial use does not require cloud access, multi-site tenancy, or a safety-certified control system.
- The owner can arrange qualified electrical/plumbing installation where required.

**Recommendations:** Treat these assumptions as boundaries for the first release, not guarantees. Define accuracy, retention, availability, environmental, and recovery targets before choosing final sensors or sizing storage. NODUS must not be the sole safety mechanism for life-safety systems, water shutoff, or mains electrical protection.

## 3. Risks and validation needs

| Risk / uncertainty | Why it matters | Validation / mitigation |
|---|---|---|
| Candidate current transformer and ADC do not meet accuracy or sampling needs | Power, energy, phase, waveform, and safety requirements differ; an ADC intended for slow sensors may not provide suitable isolated metering performance. | Define required accuracy and channels. Prototype against a reference meter. Select a purpose-built isolated metering front end or certified meter where appropriate. |
| Mains exposure in prototypes | Incorrect burdening, isolation, enclosure, creepage, or installation can cause fire, shock, or equipment damage. | Do not connect mains to development-board inputs. Use isolated measurement modules, appropriate fusing/enclosures, and qualified installation under applicable standards. |
| Household water meter has no accessible pulse output | This affects the practical non-invasive option and may require utility approval or plumbing work. | Inspect the installed meter and permission requirements first; test pulse counting and low-flow behavior. |
| Clamp-on flow meter does not work on actual pipe | Material, diameter, wall thickness, fluid, straight-run, air, and mounting conditions affect acoustic measurement. | Require a vendor/site trial over realistic flow conditions before basing the product on it. |
| Inline flow meter adds pressure loss or has low-flow error | Could conflict with household-flow and leak-detection goals. | Compare pressure loss, minimum flow, accuracy, fouling, service life, and installation cost; obtain plumbing approval. |
| Wireless coverage or interference is poor | Lost telemetry and delayed commands undermine reliability. | Survey the site; prefer Ethernet for fixed/critical nodes where practical and retain local control during outages. |
| Device clock is wrong after outage | Historical order and interval calculations can be misleading. | Maintain server receipt time, use synchronized device time where possible, monitor clock quality, and avoid presenting unsynchronized time as precise. |
| Flash wear or power loss corrupts local buffering/configuration | Frequent writes and abrupt outages can damage data or configuration. | Bound queues, batch writes, use atomic configuration updates, and determine whether local buffering is needed after defining outage targets. |
| A future service split is premature | Increases deployment and operational burden for a single-site product. | Begin with module boundaries in one process; split only on demonstrated scaling, ownership, isolation, or availability needs. |
| Product/compliance requirements are not yet known | Commercial deployment can impose radio, electrical, privacy, and update obligations. | Identify target jurisdictions and certification pathway before hardware is frozen or productized. |

## 4. Architecture alternatives and decisions

### 4.1 Repository and backend boundaries

| Option | Advantages | Disadvantages |
|---|---|---|
| Separate repository/service per module | Independent releases and technology choices. | Duplicated contracts and tooling; more version coordination and deployment burden; weak fit for the current single-site scale. |
| Monorepo, strongly modular server application | Shared contracts and tooling; one deployment; domain ownership remains explicit; easier end-to-end changes. | Requires disciplined module boundaries and CI ownership as contributors grow. |
| Microservices in a monorepo | Independent processes and scaling. | Network failures, service discovery, migrations, observability, and deployment become product features before a need is established. |

**Recommendation:** Use a monorepo and a modular monolith for the initial backend. Give each domain a clear internal boundary and prohibit cross-domain database table ownership. Modules interact through application interfaces/events rather than reaching into each other's internals. Keep the ingestion worker and API logically separate in code; run them as separate processes only if operational or scaling evidence warrants it.

### 4.2 Device transport and network

| Option | Advantages | Disadvantages |
|---|---|---|
| HTTP polling/posts | Familiar and easy to debug; fits request/response configuration. | Repeated connections/polling; less natural for many asynchronous publishers and device commands. |
| MQTT broker | Lightweight publish/subscribe; decouples devices from backend consumers; QoS and last-will support help with constrained nodes. | Requires broker operation, topic policy, lifecycle handling, and understanding that QoS is not end-to-end exactly-once delivery. |
| Direct WebSockets/UDP | Can suit a tightly controlled real-time stream or low-overhead local protocol. | Adds custom lifecycle, delivery, and security behavior; unsuitable as the general telemetry foundation here. |
| RS-485 field bus | Long cable runs and robust multidrop wiring with suitable transceivers. | Requires wired installation, bus design/termination, and a higher-level protocol; not a universal substitute for IP. |

**Recommendation:** MQTT over TLS is the device telemetry and command transport. HTTP/REST is for user-facing and administrative request/response APIs, not a second device telemetry protocol. Use Ethernet for fixed high-value devices where practical; Wi-Fi is acceptable for low-bandwidth sensor nodes after site validation. Use RS-485 only for installations that benefit from wired multidrop or long runs, terminated at a gateway that exposes a documented NODUS application contract. Keep UART/I2C/SPI as local board/peripheral buses, not building-wide networking.

### 4.3 Measurement hardware

- **Energy:** An SCT-013-000 is a current transformer, not a complete energy meter. Its current output requires the specified burden and a safe, correctly biased/conditioned measurement circuit. Current alone does not establish true active power or energy; voltage waveform and phase are needed for meaningful active-power measurement. An ADS1115 may suit slow or lower-bandwidth inputs but should not be assumed adequate for waveform sampling, phase accuracy, simultaneous channels, or safety isolation. Evaluate a purpose-built metering IC/module or certified metering device for accuracy and isolation requirements. Clamp installation must not expose conductors or compromise an electrical enclosure.
- **Water:** First investigate non-invasive reading of an existing meter's pulse/reed output; this typically adds no hydraulic restriction, if the meter and access permit it. If unavailable, a clamp-on ultrasonic meter avoids cutting the pipe and pressure loss but has installation and pipe compatibility constraints and must be site-tested. An inline turbine/hall or ultrasonic meter can provide practical pulse/flow data but introduces pressure loss, maintenance, and plumbing work; assess minimum flow and fouling. Do not represent any option as universally accurate.
- **Well level:** Compare a protected hydrostatic pressure transducer with an overhead ultrasonic sensor based on well geometry, condensation/submersion, cable run, calibration, and maintenance. Provide over-range and sensor-fault states.
- **Climate:** Choose digital sensors with documented accuracy, environmental limits, and appropriate enclosure/placement. Do not put indoor humidity/temperature sensors in direct sun, drafts, or an enclosure that biases readings.
- **Controller:** ESP32-C3 is a reasonable default for new Wi-Fi sensor nodes if its pins, memory, timing, and radio satisfy the module. ESP8266 can remain useful for experiments or existing devices but should not constrain new capabilities. Raspberry Pi is a Linux computer suited to gateway/compute tasks, not a default low-power sensor node. W5500 can add wired Ethernet where power and board integration justify it.

### 4.4 Persistence and time-series options

| Option | Advantages | Disadvantages |
|---|---|---|
| PostgreSQL with ordinary indexed measurement tables | One database technology for device/configuration and history; transactions, constraints, backup tooling, portable SQL. | Requires partition/retention planning at higher ingest volume; high-frequency large-scale queries need tuning. |
| PostgreSQL plus a time-series extension | Adds time-bucket/retention/compression features while retaining SQL ecosystem. | Extension and version compatibility become deployment/backup concerns. |
| Separate time-series database | Can offer specialized ingestion and retention behavior. | Adds another service, data consistency/backup concerns, and duplicated operations. |

**Recommendation:** Start with PostgreSQL and a measurement schema indexed/partitioned by time and device only when actual volume makes it necessary. Measure ingest and query load before adding an extension or separate database. Use UTC timestamps and explicit units. Establish retention and export requirements before production; do not silently discard raw data.

## 5. Proposed system

### 5.1 High-level architecture

```mermaid
flowchart LR
  subgraph Site["NODUS site — local-first"]
    Sensors["Sensors and meters"]
    Nodes["NODUS edge nodes<br/>ESP32-C3 / selected alternatives"]
    Gateway["Optional protocol gateway<br/>RS-485 / legacy devices"]
    Broker["MQTT broker<br/>TLS + device identities"]
    Ingest["Ingestion and domain application<br/>modular monolith"]
    DB[("PostgreSQL<br/>configuration + measurements")]
    API["REST API + SSE"]
    Web["NODUS web dashboard"]
    Ops["Backup, logs, health checks"]

    Sensors --> Nodes
    Sensors --> Gateway
    Nodes -->|"MQTT telemetry / commands"| Broker
    Gateway -->|"MQTT"| Broker
    Broker --> Ingest
    Ingest --> DB
    API <--> DB
    API --> Web
    Ops -.-> Broker
    Ops -.-> Ingest
    Ops -.-> DB
  end
  User["User on local network"] --> Web
  Internet["Internet (optional)"] -. "updates / optional remote access" .-> Site
```

The broker, application, database, and UI can run on the Debian PC initially. The diagram shows logical responsibilities, not a requirement for separate containers or processes. Keep the core usable on the local network without the internet. Remote access, if later required, should use a deliberately designed VPN or secure gateway rather than exposing the broker or database to the public internet.

### 5.2 Hardware architecture

```mermaid
flowchart TB
  subgraph Field["Field device"]
    Supply["Protected, appropriately rated supply"]
    MCU["Controller + unique device identity"]
    FrontEnd["Signal conditioning / isolated metering front end"]
    CT["Current transformer or selected meter"]
    Water["Water meter pulse / validated clamp-on / inline meter"]
    Climate["Temperature / humidity sensor"]
    Actuator["Isolated driver + protected actuator output"]
    Supply --> MCU
    CT --> FrontEnd --> MCU
    Water --> MCU
    Climate --> MCU
    MCU --> Actuator
  end
  MCU -->|"Wi-Fi or Ethernet"| LAN["Managed local network"]
  BusDevice["RS-485 field device"] --> Gateway["Isolated RS-485 gateway"]
  Gateway --> LAN
```

Use modular sensor interfaces and explicit device capability/configuration metadata rather than assuming every board has the same ADC, pins, or sensors. Define a hardware abstraction only around stable needs such as sensor reading, clock, storage, network, and safe output control. Keep board-specific pin mapping and driver details in platform-specific code when implementation begins. Provide a unique immutable device identifier independent of IP address; a printed QR/label can map the identifier to installation and provisioning records.

Power supplies, enclosures, fusing, transient protection, isolation, creepage/clearance, environmental sealing, and actuator ratings are design requirements to validate, not details to infer from a development board. Never connect mains voltage directly to an ESP board or unisolated ADC. Use appropriate certified measurement/isolating equipment and qualified installation.

### 5.3 Network topology and offline behavior

```mermaid
flowchart LR
  Router["Router / firewall"]
  VLAN["NODUS device network<br/>Wi-Fi SSID or wired VLAN"]
  Server["Local Debian server"]
  Admin["Trusted user network"]
  WAN["WAN / Internet (optional)"]

  Router --> VLAN
  Router --> Admin
  Router --> WAN
  VLAN -->|"MQTT TLS; DNS/NTP as needed"| Server
  Admin -->|"HTTPS dashboard/API"| Server
  WAN -. "outbound updates only by default" .-> Server
```

Use DHCP reservations or managed addressing where useful, but do not use the IP address as identity. The broker and database should not be exposed outside the site network. Device discovery should use pre-provisioned identity and broker configuration, not unauthenticated automatic enrollment. Network segmentation is recommended where the router supports it: devices should reach only required NODUS and infrastructure endpoints; users should reach the dashboard; administration access should be restricted.

When disconnected from the broker/server, a device should:

- Keep safety-relevant rules and interlocks local; never wait for cloud/server approval to enter a safe state.
- Report the outage through local indicators/logs if available and reconnect with bounded backoff.
- Buffer a bounded amount of non-critical telemetry only if outage recovery requirements justify flash use; include original timestamps and mark queue overflow/data gaps.
- Not replay expired commands. Actuators should reach a documented local safe state after loss of control communications, unless the hazard analysis requires a different state.

MQTT QoS 1 can deliver at least once within its protocol context, so consumers must tolerate duplicate messages. A QoS acknowledgement does not prove that the database transaction committed or a physical command completed.

### 5.4 Communication contract

Use a documented, versioned JSON payload initially. Consider a compact encoding only if measured bandwidth or memory requires it. All published payloads should include schema version and stable identifiers. Store both event time (device observation time) and server receipt time; track time quality when device time cannot be trusted.

Example telemetry envelope:

```json
{
  "schema_version": 1,
  "message_id": "unique-message-id",
  "device_id": "provisioned-device-id",
  "module": "climate",
  "observed_at": "2026-12-15T12:00:00Z",
  "sequence": 428,
  "measurements": [
    {
      "metric": "air_temperature",
      "value": 21.7,
      "unit": "Cel",
      "quality": "valid"
    }
  ]
}
```

The example is illustrative, not a finalized schema. Keep units machine-readable and consistent; define allowed metrics, units, ranges, quality values, timestamp rules, and compatibility policy in a contract before firmware integration. Preserve unknown optional fields where feasible; reject or quarantine malformed/unsupported messages with bounded diagnostics. Use explicit calibration metadata and record calibration changes rather than rewriting the meaning of historical data.

Suggested topic shape (exact names and ACL rules are an approval decision):

```text
nodus/v1/devices/{device_id}/telemetry
nodus/v1/devices/{device_id}/state
nodus/v1/devices/{device_id}/availability
nodus/v1/devices/{device_id}/commands
nodus/v1/devices/{device_id}/command-results
```

- Publish state/availability with a broker last-will and a defined online signal; last-will is connectivity evidence, not proof that sensors are healthy.
- Use retained messages only for explicitly current state/configuration where stale replay is safe. Do not retain actuator commands.
- Commands should carry a unique command ID, issue/expiry time, target, requested operation, and correlation ID. Devices must validate authorization and expiry, reject duplicates or unsafe values, and publish an acknowledgement/result with the same IDs. The server must distinguish accepted, executed, rejected, timed out, and unknown outcomes.
- Device configuration should be versioned and applied atomically. Report the applied configuration version. Firmware updates should use a separate authenticated update process and signed images where supported.
- QoS 0 may be suitable for replaceable high-rate samples; QoS 1 for important telemetry and command/result messages. Select per message after failure behavior is specified. Do not promise exactly-once physical actions.

### 5.5 Firmware architecture

Organize firmware by **device product/board and reusable components**, with module behavior kept in distinct drivers or features:

```text
firmware/
  devices/
    <device-family>/
      platformio.ini
      src/
      test/
  components/
    communication/
    device_identity/
    configuration/
    diagnostics/
    sensors/
    safe_outputs/
```

This is a proposal for a future repository, not a directory creation request. Avoid a single universal firmware binary if device hardware differs. Reuse tested components where behavior is genuinely shared; do not force all devices into an abstraction that hides hardware timing or safety constraints.

Firmware responsibilities:

- Board support and hardware abstraction; sensor/actuator drivers with explicit units, calibration, and error states.
- Configuration validation, persistence with atomic update/recovery behavior, and identity/provisioning.
- Telemetry serialization matching the versioned contract.
- MQTT connection, reconnect/backoff, watchdog/health diagnostics, and bounded buffering.
- Local safety interlocks and documented startup, communication-loss, brownout, and sensor-failure behavior.
- Structured logs with severity and device context; avoid logging credentials or sensitive values.
- OTA only after a threat model and recovery plan exist: authenticated transport, signed image verification where supported, anti-rollback policy as appropriate, staged rollout, and recoverable boot partition.

PlatformIO is a reasonable development/build environment given the stated preference, but production libraries and board support must be evaluated for maintenance, license, security update cadence, and reproducible builds. Keep board-specific pin assignments and secrets out of shared defaults.

### 5.6 Backend architecture and data

Use a modular monolith with the following logical modules:

- **Device management:** Inventory, identity, capabilities, provisioning status, health, firmware/configuration version.
- **Ingestion:** MQTT subscription, schema validation, deduplication by message/device sequence where available, timestamp normalization, and durable persistence.
- **Measurements:** Common measurement metadata and query interface; domain-specific validation/calibration remains owned by the relevant module.
- **Energy, water, climate:** Metric definitions, domain calculations, alerts/threshold rules, and module-specific application services.
- **Automation:** Rule evaluation and scheduling; emits bounded, authorized commands through the device-command interface. It does not own device drivers or bypass actuator safety.
- **Identity/access:** User authentication, roles, permissions, audit trail for control/configuration actions.
- **API/realtime:** REST endpoints and SSE streams; server is the authorization point for user-facing actions.

Do not treat all measurements as an untyped `{key,value}` bag. Use a shared envelope and registry of metric identity/unit/quality, with domain-owned interpretation and calibration. Store raw observations and calculated values distinctly; record the algorithm/version and input provenance for derived energy, consumption, or anomaly results. A single append-oriented measurement table or partitioned equivalent is appropriate initially, alongside relational device/configuration tables. Define retention, export, and deletion policy before production.

Suggested flow: validate device identity and payload → validate schema and bounds → attach server receipt time and quality metadata → persist transactionally → emit application event → serve authorized query/stream. On persistence failure, do not acknowledge application-level durable processing; provide bounded retry/queue behavior and operational visibility. Deduplication must be idempotent and use a defined key; MQTT delivery alone is not a deduplication strategy.

### 5.7 API and frontend

**API:** Use versioned REST endpoints for device inventory, configuration, historical data, alerts, and command requests. Require authentication and authorization on every protected endpoint. Validate input, bound query ranges/page sizes, and audit control/configuration changes. Do not expose broker credentials or make browsers connect directly to MQTT in the initial design.

**Realtime:** Use SSE for server-to-browser updates where the dashboard primarily receives updates. It is simpler than a bidirectional WebSocket and works with the API's user authorization. If later UI workflows require high-volume bidirectional interaction, evaluate WebSockets then. Realtime notifications should not replace persisted history; clients can reconnect and refresh through REST.

**Frontend:** A single web application with shared navigation, design system, authentication, device status, and chart components. Organize module screens and domain-specific visualizations by feature (Energy, Water, Climate, Automation), consuming stable API contracts. Keep units, time zones, missing intervals, and estimated/invalid quality visible. Provide responsive layouts and accessible status/action controls. A command UI should show pending/result states and confirmation for consequential actions; an online indicator alone must not imply that a physical actuator operated.

React with TypeScript is a reasonable fit given the available skills, but the decision can be revisited before implementation. Favor a browser dashboard first; separate mobile or native applications are not currently justified.

### 5.8 Identity, security, and reliability

- **Device identity:** Unique per-device credentials/certificates, scoped broker ACLs restricting each node to its own topics, revocation/re-provisioning procedure, and no shared production password across a fleet. Factory/development credentials must not become production defaults.
- **Enrollment:** Explicit local provisioning (for example, installer-assisted device claim and credential issuance). Do not permit unauthenticated self-registration on the LAN.
- **Transport:** TLS for MQTT and HTTPS for browser/API access. Secure and rotate the site's internal CA/credentials; plan behavior for certificate expiry and clock skew.
- **Users:** Local operation must not require an external identity provider. Define administrator/operator/reader roles, protect session credentials, and audit privileged actions. Optional remote access must not weaken local policy.
- **Network:** No direct public exposure of MQTT, PostgreSQL, or administrative interfaces. Use firewall rules and least-privilege service accounts.
- **Updates:** Verify firmware authenticity, retain a recovery path, track installed versions, and define vulnerability response/patching before commercialization.
- **Commands:** Authorization, validation, expiry, idempotency, audit, and explicit result state. A broker connection is not user authorization.
- **Data:** Minimize personal data, protect backups, define retention and access policy, and avoid placing credentials or sensitive household data in logs.
- **Reliability:** Health checks should cover device connectivity, ingestion lag, database capacity, clock status, storage/backup age, and failed updates. Alert on data gaps without interpreting them automatically as zero consumption.
- **Power/recovery:** Use a UPS if server continuity matters; configure database recovery and startup ordering. Devices need brownout behavior and must not energize an actuator unexpectedly after reboot.

The product should not replace certified electrical protection, fire/security alarms, or professionally designed safety controls. Applicable electrical, plumbing, radio, privacy, and product regulations vary by jurisdiction; a qualified engineer must determine the required standards and certification path.

## 6. Repository proposal

Start with one monorepo. The following is a **proposed future structure**, not a request to create it as part of this design task:

```text
.
├── docs/
│   ├── architecture/
│   │   ├── proposal.md
│   │   └── adr/
│   ├── contracts/
│   ├── hardware/
│   ├── operations/
│   └── safety/
├── firmware/
│   ├── devices/
│   │   └── <device-family>/
│   └── components/
├── backend/
│   ├── app/
│   ├── modules/
│   │   ├── devices/
│   │   ├── energy/
│   │   ├── water/
│   │   ├── climate/
│   │   └── automation/
│   ├── adapters/
│   │   ├── mqtt/
│   │   ├── postgres/
│   │   └── identity/
│   └── tests/
├── frontend/
│   ├── app/
│   ├── shared/
│   └── features/
│       ├── devices/
│       ├── energy/
│       ├── water/
│       ├── climate/
│       └── automation/
├── contracts/
│   ├── telemetry/
│   ├── commands/
│   └── api/
├── infrastructure/
│   ├── compose/
│   ├── config-examples/
│   └── monitoring/
└── tools/
```

Responsibilities:

- `docs/`: architecture, decisions, safety notes, hardware validation records, protocol contracts, and operations guides.
- `firmware/devices/`: independently buildable firmware targets tied to a board/device family; `components/` contains carefully scoped reusable firmware building blocks.
- `backend/modules/`: domain-owned logic and tests. Modules depend inward on defined interfaces and do not write each other's tables.
- `backend/adapters/`: transport and persistence details. MQTT/PostgreSQL libraries stay outside domain rules.
- `frontend/features/`: module-owned screens and interactions; `shared/` contains common visual components and API/auth primitives, not module-specific business rules.
- `contracts/`: versioned, reviewable payload/API definitions shared by producers and consumers. Contract changes should include compatibility and migration notes.
- `infrastructure/`: local deployment and operational configuration, with examples free of secrets. Secrets are injected at deployment, not committed.
- `tools/`: only maintained project tooling that has a clear owner; avoid miscellaneous scripts that become undocumented dependencies.

Each module owns its domain terms, validation, and UI composition. Shared infrastructure owns identity, transport, common measurement envelope, storage primitives, and common UI shell. A module should integrate through versioned contracts or backend interfaces, not direct database access or undocumented MQTT topics. Add a new module by documenting its metrics/commands, defining the contract, implementing its domain adapter and feature UI, and adding contract/integration tests; it should not require a separate service by default.

## 7. Development and deployment approach

### 7.1 Initial deployment

For the first local installation, a Debian PC running Docker Compose is the simplest deployable baseline: MQTT broker, backend application (and ingestion worker as appropriate), PostgreSQL, frontend/reverse proxy, and optional monitoring/backup services. Raspberry Pi remains suitable for a protocol gateway or low-resource edge role after benchmarking; it is not automatically preferable to the existing PC as the first database host.

Use persistent database volumes, explicit startup/health checks, pinned and reviewed container versions, restricted network bindings, and a documented upgrade/rollback procedure. Keep configuration in environment/deployment files and credentials in an external secret store or protected host files; commit only non-secret examples. Docker Compose is a deployment convenience, not a security boundary by itself.

Back up database data and configuration to a separate protected destination on a scheduled basis. Encrypt off-host backups if they contain sensitive household information. Test restore regularly; a backup that has never been restored is not a verified recovery plan. Define acceptable recovery point/time before determining backup frequency and UPS sizing.

### 7.2 Observability

Use structured logs with timestamp, component, severity, correlation/device ID, and no secrets. Expose health/metrics for broker connections, ingest backlog/failures, DB capacity, API errors/latency, connected-device age, and backup age. Start with local dashboards/log rotation and alerts suitable for one site; do not introduce a monitoring stack whose upkeep exceeds the product. Record data gaps and sensor faults explicitly.

## 8. Implementation roadmap

The phases are ordered by dependency. Each phase should end with a review and an explicit acceptance decision before expanding scope.

1. **Resolve product and site requirements**
   - Decide installation/site count, initial users, accuracy and sampling targets, retention, availability/recovery targets, control hazards, and jurisdiction.
   - Inspect water-meter access and electrical measurement installation constraints.
   - Output: accepted requirements and risk register.
2. **Approve architecture and contracts**
   - Review this proposal; confirm initial module, device identity/provisioning, topic policy, payload/version strategy, authentication model, and data retention.
   - Output: approved architecture and first ADRs.
3. **Prove one climate telemetry path**
   - Select one low-risk sensor/node; validate readings against a reference, device provisioning, MQTT TLS/ACLs, schema validation, persistence, and dashboard visualization.
   - Test duplicate delivery, clock loss, broker/server outage, restart, and data gaps.
4. **Establish local deployment and operations**
   - Package broker, application, database, and UI for a single site; document upgrades, secrets, health checks, backup, restore, and rollback.
   - Verify operation without WAN access and recovery after abrupt power loss.
5. **Validate energy measurement safely**
   - Define metrology and installation requirements; compare an isolated purpose-built measurement approach against reference instruments. Validate current-only versus voltage/current measurement requirements and calibration.
   - Do not progress to permanent installation until safety and accuracy are reviewed.
6. **Validate water measurement choice**
   - Inspect existing meter interface and test pulse extraction if available. Otherwise trial clamp-on and/or inline candidates at low, normal, and peak flows; quantify pressure loss, installation requirements, error, and maintenance.
7. **Add climate scale and water/energy domains**
   - Add devices and domain screens incrementally; establish alert quality, calibration tracking, data-gap display, and retention behavior.
8. **Add automation with safety controls**
   - Begin with low-risk, non-critical outputs; threat-model commands, local safe state, manual override, interlocks, expiry, audit, and failure recovery. Complete a hazard review before controlling consequential infrastructure.
9. **Productization**
   - Validate target-market compliance, secure provisioning at manufacture/installation, signed firmware update and rollback, support/repair process, supply chain, privacy, and long-term maintenance obligations.

Do not build advanced analytics, AI, multi-site fleet orchestration, microservices, or Kubernetes into the first release without evidence from product requirements and measured load.

## 9. Proposed Architecture Decision Records

Create one concise ADR per decision when the owner approves or changes it. Proposed initial ADRs:

1. **ADR-001: Monorepo with modular-monolith backend** — domain boundaries, ownership rules, and conditions for a service split.
2. **ADR-002: Local-first single-site deployment** — Debian PC baseline, Docker Compose, offline guarantees, and optional remote access policy.
3. **ADR-003: MQTT for device messaging** — TLS identity, topic namespace, QoS, retention, ACLs, delivery semantics, and command lifecycle.
4. **ADR-004: Versioned telemetry and command contracts** — envelope, units, timestamps, quality, compatibility, validation, and generated/maintained schemas.
5. **ADR-005: Initial persistence and retention** — PostgreSQL schema strategy, time partition/extension criteria, retention, export, and backup.
6. **ADR-006: Device identity and provisioning** — identifier, credential issuance/storage/rotation/revocation, enrollment, and factory reset behavior.
7. **ADR-007: Initial controller/platform policy** — ESP32-C3 baseline and permitted exceptions for Ethernet, ESP8266 legacy, Raspberry Pi gateways, or other controllers.
8. **ADR-008: Energy measurement front end and safety boundary** — accuracy, isolation, reference testing, enclosure, and installation responsibilities.
9. **ADR-009: Household water measurement method** — existing meter pulse, clamp-on trial, inline alternative, pressure loss, and serviceability.
10. **ADR-010: User authentication and authorization** — local account model, roles, audit, session security, and optional remote access.
11. **ADR-011: Firmware update and recovery** — signing, anti-rollback, staged rollout, boot recovery, and device support lifetime.
12. **ADR-012: Frontend/API realtime strategy** — React/TypeScript decision, REST/SSE boundaries, and quality/data-gap presentation.

## 10. Unresolved questions for owner review

These are decisions or facts that materially affect the architecture and should be answered before the relevant implementation phase:

1. What is the first target site and number of devices, users, and simultaneous dashboards? Is multi-site operation a near-term requirement?
2. What sampling interval, measurement accuracy, and calibration procedure are required for each energy, water, and climate metric?
3. Is the goal current monitoring only, or true active power, power factor, and billing-grade energy? Which circuits and phases must be covered?
4. What electrical installation jurisdiction and certification obligations apply? Who will install and service mains-connected equipment?
5. What water meter is installed, is a pulse output present/access permitted, what pipe material/diameter is used, and is plumbing modification acceptable?
6. Is well-level monitoring required for the first release? What geometry, depth, and environmental conditions apply?
7. What should each actuator do on loss of network, loss of server, sensor fault, brownout, reboot, or conflicting automation? Which actions require local manual override?
8. What historical retention, export, privacy, and deletion requirements apply?
9. What availability and recovery targets are expected? Is a UPS and off-site backup acceptable?
10. Must remote access work outside the site? If so, is a VPN the intended access method, and who administers it?
11. Is a small set of local users sufficient, or are external identity providers, tenant separation, or installer roles needed?
12. Which target markets and jurisdictions are planned, and are there radio, electrical, plumbing, cybersecurity, or product certification requirements?
13. What is the preferred long-term ownership and support model for device credentials, security fixes, firmware updates, and hardware replacement?

## 11. Approval gate

This proposal is ready for owner review, not implementation. The owner should approve or request changes to the deployment boundary, messaging contract, device security/provisioning, measurement safety strategy, water measurement investigation, data retention, and actuator safety behavior. After explicit approval, record the accepted decisions as ADRs and then begin the roadmap. Until then, do not create the proposed application/firmware structure or implement product behavior.
