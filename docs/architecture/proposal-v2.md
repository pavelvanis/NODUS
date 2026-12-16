# NODUS System Architecture Proposal — Review Iteration 2

**Status:** Proposed — awaiting explicit owner review and approval  
**Supersedes:** Nothing yet; this is a review revision of `proposal.md`, not an approved replacement  
**Scope:** Architecture design only; no application, firmware, or deployment implementation

This second iteration sharpens the boundaries between product domains, physical equipment, and shared platform capabilities; describes device lifecycle and measurement lineage; and challenges assumptions in the first proposal. All technology choices remain recommendations until site and product requirements are confirmed. The directory trees below are design sketches, not instructions to create those directories.

## 1. Review conclusion

The first proposal's direction—a local-first system, MQTT-capable edge devices, a modular server, and one repository—is a plausible starting point, but it overstates some choices before requirements are known. In particular, it does not sufficiently distinguish a module from a device, leaves lifecycle responsibilities scattered, treats measurements too generically, and presents several candidate technologies as firmer choices than the evidence supports.

The revised recommendation is:

- Model **functional domains**, **physical assets/devices**, and **shared platform services** as separate concerns.
- Let one domain use many devices and let one device advertise multiple capabilities; do not make a one-to-one mapping between domain and firmware project.
- Support more than one firmware/runtime family. Reuse contracts and selected libraries, not a universal firmware architecture.
- Give devices a documented lifecycle from claim/provisioning through revocation and decommissioning.
- Preserve measurement lineage: raw samples, calibrated measurements, derived results, and aggregates are distinct records or record classes with quality, units, timestamps, and calibration/algorithm references.
- Keep domain ownership explicit. Automation consumes published domain contracts/events, never another module's internal tables or code.
- Prefer in-process typed events inside an initial modular monolith; add a durable event log/outbox or message broker only to satisfy demonstrated delivery/replay requirements.
- Defer final choices such as MQTT, database extensions, controller baseline, frontend framework, sampling rates, retention, remote access, and deployment host where site evidence is missing.

Nothing in this proposal authorizes implementation. Owner approval and the unresolved requirements in §12 remain gates.

## 2. Three architectural concepts

### 2.1 Functional domains

Domains describe **what NODUS does** and own their terminology, rules, and user-facing behavior:

- **Energy:** circuit/meter interpretation, energy-specific calculations, quality rules, and energy views.
- **Water:** flow/volume/well-level interpretation, leak indicators, and water views.
- **Climate:** environmental measurements, location context, alerts, and climate views.
- **Automation:** schedules/rules, conditions, desired actions, authorization context, and execution outcomes.

These are logical product boundaries. A domain is not necessarily a separate executable, database, firmware image, hardware board, or repository.

### 2.2 Physical devices and capabilities

A physical device is an installed or installable asset with identity, hardware/firmware, connectivity, capabilities, lifecycle state, and location/installation metadata. It may contain multiple sensors and actuators. Capabilities are the functions it offers, such as a channel that measures temperature, a pulse counter, a power meter, or a relay output.

The relationship is many-to-many:

- One Energy domain can use several current/voltage meters on separate circuits and a gateway that collects them.
- One physical controller may expose temperature and humidity to Climate, a pulse counter to Water, and a relay output that Automation can target.
- One meter may supply measurements used by multiple domain views or rules; its data should have one authoritative source and explicit consumers, not be independently re-measured or duplicated without provenance.
- One board may host several logical devices/capabilities, or a gateway may represent many downstream field devices. The identity model must distinguish the physical host, logical endpoint, and measured asset when necessary.

Do not equate “device” with “ESP board.” The product model should be able to represent a sensor, controller, gateway, actuator, meter, and logical endpoint separately where the hardware/install reality requires it. Start with the simplest identity model that covers the first validated device.

### 2.3 Shared platform infrastructure

Shared platform responsibilities enable domains and devices without owning their domain meaning:

- Device inventory, enrollment, identity, credentials, capabilities, and lifecycle.
- Network ingress/egress, transport adapters, message validation, and routing.
- Common measurement envelope, time/quality conventions, persistence primitives, and query access controls.
- User identity/authorization, audit, API, notifications, and operator-facing system health.
- Deployment, backup/restore, observability, and update orchestration.

The shared platform must not absorb Energy's power calculations, Water's leak logic, or Automation's policy into a generic “everything engine.” Conversely, domains must not each implement their own identity, credentials, database connection, or raw device transport.

### 2.4 Boundary diagram

```mermaid
flowchart TB
  subgraph Physical["Physical asset layer"]
    MeterA["Energy meter / channels"]
    Multi["Multi-capability controller<br/>temperature + pulse input + relay"]
    Gateway["Gateway<br/>field bus + downstream devices"]
  end

  subgraph Platform["Shared NODUS platform"]
    Lifecycle["Inventory, identity,<br/>provisioning and lifecycle"]
    Transport["Transport adapters<br/>MQTT / HTTP / field gateway"]
    Measurement["Measurement envelope,<br/>time, quality, persistence"]
    API["API, auth, audit,<br/>health and operations"]
  end

  subgraph Domains["Functional domains"]
    Energy["Energy"]
    Water["Water"]
    Climate["Climate"]
    Automation["Automation"]
  end

  MeterA --> Transport
  Multi --> Transport
  Gateway --> Transport
  Transport --> Measurement
  Measurement --> Energy
  Measurement --> Water
  Measurement --> Climate
  Energy -->|"published facts / events"| Automation
  Water -->|"published facts / events"| Automation
  Climate -->|"published facts / events"| Automation
  Automation -->|"authorized command request"| Transport
  Lifecycle <--> Transport
  API <--> Domains
```

The diagram shows logical relationships. It does not imply a service per box, a database per domain, or direct physical connections between every device and server.

## 3. Requirements, assumptions, and design confidence

### Confirmed by the brief

Energy, water, climate, and automation are planned functional areas. The system should collect and visualize history, enable eventual rules, work locally, support future domains and varied hardware, and be secure, maintainable, and reliable. ESP32-C3, ESP8266, Raspberry Pi, ADS1115, SCT-013-000, and W5500 are candidates, not fixed requirements. PlatformIO is preferred. The first server may be an existing Debian PC. Unsafe direct mains connections are unacceptable, and household water measurement should avoid unnecessary restriction.

### Not yet specified

Site and deployment scale; device count; exact measurements, accuracy, sampling rates, and calibration; control hazards and safe states; water meter/pipe details; electrical jurisdiction; data retention and export; availability and recovery targets; remote access; user model; commercial market; and product compliance obligations.

### Provisional assumptions

The first useful product trial is one site with a small fleet and local operators. A LAN and continuously available server can be provided for the trial. A qualified person can review/install equipment where electrical or plumbing work is involved. These assumptions are temporary planning boundaries and require owner confirmation.

### Confidence labels used below

- **High confidence:** Boundary or safety principle that is broadly applicable, e.g. devices need distinct identities and mains measurements need suitable isolation.
- **Provisional:** Practical initial recommendation whose suitability depends on site/product validation, e.g. MQTT, PostgreSQL, or Docker Compose.
- **Unresolved:** No selection should be made until owner requirements or a proof-of-concept supplies evidence.

## 4. Firmware and hardware architecture

### 4.1 Firmware decomposition

Organize firmware into four conceptual layers, adapting them to each runtime rather than requiring identical code structure:

1. **Hardware-specific drivers and board support:** GPIO, ADC, bus peripherals, radio/Ethernet, storage, timers, watchdog, and board pin/resource definitions. Driver contracts must expose error and quality states, not just numbers.
2. **Reusable components:** Only stable, genuinely shared capabilities such as identity/configuration representation, telemetry contract serialization, bounded diagnostics, a protocol client, or tested sensor algorithms. Components should state supported platforms and hardware assumptions.
3. **Device application:** The device's composition of sensors, acquisition rates, calibration references, local safety rules, capability declarations, and startup/failure behavior. This is specific to a device family/configuration, not necessarily to a functional domain.
4. **Update and operations support:** Boot/recovery behavior, version reporting, update verification, health status, diagnostics, provisioning, and support data.

Communication transports and hardware adapters are replaceable boundaries, not domain logic. The application should be able to report a sample independent of whether the uplink is Wi-Fi, Ethernet, or a gateway's wired field bus.

### 4.2 Coexisting controller families

| Runtime family | Appropriate roles | Architectural treatment |
|---|---|---|
| ESP32-C3 / similar MCU | Low-power sensor/actuator nodes with constrained resources and real-time/local I/O needs. | Separate MCU firmware target(s); compile-time board support and selected portable components. No dynamic runtime/plugin requirement. |
| ESP8266 / existing boards | Legacy experiments or devices whose requirements are already met. | Keep compatible targets where useful, but do not make new shared components depend on its limitations. |
| Raspberry Pi / Linux gateway | Protocol translation, local buffering/processing, or services requiring Linux drivers/storage. | Linux application/service with its own packaging, process model, and update/recovery strategy; not forced into MCU abstractions. |
| Other future platforms | Certified meters, vendor devices, wired gateways, or alternate MCU families. | Integrate through documented device/capability and message contracts; write a native adapter where reuse is not practical. |

Two reasonable firmware organization strategies are:

- **One architecture/library for every platform:** Maximizes apparent reuse, but leaks lowest-common-denominator abstractions, increases conditional code, and can hide timing, memory, and safety behavior.
- **Independent platform implementations sharing contracts and small components:** Some duplicated adapter work, but platform behavior remains idiomatic and testable.

**Recommendation (high confidence):** choose the second. Share message schemas and behavior specifications first, portable libraries only when actual overlap is demonstrated, and avoid one universal firmware binary. The exact build system per platform is unresolved. PlatformIO is a reasonable MCU candidate given the preference; it should not determine Linux gateway architecture.

### 4.3 Hardware boundary and safety

Sensors and actuators connect to hardware-specific interfaces; domain semantics are assigned by configured capabilities, not inferred from a controller model. Keep sensor calibration and wiring details tied to the sensor/channel installation record.

For Energy, an SCT-013-000 is a current transformer, not a complete active-energy meter. Current-only measurement cannot establish true active power or energy. A correctly designed burden/conditioning circuit, phase and voltage strategy, accuracy target, isolation, enclosure, and qualified installation are required. An ADS1115 must not be presumed suitable for simultaneous waveform acquisition or metrology accuracy. Evaluate isolated purpose-built metering electronics or certified meters against a reference.

For Water, first check whether the installed meter exposes an authorized pulse/reed output. If not, compare a site-tested clamp-on ultrasonic option (no pipe cut/pressure drop, but installation/pipe limitations) with inline technology (potential pressure loss, plumbing work, fouling/maintenance). Verify minimum flow and measurement error at the actual site. There is no universal best option.

Never connect mains directly to an ESP, an unisolated ADC, or exposed development-board circuitry. Isolation, overcurrent protection, enclosure, creepage/clearance, environmental rating, and actuator failure behavior require engineering review against the applicable jurisdiction and product use. NODUS is not a substitute for certified protective or life-safety systems.

## 5. Device lifecycle and responsibility

### 5.1 Lifecycle states

```mermaid
stateDiagram-v2
  [*] --> ManufacturedOrUnclaimed
  ManufacturedOrUnclaimed --> ClaimPending: installer starts enrollment
  ClaimPending --> Provisioned: identity and credentials issued
  Provisioned --> Registered: platform accepts inventory record
  Registered --> Configured: validated configuration acknowledged
  Configured --> Operational: telemetry and health available
  Operational --> Degraded: fault, stale telemetry, or partial capability
  Degraded --> Operational: fault cleared and validated
  Operational --> UpdatePending: authorized update scheduled
  Degraded --> UpdatePending: update policy permits
  UpdatePending --> Operational: update verified and device healthy
  UpdatePending --> Degraded: failed update / recovery required
  Operational --> Quarantined: suspected compromise or unsafe state
  Degraded --> Quarantined: suspected compromise or unsafe state
  Quarantined --> ClaimPending: reviewed recovery; revoke old credential
  Operational --> Decommissioning: owner removes device
  Degraded --> Decommissioning: owner removes device
  Quarantined --> Decommissioning: owner removes device
  Decommissioning --> Revoked: credentials disabled and references retired
  Revoked --> [*]
```

“Registered,” “configured,” and “operational” should be distinct states. A broker connection alone is not operational: the platform also needs recent expected telemetry/health, while the device reports its own sensor and actuator state. Define allowed transitions, timeout handling, and actor/audit for state changes. A device can be temporarily offline without being decommissioned; availability is an observation, not a lifecycle state replacement.

### 5.2 Lifecycle phases and ownership

| Phase | Device responsibility | Shared platform / operator responsibility |
|---|---|---|
| Manufacture/unclaimed | Hold a unique hardware identity or secure bootstrap credential; expose safe reset/recovery behavior; contain no fleet-wide production secret. | Maintain manufacturing/asset record only if product process requires it; protect any signing/enrollment authority. |
| Claim and provisioning | Prove its bootstrap identity using an approved local procedure; accept only authenticated provisioning data; store issued credentials securely within hardware capability. | Installer/operator confirms physical asset and intended site, claims the identifier, issues unique scoped credentials, records asset/location/capabilities, and audits the action. |
| Registration/authentication | Authenticate each connection; never self-assign another device's identity; report firmware and capability version. | Registry verifies lifecycle state and credential mapping; broker/API enforces per-device permissions and supports revoke/rotate. |
| Configuration | Validate configuration schema/ranges, apply atomically, report applied version, reject unknown unsafe settings. | Own desired configuration, validate against declared capabilities, version it, authorize changes, retain audit/history, and handle acknowledgement/timeouts. |
| Telemetry and health | Publish observations with sequence/time/quality; expose device, sensor, and actuator diagnostics; preserve safe local operation offline. | Validate identity/schema/size/rate, timestamp receipt, persist idempotently, detect stale/gapped data, distinguish transport availability from functional health. |
| Commands | Accept only addressed, authorized, unexpired, supported requests; enforce local interlocks and deduplication; report accepted/rejected/executed/failed outcome. | Authorize user/rule, apply policy/expiry, issue unique command, record requested action, show outcome uncertainty honestly, and audit. |
| Firmware update | Verify authenticity/integrity before install; report current version; maintain defined recovery/rollback path; avoid unsafe output transition. | Approve compatible signed artifacts, target allowed devices, stage rollout, observe health, halt/rollback on failure, retain update audit. |
| Decommission/revocation | Enter documented safe state, erase site credentials where feasible, and indicate reset/decommission completion without exposing old secrets. | Owner confirms removal; revoke credentials and broker ACLs promptly; remove/deactivate assignments, archive required history, transfer/reassign assets deliberately, and audit. |

These responsibilities assume devices have sufficient secure storage and update capability. If a hardware family cannot store keys securely or verify signed updates, classify its residual risk and limit its role; do not silently grant the same trust as a more capable device.

Quarantine blocks normal telemetry/configuration/command permissions according to policy. Recovery is not an implicit trust reset: investigate the cause, revoke or rotate the suspect credential, verify firmware/hardware integrity, then explicitly re-claim or re-provision and pass through registration and configuration again. Preserve the asset's history while recording credential and recovery events. If the device cannot be trusted or securely reset, decommission it instead.

### 5.3 Provisioning alternatives

- **Per-device certificates/keys:** Strong identity and revocation granularity, but need a secure issuance/storage/rotation lifecycle.
- **Shared fleet secret:** Simple for a bench prototype, but compromise of one device compromises the fleet; unsuitable as a product default.
- **Unauthenticated local enrollment:** Easy setup, vulnerable to unauthorized claiming and spoofing on a LAN.

**Recommendation:** Unique device credentials with scoped authorization and explicit installer-assisted claiming. The credential format (certificate, protected key/token), manufacturing/bootstrap mechanism, local CA ownership, rotation, and low-cost hardware constraints are **unresolved**. Do not design enrollment around a cloud requirement; local provisioning must work offline.

## 6. Measurement and data architecture

### 6.1 Measurement classes and lineage

These classes describe meaning and provenance; they do not mandate separate databases or tables:

| Class | Meaning | Example |
|---|---|---|
| Raw sensor sample | Uninterpreted sensor/ADC/bus reading with acquisition context; nearest record of what hardware returned. | ADC counts and acquisition window from a current-transformer channel. |
| Calibrated measurement | A physically meaningful value produced using a stated calibration/configuration. | RMS current in amperes, corrected using calibration revision 3. |
| Derived measurement | A calculation from one or more measurements, with algorithm/version and input lineage. | Active power in watts or cumulative energy in watt-hours. |
| Aggregated measurement | A time-window summary of lower-level observations; must define window boundaries and aggregation method. | 15-minute energy, mean temperature, minimum/maximum flow. |
| Device status/diagnostics | Health, faults, connectivity, firmware/config versions, queue depth, update state; not a sensor measurement. | `current_channel=invalid`, `last_seen`, watchdog reset count. |

Do not label all records simply as “telemetry.” Keep status/diagnostics queryable and time-aware, but separate from physical measurements so a numeric sensor series cannot accidentally treat “offline” as zero.

### 6.2 Common record fields

For raw, calibrated, derived, and aggregate records, define a common logical envelope:

- Stable `measurement_id` and `metric_id` (domain-qualified metric identity).
- `asset_id` (what was measured), `device_id`, `capability_id`, and channel where applicable.
- `observed_at` and time-quality/source; server `received_at`; for aggregations, explicit `window_start` and `window_end`.
- Numeric or structured value, explicit machine-readable unit, and representation/precision.
- Measurement class, quality flags, and validity/reason; never silently coerce invalid or missing values to zero.
- Calibration revision and/or algorithm identifier/version; input IDs or a bounded lineage reference for derived values.
- Schema version and sequence/message identity for deduplication and traceability.

A sample envelope can contain multiple metric records for transport efficiency, but storage/query semantics should treat each metric observation explicitly. Do not rely on metric names alone to infer units or meaning. Define whether a calibration change creates a new revision and preserve which revision produced each historical value.

### 6.3 Quality and calibration

Quality is more informative than a single valid/invalid bit. The contract should distinguish at least:

- **Validity:** valid, invalid, missing, or unknown.
- **Origin:** directly observed, calibrated, derived, or aggregated.
- **Flags/reason:** estimated, saturated/over-range, below range, stale, time-unsynchronized, sensor fault, calibration missing, or data gap, as applicable.
- **Confidence/uncertainty:** only where the measurement method can support a defined interpretation; avoid false numerical precision.

Represent calibration as an immutable versioned record bound to a device capability/channel or asset: effective interval, coefficients/curve, units, method, reference, author/source, and approval where required. Do not overwrite past coefficients and thereby make history irreproducible. A calibration service/process is not necessarily required initially; a reviewed configuration record may suffice.

### 6.4 Where calculations occur: Energy example

1. **Acquisition on the device or meter:** A suitable isolated front end obtains raw current samples (and voltage samples if the required result needs them). A raw sample records channel, sampling window/rate, device sequence, time quality, clipping/overflow state, and units (e.g. ADC counts). A certified meter may instead publish its own calibrated reading and metadata.
2. **Calibration:** Device firmware or a trusted ingestion/domain component applies the calibration revision to produce RMS current (A), RMS voltage (V), and phase/power quantities only if the hardware and sampling support them. The placement depends on resource constraints and whether raw data can be transmitted; the output must identify where/how it was computed.
3. **Instantaneous/interval derived values:** True active power (W) requires appropriate voltage and current waveform/phase measurements or an adequate metering IC. Apparent power (VA) and power factor have their own definitions and quality. Integrate valid power over defined time intervals for energy (Wh/kWh); record gaps and integration assumptions. Current-only values must not be presented as true active power or energy.
4. **Aggregation:** Produce hour/day summaries with explicit bucket timezone/boundaries and method (sum, time-weighted average, min/max). A daily energy total is not an average of samples. Late/backfilled observations may require a recomputation policy and visible revision.
5. **Automation and presentation:** Energy publishes supported readings/events through a stable domain interface. Automation consumes those facts with freshness and quality constraints; dashboard charts retain units, source/quality, and gaps.

Prefer computation close to acquisition when it is required for control timing, bandwidth, or a meter's certified output. Prefer server-side calculation for evolvable analytics and auditable historical recomputation. Do not duplicate “authoritative” calculations in device, ingestion, UI, and automation independently. Define a canonical producer and versioned algorithm for each derived metric. Keep safety/control decisions local if they must remain reliable without the server.

### 6.5 Retention, storage, and recovery

Retention must be decided by data class and product purpose, not by treating every record identically:

- Raw high-rate waveform samples can overwhelm storage and expose operational detail. Retain them only for a defined diagnostic/calibration window or sampled investigations, unless regulation/product requirements demand longer retention.
- Calibrated and derived measurements are generally the useful historical series; preserve their algorithm/calibration references and correction history.
- Aggregates can support long-term charts, but should be reproducible or clearly marked as authoritative summaries; do not delete inputs before the owner accepts the loss of recalculation/detail.
- Device diagnostics have separate retention and privacy/volume rules.

For a small first site, one relational database may be sufficient for inventory, configuration, and measurements. Ordinary time-indexed tables may work initially; partitioning, time-series extensions, or another store should be selected only after measured write/query volume and restore requirements justify it. Define retention, export, backup, restore, late data, duplicate handling, and deletion policy before production. Device event time and server receipt time must both be retained to diagnose clocks, outages, and backfill.

## 7. Module boundaries and internal event-driven design

### 7.1 Ownership and dependency rules

1. **Platform owns cross-cutting mechanisms:** identity, lifecycle state, transport adapters, shared message validation, user authorization, audit, persistence interfaces, and operations.
2. **Each domain owns meaning:** metric definitions/interpretation, domain rules, domain calculations, domain-facing APIs/events, and module UI. The platform may carry values and metadata but does not decide what constitutes a leak or meaningful energy anomaly.
3. **Automation owns policies and requested actions:** rule definitions, schedules, evaluation state, and execution records. The target device or its domain adapter owns capability-specific validation and local safety enforcement.
4. **No module imports another module's private implementation or writes its tables.** A module may depend on a published contract, query interface, or application port.
5. **Dependencies point toward stable contracts:** domain implementations depend on platform ports; transport/database frameworks implement those ports. Avoid circular domain dependencies.
6. **Cross-domain data uses explicit published facts:** queries are read-only and authorized; events state their schema, owner, version, freshness, and quality semantics.
7. **A device's physical capability is not owned by a UI module:** registry/transport describe the capability; domain adapters map it into domain concepts.

Illustrative ownership map:

| Concern | Authoritative owner |
|---|---|
| Physical device identity, credentials, lifecycle, firmware version | Device/platform domain |
| A raw sample's identity, arrival time, storage and common quality envelope | Measurement platform |
| Definition and interpretation of `active_power` or `water_flow` | Corresponding functional domain |
| Calibration approval/history for a domain-specific metric | That metric's domain, using shared calibration record mechanism |
| Rule condition, trigger history, requested action and outcome correlation | Automation |
| Electrical relay interlock / safe output state | Device firmware and validated hardware |
| User authentication, permission checks, audit | Shared identity/access platform |

### 7.2 Internal events

An in-process event mechanism is useful for decoupling domain actions without creating distributed services. For example:

```text
validated measurement persisted
  -> Energy domain evaluates supported metric
  -> publishes EnergyMeasurementUpdated or EnergyThresholdCrossed
  -> Automation evaluates rules that subscribe to that contract
  -> emits an authorized command request
  -> Device platform routes it to the target capability
  -> device reports command result
  -> Automation records outcome and UI is notified
```

Automation does not query Energy's tables or call a private calculation function. It subscribes to an owned event/API that defines metric name, unit, quality/freshness, observed time, asset/device scope, and schema version. Automation must decide what to do with stale, invalid, or late events, and must avoid repeated actions on duplicate delivery using event/rule/command identity.

**Alternatives:**

- Direct synchronous domain calls are simple for an immediate query but can create tight coupling and failure propagation.
- In-process typed events reduce coupling but are usually not durable across process failure unless persisted; event handler ordering and transaction behavior need definition.
- A durable event log/outbox supports replay and reliable delivery but adds schema evolution, retention, operations, and idempotency complexity.
- A message broker between internal services supports independent processes but adds operational failure modes and is not justified solely because MQTT is used at the edge.

**Recommendation:** Start with typed in-process events and explicit query/application ports in the modular monolith. For the initial monitoring path, persist measurements first and treat internal notifications as best-effort: after a crash, reconcile consumers from the durable latest measurement/state rather than promising every transient event will replay. This is acceptable only for level-triggered, non-safety behavior where missing a short-lived edge is an accepted limitation. Automation must record its rule evaluation and command request/result; do not claim reliable execution merely because an event was published.

If requirements later demand every threshold crossing or command trigger survive a crash, write a durable outbox entry atomically with the source transaction, dispatch it at least once, make consumers idempotent, and define retention/replay/poison-event handling. If even the first automation use case requires this guarantee, adopt the outbox before enabling that use case. Do not make an internal event bus another public API. The edge MQTT broker remains a device integration boundary, not the default internal module bus.

## 8. Communication and topology

```mermaid
flowchart LR
  subgraph Site["Local NODUS site"]
    Device["MCU device"]
    Linux["Linux gateway / adapter<br/>optional"]
    MQTT["Optional MQTT broker"]
    Ingress["Transport adapters<br/>MQTT / HTTP / vendor"]
    App["Modular server application"]
    Store[("Data store")]
    UI["Browser dashboard"]
    Device -->|"MQTT, if selected"| MQTT
    Device -->|"HTTP or supported adapter, if selected"| Ingress
    Linux -->|"normalized device contract"| Ingress
    MQTT --> Ingress
    Ingress -->|"validated ingress"| App
    App --> Store
    App -->|"authorized REST + SSE"| UI
  end
  User["Local operator"] --> UI
  WAN["Internet (optional)"] -. "updates / deliberately secured remote path" .-> Site
```

This leaves MQTT itself **provisional**, not an immovable product decision. MQTT is a good candidate for asynchronous, constrained devices and commands, but its broker, credentials, QoS semantics, configuration transport, and operations need validation. REST may suffice for a small fleet with periodic posts; a vendor meter may use its own protocol; RS-485 may suit long wired runs. Choose a per-link transport at the adapter boundary while keeping one device identity/capability and telemetry contract.

Use Ethernet for fixed/critical nodes if installation permits; Wi-Fi for appropriate low-bandwidth nodes after a site survey. UART/I2C/SPI are local peripheral links. RS-485 requires bus design and a documented application protocol. Do not use device IP as identity. Do not expose the database or device broker to the public internet. Any remote access requires an explicit threat model and owner decision.

Command delivery is not equivalent to physical execution. Commands need scoped authorization, unique ID, target capability, expiry, allowed values, duplicate handling, and a result state. Never retain/replay an expired actuator command. Use safe local behavior if connectivity is lost, as defined by hazard analysis.

## 9. Revised repository proposal

Keep the repository simple and aligned with the current need: one React frontend, one backend application, one shared library, and firmware organized by functional module. Domain boundaries belong inside those applications; Energy, Water, Climate, and Automation do not need separate apps, services, packages, or repositories.

```text
.
├── docs/
├── frontend/                 # One React system dashboard
│   ├── src/
│   │   ├── app/              # Application shell and routing
│   │   ├── features/          # Energy, Water, Climate, Automation, Devices
│   │   └── shared/            # Reusable UI components and frontend utilities
│   └── tests/
├── backend/                  # One backend application / deployable
│   ├── src/
│   │   ├── api/              # HTTP/API and realtime entry points
│   │   ├── modules/          # Domain logic, organized by functional area
│   │   ├── devices/          # Registry, lifecycle, capabilities, commands
│   │   ├── measurements/     # Ingestion, persistence, common query services
│   │   └── infrastructure/   # Database, transport, auth, logging adapters
│   └── tests/
├── shared/                   # Shared library and canonical definitions
│   ├── contracts/            # Message/API schemas and versioned structures
│   ├── types/                # Shared types, units, identifiers, enums
│   └── utilities/            # Only genuinely cross-cutting reusable code
├── firmware/
│   ├── common/               # Small portable helpers and protocol support
│   ├── modules/
│   │   ├── energy/
│   │   ├── water/
│   │   ├── climate/
│   │   └── automation/
│   └── targets/              # Buildable hardware/device combinations
│       ├── esp32-c3/
│       ├── esp8266/
│       └── linux-gateway/
├── scripts/                  # Repository build, validation, setup, release tasks
└── README.md
```

Directory responsibilities:

- `frontend/`: one React dashboard and application. Domain screens are features under `features/`, sharing the same shell, navigation, and UI components.
- `backend/`: one application and deployment boundary. Domain rules stay separated under `modules/`; device management, measurement handling, and infrastructure adapters are shared capabilities, not cloned per domain.
- `shared/`: the canonical home for definitions and structures used across boundaries, such as message envelopes, command/configuration shapes, identifiers, measurement units, and shared enums. Keep it small and dependency-light; domain-specific calculations and behavior stay in the owning backend module.
- `firmware/modules/`: reusable functional behavior by domain, such as energy acquisition or water pulse counting. Include a module only on devices that have its required hardware/capabilities.
- `firmware/targets/`: concrete buildable device/board combinations. Each target selects the modules, board support, and drivers it needs. One target may include several functional modules, and one module may build for several targets. Do not force MCU firmware and Linux gateways to share one runtime.
- `firmware/common/`: only portable firmware utilities that prove useful across targets; hardware-specific drivers remain with their board/target or module as appropriate.
- `scripts/`: maintained repository tasks for concrete build, validation, setup, or release workflows.
- `docs/`: architecture decisions, hardware validation, installation/safety guidance, and operations instructions. Documentation explains shared definitions but does not duplicate their normative machine-readable source.

Define shared contracts once in `shared/` and consume them from the backend, frontend, and firmware where their languages/toolchains permit. If a target cannot directly consume a definition, validate its serialization against the canonical contract rather than independently evolving a copy. Dependencies point inward: applications and firmware consume shared definitions; `shared/` must not import frontend, backend, or board-specific implementation details.

Add a functional module by adding its feature to the existing frontend and its domain logic to the existing backend, then add firmware behavior only for devices that need it. Add a hardware family by creating a target with its own board support/drivers and selecting compatible firmware modules. Keep one frontend and one backend unless measured product or team needs later justify splitting them.

## 10. Critical self-review of iteration 1

### Premature or too prescriptive

- **“MQTT over TLS” as the definitive transport:** It is plausible, but device count, duty cycle, network conditions, broker operating skills, and hardware security features are unknown. Treat it as a candidate and compare with HTTP posting or vendor-specific gateway integration.
- **PostgreSQL as the immediate final store:** Reasonable for a small local system, but data volume, raw waveform retention, embedded-server constraints, and backup/storage budgets are unspecified. Keep relational metadata and time-series choice open until measurement workload is characterized.
- **Docker Compose on the Debian PC:** Fits an experiment, not necessarily the final appliance. Requirements for unattended updates, hardware access, storage endurance, recovery, or supported host OS could change deployment.
- **ESP32-C3 as the default new node:** There are no I/O, power, radio, secure key-storage, certification, or lifecycle requirements yet. Choose per product/capability and include non-MCU devices where appropriate.
- **React/TypeScript and REST/SSE:** Available skills are not product requirements. These are replaceable UI/API decisions and should not receive ADR-level commitment until user, accessibility, offline, and distribution requirements are known.
- **Detailed candidate ADR list:** The list risks implying twelve decisions must be settled now. Only decisions that constrain near-term implementation should become ADRs; defer the rest until evidence or an irreversible choice exists.

### Missing requirements

- Whether measurement is advisory, operational, billing-relevant, or safety-related; accuracy class, calibration traceability, sample rate, and allowable gaps.
- Asset/site/room/circuit/water-meter relationship model and ownership of installation metadata.
- Device numbers, expected growth, environmental conditions, lifecycle/service duration, repairability, and replacement process.
- Acceptable autonomous behavior and hazard classification for every actuator and automation rule.
- Multi-user roles, remote access, tenant boundaries, privacy/export/deletion, and product support model.
- Data volume, retention, backup destination, recovery objectives, and what is acceptable to lose.
- Commissioning ergonomics, offline setup, credential replacement, factory reset, and installer workflow.
- Accessibility, language/time-zone requirements, and whether dashboards must work during server restarts.
- Market/jurisdiction and certification/compliance requirements.

### Hidden dependencies and design risks

- **Time synchronization:** MCU clock accuracy, secure TLS certificate validation, timestamp ordering, and offline buffering depend on a clock strategy. A wrong clock can also break certificate checks or make events appear stale.
- **Credential trust root:** Per-device certificates imply provisioning authority, secure storage, rotation, revocation distribution, CA backup, and device recovery. These are substantial product responsibilities.
- **“Exactly once” expectations:** MQTT QoS, database commit, event dispatch, and physical actuation are separate acknowledgements. Duplicate commands and uncertain outcomes require idempotency and operator-visible ambiguity.
- **Shared measurement model:** A generic registry risks becoming an untyped catch-all; one table may hide domain-specific temporal semantics. Domain ownership and versioned metric definitions must remain explicit.
- **Local safety:** “Safe state” cannot be one generic off/on rule; actuators and hazards differ, and loss-of-network behavior needs a hazard review per product.
- **Firmware signing and recovery:** Signed OTA depends on key custody, bootloader support, secure boot, anti-rollback policy, and a field recovery path, which not all candidate boards provide.
- **Local-first and remote access tension:** Remote operation expands attack surface and support burden; local credentials and network segmentation alone do not solve it.
- **Database and backup single point of failure:** A single local host simplifies deployment but is not high availability; define acceptable outages and recovery honestly.
- **Internal events:** Event-driven code can obscure control flow and failure behavior; typed contracts, bounded handlers, observability, and tests are needed even in one process.

### Potential overengineering

Do not begin with microservices, Kubernetes, a separate time-series database, a general-purpose plugin framework, schema-generated code across all platforms, a fleet-wide certificate authority product, or an internal distributed event bus absent a demonstrated requirement. Likewise, do not build a generic rule language or AI pipeline before a single safe, understandable automation is validated.

The earlier repository tree was over-prescriptive for this project: it split platform, domains, contracts, deployment, and validation into many top-level areas before there is a team or codebase to justify them. The simpler `frontend/`, `backend/`, `shared/`, `firmware/`, and `scripts/` organization above is the recommended starting point. Treat internal folders as illustrative and create them only when needed.

### Alternatives deserving further consideration

- Integrate existing certified meters and home automation platforms rather than designing every sensor/actuator node.
- Use a dedicated gateway with wired field buses for fixed infrastructure, reducing Wi-Fi dependence.
- Use a single local application/database first, with plain HTTP telemetry for a very small fleet, then add MQTT only when asynchronous command/fan-out needs justify the broker.
- Retain only calibrated/derived values and short diagnostic samples instead of all raw data.
- For automation, start with simple explicit rules or integrate a mature automation engine, while retaining NODUS as measurement/device authority.
- Keep the dashboard optional to the core data collection path so the system can export to an existing visualization platform if that meets user needs.

## 11. Incremental validation path

1. Confirm first-site requirements, safety boundaries, expected metrics, accuracy, data retention, and recovery expectations.
2. Model the initial assets, device/capability identities, and ownership assignments without assuming one device per domain.
3. Select one low-risk climate sensor and one candidate controller; validate provisioning, device lifecycle, telemetry contract, clock/fault reporting, and server outage recovery.
4. Compare the smallest acceptable transport and persistence options against actual message rate, setup effort, and restore procedure.
5. Validate energy metrology against a reference using an isolated, reviewed front end; decide required measurement class before selecting a permanent design.
6. Inspect/test the installed water meter and compare candidate methods under representative low/high flows before plumbing commitment.
7. Add domain-owned event/query contracts and a non-consequential automation proof only after data quality and command-result semantics are clear.
8. Review lifecycle, credential revocation, update authenticity/recovery, operational support, and product compliance before commercialization.

Do not build all modules simultaneously. A successful demonstration of one end-to-end, safe, auditable measurement path provides evidence for subsequent boundaries.

## 12. Unresolved questions and approval gate

1. What is the first site, device count, user count, and expected time horizon? Is multiple-site or third-party installation required in the first product?
2. What asset model is needed (building, room, circuit, meter, pipe, well, tenant), and which physical entity does each measurement describe?
3. What exact metrics, accuracy, sampling rate, calibration traceability, and maximum tolerated data gap are required? Is any result used for billing, compliance, or safety?
4. Which energy output is required: current only, RMS voltage/current, active power, power factor, or energy? Which phases/circuits?
5. What meter and pipe installation exist; can the meter pulse output be accessed? What pressure loss and low-flow performance are acceptable?
6. What controllers/devices must be supported initially, and what secure key storage, local buffering, and signed-update capability do they provide?
7. What should each actuator do on server loss, network loss, sensor fault, reboot, brownout, stale data, and conflicting rules? Who approves the safe state?
8. Must devices work through internet/WAN outages only, or also through local server/broker outages? What autonomous behaviors are required?
9. What is the provisioning experience and credential root of trust? Who can claim, rotate, recover, revoke, and decommission a device?
10. Is remote access required? What user roles, audit history, privacy, retention, export, and deletion obligations apply?
11. What backup/restore and availability targets can the owner support operationally?
12. Which jurisdiction/market, standards, certifications, radio approvals, privacy regimes, and product support obligations apply?
13. Does the owner prefer integration with existing metering/automation platforms, or does NODUS need to own the full stack?

### Approval gate

This is a design document awaiting explicit owner review. Approve or revise the domain/device/platform model, device lifecycle and trust assumptions, measurement lineage/retention policy, internal event approach, and first-site boundaries before implementation. Any unresolved safety, accuracy, or credential-lifecycle issue is a blocker for the affected device/control path. No application directories, firmware projects, configuration, or dependencies should be created until approval.
