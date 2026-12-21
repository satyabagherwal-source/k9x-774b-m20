# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: darrylmorley-whatcable-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "darrylmorley-whatcable-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T08:00:47.790Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-darrylmorley-whatcable-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [darrylmorley-whatcable-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T08:00:47.790Z`  
> **Learning ID**: `LEARN-EVO-darrylmorley-whatcable-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), F (Design Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), C (Market & Business Intelligence), E (Creative Intelligence), J (Search & Distribution Intelligence), K (Quality & Verification Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from darrylmorley-whatcable-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/darrylmorley-whatcable-learnings.md`  
> **Source**: github ([https://github.com/darrylmorley/whatcable](https://github.com/darrylmorley/whatcable))  
> **Source Version**: `9d4ad910`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-21T07:59:10.697Z  
> **Learning ID**: `learn-github-darrylmorley-whatcable`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): darrylmorley/whatcable

> **Canonical Artifact**: `07_PROJECT_LEARNING/darrylmorley-whatcable-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/darrylmorley/whatcable](https://github.com/darrylmorley/whatcable))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-21T07:59:10.691Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `darrylmorley/whatcable`
- **Description**: macOS menu bar app that tells you, in plain English, what each USB-C cable plugged into your Mac can actually do
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 9557 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `Sources/WhatCableCore/Automation/DeviceEvent.swift`
```
import Foundation

/// One device or charger connecting or disconnecting, as handed to the
/// device-event extension point (`PluginRegistry.register(deviceEvent:)`).
/// Its JSON encoding is the event JSON, version 1: every field is always
/// present, and an unknown value is written as `null`, never left out.
/// Hardware identifiers (serial, vendor and product ID, port key) are passed
/// in full.
public struct DeviceEvent: Codable, Equatable, Sendable {
    public enum Event: String, Codable, Sendable { case connected, disconnected }
    public enum Kind: String, Codable, Sendable { case device, charger }

    public static let currentVersion = 1

    public let version: Int
    public let event: Event
    public let kind: Kind
    /// Device product name, or the charger's power source name.
    public let name: String?
    /// Four-digit lowercase hex. Nil for chargers.
    public let vendorID: String?
    public let productID: String?
    public let serial: String?
    /// The sidebar's short port name, e.g. "USB-C 2".
    public let port: String?
    /// The canonical port key (`AppleHPMInterface.portKey`).
    public let portKey: String?
    /// The port's link-speed badge ("480M", "5G" ... "80G").
    public let speed: String?
    /// Chargers only: the winning contract's watts, rounded down.
    public let watts: Int?
    /// Chargers only: the highest power the charger offers, in watts,
    /// rounded down. Set even when the Mac draws from another charger and
    /// this one has no winning contract.
    public let maxWatts: Int?
    public let timestamp: Date

    public init(
        event: Event, kind: Kind, name: String?, vendorID: String?, productID: String?,
        serial: String?, port: String?, portKey: String?, speed: String?, watts: Int?,
        maxWatts: Int? = nil, timestamp: Date
    ) {
        self.version = Self.currentVersion
        self.event = event
        self.kind = kind
        self.name = name
        self.vendorID = vendorID
        self.productID = productID
        self.serial = Self.normalisedSerial(serial)
        self.port = port
        self.portKey = portKey
        self.speed = speed
        self.watts = watts
        self.maxWatts = maxWatts
        self.timestamp = timestamp
    }

    enum CodingKeys: String, CodingKey {
        case version, event, kind, name, vendorID, productID, serial, port, portKey, speed, watts, maxWatts, timestamp
    }

    public init(from decoder: Decoder) throws {
        let c = try decoder.container(keyedBy: CodingKeys.self)
        version = try c.decode(Int.self, forKey: .version)
        event = try c.decode(Event.self, forKey: .event)
        kind = try c.decode(Kind.self, forKey: .kind)
        name = try c.decodeIfPresent(String.self, forKey: .name)
        vendorID = try c.decodeIfPresent(String.self, forKey: .vendorID)
        productID = try c.decodeIfPresent(String.self, forKey: .productID)
        serial = try c.decodeIfPresent(String.self, forKey: .serial)
        port = try c.decodeIfPresent(String.self, forKey: .port)
        portKey = try c.decodeIfPresent(String.self, forKey: .portKey)
        speed = try c.decodeIfPresent(String.self, forKey: .speed)
        watts = try c.decodeIfPresent(Int.self, forKey: .watts)
        maxWatts = try c.decodeIfPresent(Int.self, forKey: .maxWatts)
        timestamp = try c.decode(Date.self, forKey: .timestamp)
    }

    /// `encode`, not `encodeIfPresent`, so a nil field writes JSON null.
    public func encode(to encoder: Encoder) throws {
        var c = encoder.container(keyedBy: CodingKeys.self)
        try c.encode(version, forKey: .version)
        try c.encode(event, forKey: .event)
        try c.encode(kind, forKey: .kind)
        try c.encode(name, forKey: .name)
        try c.encode(vendorID, forKey: .vendorID)
        try c.encode(productID, forKey: .productID)
        try c.encode(serial, forKey: .serial)
        try c.encode(port, forKey: .port)
        try c.encode(portKey, forKey: .portKey)
        try c.encode(speed, forKey: .speed)
        try c.encode(watts, forKey: .watts)
        try c.encode(maxWatts, forKey: .maxWatts)
        try c.encode(timestamp, forKey: .timestamp)
    }

    /// An empty serial, or one made only of zeros, counts as none.
    public static func normalisedSerial(_ raw: String?) -> String? {
        guard let s = raw?.trimmingCharacters(in: .whitespacesAndNewlines), !s.isEmpty else { return nil }
        if s.allSatisfy({ $0 == "0" }) { return nil }
        return s
    }

    /// Four-digit lowercase hex, e.g. 0x04E8 -> "04e8".
    public static func hex4(_ value: UInt16) -> String {
        String(format: "%04x", value)
    }

    /// The encoder that produces the event JSON: ISO 8601 UTC timestamps
    /// with no fractional seconds, sorted keys, slashes left unescaped.
    public static func makeEncoder() -> JSONEncoder {
        let e = JSONEncoder()
        e.dateEncodingStrategy = .iso8601
        e.outputFormatting = [.sortedKeys, .withoutEscapingSlashes]
        return e
    }

    public static func makeDecoder() -> JSONDecoder {
        let d = JSONDecoder()
        d.dateDecodingStrategy = .iso8601
        return d
    }

    /// The event JSON as UTF-8 data.
    public func jsonData() -> Data {
        // Encoding a value of plain strings, ints and a date can't fail.
        (try? Self.makeEncoder().encode(self)) ?? Data("{}".utf8)
    }

    public var jsonString: String { String(decoding: jsonData(), as: UTF8.self) }
}

/// A Mac port, as the event JSON names it.
public struct PortRef: Equatable, Sendable {
    public let name: String
    public let key: String
    public let speed: String?

    public init(name: String, key: String, speed: String?) {
        self.name = name
        self.key = key
        self.speed = speed
    }
}

/// What `DeviceDiffSequencer` hands its `onSettle` callback at each settle
/// point: the settled device list, or the current charger sources.
public enum SettledInput {
    case devices([USBDevice])
    case chargers([PowerSource])
}

```

### Core Architecture Module: `Sources/WhatCableCore/Automation/DeviceEventDiff.swift`
```
import Foundation

/// The event source's record of one known device: the fields its
/// disconnected event will carry (the device is gone from the registry by
/// then), plus the location ID used to spot a reconnect.
public struct RecordedDevice: Equatable, Sendable {
    public let locationID: UInt32
    public let fields: DeviceEvent

    public init(locationID: UInt32, fields: DeviceEvent) {
        self.locationID = locationID
        self.fields = fields
    }
}

/// Pure diffs that turn one settle into device and charger events. Plain
/// values in, events and the next record out; no live hardware reads.
public enum DeviceEventDiff {

    /// The connected-event fields for a device, built from already-fetched
    /// values.
    public static func connectedEvent(for device: USBDevice, port: PortRef?, now: Date) -> DeviceEvent {
        DeviceEvent(
            event: .connected, kind: .device,
            name: device.productName,
            vendorID: DeviceEvent.hex4(device.vendorID),
            productID: DeviceEvent.hex4(device.productID),
            serial: device.serialNumber,
            port: port?.name, portKey: port?.key, speed: port?.speed,
            watts: nil, timestamp: now
        )
    }

    /// Same fields, flipped to a disconnected event at `now`.
    public static func disconnected(_ e: DeviceEvent, now: Date) -> DeviceEvent {
        DeviceEvent(
            event: .disconnected, kind: e.kind, name: e.name, vendorID: e.vendorID,
            productID: e.productID, serial: e.serial, port: e.port, portKey: e.portKey,
            speed: e.speed, watts: e.watts, maxWatts: e.maxWatts, timestamp: now
        )
    }

    /// The record for a device list, with no events (the launch baseline).
    public static func record(_ devices: [USBDevice], portFor: (USBDevice) -> PortRef?, now: Date) -> [UInt64: RecordedDevice] {
        var out: [UInt64: RecordedDevice] = [:]
        for d in devices where out[d.id] == nil {
            out[d.id] = RecordedDevice(locationID: d.locationID, fields: connectedEvent(for: d, port: portFor(d), now: now))
        }
        return out
    }

    /// One event per device added or removed since `known`. Within this one
    /// settle, a removed device and an added device with the same location
    /// ID and the same product name are a reconnect: neither gives an event,
    /// and the record moves to the new registry id.
    public static func devices(
        known: [UInt64: RecordedDevice],
        current: [USBDevice],
        portFor: (USBDevice) -> PortRef?,
        now: Date
    ) -> (events: [DeviceEvent], next: [UInt64: RecordedDevice]) {
        var seen = Set<UInt64>()
        let unique = current.filter { seen.insert($0.id).inserted }
        let currentIDs = Set(unique.map(\.id))

        var removed = known.filter { !currentIDs.contains($0.key) }
        var added: [USBDevice] = []
        var next: [UInt64: RecordedDevice] = [:]

        for d in unique {
            if let rec = known[d.id] {
                next[d.id] = refreshed(rec, port: portFor(d))
            } else if let hit = removed
                        .filter({ isReconnect($0.value, d) })
                        .min(by: { $0.key < $1.key }) {
                // Reconnect: no events, record re-keyed under the new id.
                removed[hit.key] = nil
                next[d.id] = RecordedDevice(locationID: d.locationID, fields: connectedEvent(for: d, port: portFor(d), now: now))
            } else {
                added.append(d)
            }
        }

        var events: [DeviceEvent] = []
        for (_, rec) in removed.sorted(by: { $0.key < $1.key }) {
            events.append(disconnected(rec.fields, now: now))
        }
        for d in added {
            let e = connectedEvent(for: d, port: portFor(d), now: now)
            next[d.id] = RecordedDevice(locationID: d.locationID, fields: e)
            events.append(e)
        }
        return (events, next)
    }

    /// Same location and name, and the same identity: a different unit of
    /// the same model swapped in is a disconnect plus a connect.
    static func isReconnect(_ rec: RecordedDevice, _ d: USBDevice) -> Bool {
        rec.locationID == d.locationID
            && rec.fields.name == d.productName
            && rec.fields.vendorID == DeviceEvent.hex4(d.vendorID)
            && rec.fields.productID == DeviceEvent.hex4(d.productID)
            && rec.fields.serial == DeviceEvent.normalisedSerial(d.serialNumber)
    }

    /// Port fields can resolve after a device is first seen (link speed
    /// lands later). Keep the record current so a disconnect carries them.
    static func refreshed(_ rec: RecordedDevice, port: PortRef?) -> RecordedDevice {
        guard let port else { return rec }
        let f = rec.fields
        return RecordedDevice(locationID: rec.locationID, fields: DeviceEvent(
            event: f.event, kind: f.kind, name: f.name, vendorID: f.vendorID, productID: f.productID,
            serial: f.serial, port: port.name, portKey: port.key, speed: port.speed ?? f.speed,
            watts: f.watts, maxWatts: f.maxWatts, timestamp: f.timestamp))
    }

    /// The connected-event fields for the charger on one port.
    public static func chargerEvent(portKey: String, sources: [PowerSource], port: PortRef?, now: Date) -> DeviceEvent {
        let preferred = PowerSource.preferredChargingSource(in: sources) ?? sources.first
        let watts = preferred?.winning.map { $0.maxPowerMW / 1000 }
        let maxMW = sources.flatMap(\.options).map(\.maxPowerMW).max()
        return DeviceEvent(
            event: .connected, kind: .charger,
            name: preferred?.name, vendorID: nil, productID: nil, serial: nil,
            port: port?.name, portKey: port?.key ?? portKey, speed: port?.speed,
            watts: watts, maxWatts: maxMW.map { $0 / 1000 }, timestamp: now
        )
    }

    /// The sources for a fresh read at a charger's deadline: the raw
    /// registry read, plus the watcher's source for any port the raw read
    /// has none for (M1 Pro/Max publish no node; the watcher synthesizes one).
    public static func freshChargerSources(raw: [PowerSource], watcher: [PowerSource]) -> [PowerSource] {
        let rawKeys = Set(raw.map(\.portKey))
        return raw + watcher.filter { !rawKeys.contains($0.portKey) }
    }

    public static func recordChargers(_ sources: [PowerSource], portForKey: (String) -> PortRef?, now: Date) -> [String: DeviceEvent] {
        Dictionary(grouping: sources, by: \.portKey).reduce(into: [:]) { out, pair in
            out[pair.key] = chargerEvent(portKey: pair.key, sources: pair.value, port: portForKey(pair.key), now: now)
        }
    }

    /// One event per port key that gained or lost a charger power source.
    public static func chargers(
        known: [String: DeviceEvent],
        current: [PowerSource],
        portForKey: (String) -> PortRef?,
        now: Date
    ) -> (events: [DeviceEvent], next: [String: DeviceEvent]) {
        let grouped = Dictionary(grouping: current, by: \.portKey)
        var events: [DeviceEvent] = []
        var next: [String: DeviceEvent] = [:]
        for key in known.keys.sorted() where grouped[key] == nil {
            events.append(disconnected(known[key]!, now: now))
        }
        for key in grouped.keys.sorted() {
            if let rec = known[key] {
                let fresh = chargerEvent(portKey: key, sources: grouped[key]!, port: portForKey(key), now: rec.timestamp)
                next[key] = DeviceEvent(event: rec.event, kind: rec.kind, name: fresh.name ?? rec.name, vendorID: nil, productID: nil,
                                        serial: nil, port: fresh.port ?? rec.port, portKey: fresh.portKey ?? rec.portKey,
                                        speed: fresh.speed ?? rec.speed, watts: fresh.watts ?? rec.watts, maxWatts: fresh.maxWatts ?? rec.maxWatts, timestamp: rec.timestamp)
            } else {
                let e = chargerEvent(portKey: key, sources: grouped[key]!, port: portForKey(key), now: now)
                next[key] = e
                events.append(e)
            }
        }
        return (events, next)
    }
}

```

### Core Architecture Module: `Sources/WhatCableCore/Automation/DeviceEventSource.swift`
```
import Foundation

/// Turns the sequencer's settles into device and charger events. It keeps
/// its own known devices and charger ports, separate from the sequencer's,
/// and diffs each settle against them, so a settle that runs twice for one
/// physical change emits nothing the second time. Lives in memory for the
/// app session.
public final class DeviceEventSource {
    public private(set) var knownDevices: [UInt64: RecordedDevice] = [:]
    public private(set) var knownChargers: [String: DeviceEvent] = [:]
    /// Charger connects held back because the charger had no agreed power
    /// level (no watts) yet, by port key, with the time each must go out by.
    /// The contract lands about 2 s after the charger first appears.
    public private(set) var pendingChargers: [String: Date] = [:]

    /// How long a charger connect waits for its watts before it goes out
    /// with null.
    public static let chargerWattsWait: TimeInterval = 3

    public init() {}

    /// The earliest time a held charger connect must go out, if any is held.
    public var nextChargerDeadline: Date? { pendingChargers.values.min() }

    /// Seeds the record from the launch baseline. Emits nothing.
    public func prime(
        devices: [USBDevice], chargerSources: [PowerSource],
        portFor: (USBDevice) -> PortRef?, portForKey: (String) -> PortRef?, now: Date
    ) {
        knownDevices = DeviceEventDiff.record(devices, portFor: portFor, now: now)
        knownChargers = DeviceEventDiff.recordChargers(chargerSources, portForKey: portForKey, now: now)
        pendingChargers = [:]
    }

    /// Drops every held charger connect without sending it.
    public func dropPendingChargers() { pendingChargers = [:] }

    public func ingest(
        _ input: SettledInput,
        portFor: (USBDevice) -> PortRef?, portForKey: (String) -> PortRef?, now: Date
    ) -> [DeviceEvent] {
        switch input {
        case .devices(let current):
            let r = DeviceEventDiff.devices(known: knownDevices, current: current, portFor: portFor, now: now)
            knownDevices = r.next
            return r.events
        case .chargers(let current):
            let before = knownChargers
            let r = DeviceEventDiff.chargers(known: knownChargers, current: current, portForKey: portForKey, now: now)
            knownChargers = r.next
            var out: [DeviceEvent] = []
            var released: Set<String> = []
            for e in r.events {
                guard let key = e.portKey else { out.append(e); continue }
                if e.event == .connected {
                    if e.watts == nil {
                        pendingChargers[key] = now.addingTimeInterval(Self.chargerWattsWait)
                    } else {
                        out.append(e)
                    }
                } else if e.event == .disconnected {
                    // Gone before its watts arrived: the held connect still
                    // goes out, ahead of the disconnect.
                    if pendingChargers.removeValue(forKey: key) != nil {
                        out.append(DeviceEvent(
                            event: .connected, kind: e.kind, name: e.name, vendorID: e.vendorID,
                            productID: e.productID, serial: e.serial, port: e.port, portKey: e.portKey,
                            speed: e.speed, watts: e.watts, maxWatts: e.maxWatts,
                            timestamp: before[key]?.timestamp ?? e.timestamp))
                        released.insert(key)
                    }
                    out.append(e)
                }
            }
            // A held charger whose watts this settle brought in.
            for key in pendingChargers.keys.sorted() where !released.contains(key) {
                if let rec = knownChargers[key], rec.watts != nil {
                    pendingChargers[key] = nil
                    out.append(rec)
                }
            }
            return out
        }
    }

    /// Sends every held charger connect whose wait is over, with the watts
    /// from `current` (a fresh read) when they are there by now, else null.
    public func releaseDueChargers(
        current: [PowerSource], portForKey: (String) -> PortRef?, now: Date
    ) -> [DeviceEvent] {
        var out: [DeviceEvent] = []
        for (key, deadline) in pendingChargers.sorted(by: { $0.key < $1.key }) where deadline <= now {
            pendingChargers[key] = nil
            guard let rec = knownChargers[key] else { continue }
            let sources = current.filter { $0.portKey == key }
            let fresh = sources.isEmpty ? nil
                : DeviceEventDiff.chargerEvent(portKey: key, sources: sources, port: portForKey(key), now: now)
            let e = DeviceEvent(
                event: rec.event, kind: rec.kind, name: fresh?.name ?? rec.name, vendorID: nil, productID: nil, serial: nil,
                port: fresh?.port ?? rec.port, portKey: rec.portKey, speed: fresh?.speed ?? rec.speed,
                watts: rec.watts ?? fresh?.watts, maxWatts: fresh?.maxWatts ?? rec.maxWatts, timestamp: rec.timestamp)
            knownChargers[key] = e
            out.append(e)
        }
        return out
    }
}

```

### Core Architecture Module: `Sources/WhatCableCore/Cable/CableClassification.swift`
```
import Foundation

/// Decides whether a cable is active or passive from two independent sources
/// rather than one.
///
/// The e-marker's ID Header is a self-report, and issue #111 showed it can be
/// mis-programmed: a real active Thunderbolt 4 cable that declares itself
/// passive. The port controller publishes its own `ActiveCable` verdict, which
/// `AppleHPMInterface.activeCable` already reads. Reading both means a
/// mis-programmed e-marker no longer decides the answer alone.
///
/// A self-report of active is never demoted, whatever the port says. Across
/// the corpus no port contradicts an active self-report in that direction, so
/// a disagreement there would be the port being wrong, not the cable.
public enum CableClassification {
    /// Which of the two readings settled the verdict.
    public enum Source: Hashable, Sendable {
        /// The cable's own ID Header, taken at face value.
        case emarker
        /// The port controller's `ActiveCable` flag, overriding a passive
        /// self-report.
        case portController
        /// VDO[3] uses a field that only exists in the active-cable layout
        /// while the ID Header says passive. See
        /// `USBPDSOP.hasActiveLayoutContradiction`.
        case layoutContradiction
    }

    public struct Resolution: Hashable, Sendable {
        public let type: PDVDO.CableType
        public let source: Source

        public init(type: PDVDO.CableType, source: Source) {
            self.type = type
            self.source = source
        }
    }

    /// Resolve the cable type. Returns nil when the identity carries no
    /// VDO[3], because there is then nothing to classify.
    ///
    /// Promotion needs a genuine passive self-report, because "not active"
    /// also covers a VCONN-Powered Device and an Alternate Mode Adapter.
    ///
    /// The caller must pass the port this identity belongs to. The join is
    /// `USBPDSOP.canonicallyMatches(port:)`. A different port's `ActiveCable`
    /// flag would promote a passive cable here, and machines really do carry
    /// both values at once (`m3_macos26.5` has `USB-C@1` true beside
    /// `MagSafe 3@1` false). There is deliberately no check for it in here:
    /// re-doing the join would hide a caller's wiring bug rather than let it
    /// surface.
    public static func resolve(identity: USBPDSOP, port: AppleHPMInterface?) -> Resolution? {
        guard let cable = identity.cableVDO else { return nil }

        if cable.cableType == .active {
            return Resolution(type: .active, source: .emarker)
        }

        // A controller measurement beats a structural inference drawn from a
        // bit pattern, so the port is checked first when both would fire.
        //
        // Gated on the passive product type, not on `cableType != .active`:
        // `cableType` is decoded from `ufpProductType == .activeCable`, so
        // "not active" also covers a VCONN-Powered Device and an Alternate
        // Mode Adapter, neither of which is a cable claiming to be passive.
        // Two real corpus ports carry an Apple VPD on a controller reporting
        // ActiveCable true. Same gate `hasActiveLayoutContradiction` applies.
        if identity.idHeader?.ufpProductType == .passiveCable, port?.activeCable == true {
            return Resolution(type: .active, source: .portController)
        }
        if identity.hasActiveLayoutContradiction {
            return Resolution(type: .active, source: .layoutContradiction)
        }

        return Resolution(type: .passive, source: .emarker)
    }
}

```

### Core Architecture Module: `Sources/WhatCableCore/Cable/CableReport.swift`
```
import Foundation

/// Builds the data and pre-filled GitHub issue URL behind the "Report this
/// cable" feature. Pure data assembly. The app and the CLI both render this
/// payload; nothing in here touches the network.
public enum CableReport {
    /// The cable identity an issue is being filed for, plus optional system
    /// info. Renders to a stable markdown block so reports can later be
    /// parsed back into a curated rules file.
    public struct Payload {
        public let cable: CableFingerprint
        public let system: SystemInfo?
        public let appVersion: String
        /// CIO capability from the Thunderbolt controller, if a TB link
        /// was active on this port when the report was created.
        public let cioCapability: CIOCableCapability?

        public init(cable: CableFingerprint, system: SystemInfo?, appVersion: String, cioCapability: CIOCableCapability? = nil) {
            self.cable = cable
            self.system = system
            self.appVersion = appVersion
            self.cioCapability = cioCapability
        }
    }

    public struct CableFingerprint {
        public let vendorID: Int
        public let productID: Int
        public let vendorIDHex: String
        public let productIDHex: String
        public let vendorName: String
        public let speed: String?
        public let currentRating: String?
        public let maxVolts: Int?
        public let maxWatts: Int?
        public let type: String?
        /// Which reading settled `type`: "emarker", "portController" or
        /// "layoutContradiction". Nil exactly when `type` is nil. Same
        /// spellings as the `--json` key, so both are read the same way.
        public let typeSource: String?
        public let hasEmarker: Bool
        /// Raw 32-bit VDOs as the cable returned them. Included in reports
        /// so we can later distinguish "macOS dropped the field" from "the
        /// cable genuinely sent zero" when calibrating heuristics like the
        /// zero-PID flag.
        public let vdos: [UInt32]
        /// USB-IF-issued certification ID from the Cert Stat VDO, or
        /// `nil` when the e-marker carries no XID. Surfaced as neutral
        /// information; many reputable cables ship without certification.
        public let usbifCertID: UInt32?

        public init(identity: USBPDSOP, port: AppleHPMInterface? = nil) {
            self.vendorID = identity.vendorID
            self.productID = identity.productID
            self.vendorIDHex = String(format: "0x%04X", identity.vendorID)
            self.productIDHex = String(format: "0x%04X", identity.productID)
            // On a confident identity match (VID + PID) prefer the curated
            // brand/model, so a catalogued cable reads as e.g. "Anker 643"
            // rather than just its silicon vendor. Fall back to the bundled
            // vendor name (VendorDB.name delegates to CableDB.vendorName and
            // adds the 0x0000 / 0xFFFF sentinel text), then to unknown. See #239.
            //
            // A fingerprint can resolve more than one brand (#505: the same
            // e-marker sold under several sleeve brands). Join distinct
            // brands with " / " rather than picking the first: this field
            // feeds the machine-consumed report body, and sync-cable-reports.swift
            // only regexes the hex VID out of that cell (extractHex matches
            // the first "0x..." anywhere in the string), so a joined brand
            // string here doesn't break parsing.
            let cableVDORaw = identity.vdos.count > 3 ? identity.vdos[3] : 0
            let curated = CableDB.curatedCables(vid: identity.vendorID, pid: identity.productID, cableVDO: cableVDORaw)
            var seenBrands = Set<String>()
            let distinctBrands = curated.map(\.brand).filter { seenBrands.insert($0).inserted }
            if distinctBrands.isEmpty {
                self.vendorName = VendorDB.name(for: identity.vendorID) ?? "Unregistered / unknown"
            } else {
                self.vendorName = distinctBrands.joined(separator: " / ")
            }
            self.vdos = identity.vdos
            if let cs = identity.certStatVDO, cs.isPresent {
                self.usbifCertID = cs.xid
            } else {
                self.usbifCertID = nil
            }
            if let cv = identity.cableVDO {
                // Reports are machine-consumed by sync-cable-reports.swift,
                // so keep this value stable and independent of the UI locale.
                self.speed = cv.reportSpeedLabel
                self.currentRating = cv.current.reportLabel
                self.maxVolts = cv.maxVolts
                self.maxWatts = cv.maxWatts
                // The verdict is the classifier's: a cable the port controller
                // calls active is filed as active even when its own e-marker
                // says otherwise (issue #111 was filed as passive).
                let resolution = CableClassification.resolve(identity: identity, port: port)
                self.type = (resolution?.type ?? cv.cableType) == .active ? "active" : "passive"
                switch resolution?.source {
                case .emarker, nil: self.typeSource = "emarker"
                case .portController: self.typeSource = "portController"
                case .layoutContradiction: self.typeSource = "layoutContradiction"
                }
                self.hasEmarker = true
            } else {
                self.speed = nil
                self.currentRating = nil
                self.maxVolts = nil
                self.maxWatts = nil
                self.type = nil
                self.typeSource = nil
                self.hasEmarker = (identity.endpoint == .sopPrime || identity.endpoint == .sopDoublePrime)
            }
        }
    }

    public struct SystemInfo {
        public let macModel: String
        public let macOSVersion: String

        public init(macModel: String, macOSVersion: String) {
            self.macModel = macModel
            self.macOSVersion = macOSVersion
        }

        /// Builds a `SystemInfo` for a report. `macModel` is passed in rather
        /// than read here: this function decides how to shape a report, and
        /// has to stay callable in tests with any model string, so the live
        /// `sysctlbyname` read is somebody else's job. Callers fetch it via
        /// `DarwinSystemInfo.fetchMacModel()` in `WhatCableDarwinBackend` and
        /// pass it in. `macOSVersion` stays here because `ProcessInfo` is
        /// portable Foundation, not Darwin-only.
        public static func current(macModel: String) -> SystemInfo {
            SystemInfo(macModel: macModel, macOSVersion: fetchOSVersion())
        }

        private static func fetchOSVersion() -> String {
            let v = ProcessInfo.processInfo.operatingSystemVersion
            return "\(v.majorVersion).\(v.minorVersion).\(v.patchVersion)"
        }
    }

    /// Build a payload from a cable e-marker identity. Returns nil if the
    /// identity isn't a cable endpoint (SOP' / SOP'').
    public static func payload(
        for identity: USBPDSOP,
        includeSystemInfo: Bool = false,
        macModel: String = "unknown",
        appVersion: String = AppInfo.version,
        cioCapability: CIOCableCapability? = nil,
        port: AppleHPMInterface? = nil
    ) -> Payload? {
        let isCable = identity.endpoint == .sopPrime || identity.endpoint == .sopDoublePrime
        guard isCable else { return nil }
        return Payload(
            cable: CableFingerprint(identity: identity, port: port),
            system: includeSystemInfo ? SystemInfo.current(macModel: macModel) : nil,
            appVersion: appVersion,
            cioCapability: cioCapability
        )
    }

    /// Issue endpoint the report is filed against.
    public static let issueBaseURL = URL(string: "https://github.com/darrylmorley/whatcable/issues/new")!

    /// Plain-English label for a `typeSource` value. The report markdown is
    /// machine-read and not localised, exactly like the rows around it.
    static func typeSourceLabel(_ source: String) -> String {
        switch source {
        case "portController": return "port controller"
        case "layoutContradiction": return "e-marker layout contradiction"
        default: return source
        }
    }

    /// Map a VDO array index to its role per the USB-PD spec layout for a
    /// passive / active cable Discover Identity response. Anything past the
    /// known indices is "Other" so we still surface the raw value.
    public static func vdoRoleLabel(at index: Int) -> String {
        switch index {
        case 0: return "ID Header"
        case 1: return "Cert Stat"
        case 2: return "Product"
        case 3: return "Cable"
        case 4: return "Active Cable VDO2"
        default: return "Other"
        }
    }
}

extension CableReport.Payload {
    /// Markdown body that gets dropped into the cable-report issue template.
    /// Format is intentionally stable so future tooling can parse reports
    /// back into a curated rules file.
    public var markdown: String {
        var lines: [String] = []
        lines.append("### Cable e-marker fingerprint")
        lines.append("")
        lines.append("| Field | Value |")
        lines.append("|---|---|")
        if cable.hasEmarker && cable.vdos.isEmpty {
            // E-marker present but its identity was not read on this
            // connection (see the note below). Don't emit a 0x0000 vendor /
            // product, which reads as a real but blank fingerprint. A non-hex
            // value also makes sync-cable-reports skip it rather than file a
            // bogus zeroed row.
            lines.append("| Vendor ID | not read on this connection |")
            lines.append("| Product ID | not read on this connection |")
        } else {
            lines.append("| Vendor ID
```

### Core Architecture Module: `Sources/WhatCableCore/Cable/CableTrust.swift`
```
import Foundation

/// The trust verdict for a cable, as a single tier plus the evidence behind
/// it. Carries no user-facing copy (that arrives in the UI phase, the same
/// way `DataLinkDiagnostic` deferred its wording).
///
/// **Behaviour-first model** (see the private design note "cable-trust-model"). Trust is
/// whether the cable *delivers what it claims*, not whether its e-marker bits
/// are internally tidy. Running the static-flag model against the real cable
/// corpus showed that spec-encoding flags fire on genuine hardware (Apple's
/// own cables among them), so those flags are **notes only** here; they never
/// set the tier.
///
/// **Phase 1 (this type) produces green or amber only.**
/// - Green: we have *watched the cable deliver its claim* (the live link
///   carried its claimed speed, or a PD contract carried its full rated
///   power). Earns green even with a zeroed vendor ID: performance outranks
///   pedigree. Registration alone is **not** enough, because green is a claim
///   of proof and registration isn't proof of delivery.
/// - Amber: unverified. Nothing demanding has been connected, or the maker
///   can't be corroborated. Not a fault, never "suspicious."
///
/// Red ("isn't performing as expected") is Phase 2: it needs attributed,
/// *corroborated* non-delivery (repeat failure or overcurrent), which depends
/// on session-quality monitoring. This type never emits red yet.
public struct CableTrust: Hashable {
    public enum Tier: String, Hashable, Sendable {
        /// Watched delivering its claim.
        case green
        /// Unverified: nothing to confirm, or maker can't be corroborated.
        case amber
        /// Demonstrably not delivering. Reserved for Phase 2 (behavioural,
        /// built on session monitoring); not produced by this type yet.
        case red
    }

    /// Which behavioural axes confirmed delivery. Non-empty only on green.
    public enum Dimension: String, Hashable, Sendable {
        /// The live data link carried the cable's full claimed speed.
        case data
        /// A PD contract carried at or above the cable's full rated power.
        case power
    }

    public let tier: Tier

    /// The axes that confirmed delivery (green only). Tells the UI whether to
    /// say "we've seen it carry 40 Gbps", "its full 100 W", or both.
    public let confirmedBy: Set<Dimension>

    /// Static e-marker flags that fired. **Informational notes only**; they
    /// do not affect the tier. Rendered as hedged "unusual" detail.
    public let flags: [TrustFlag]

    /// Whether the vendor ID is USB-IF registered. Informational (drives the
    /// amber "registered vendor, not yet seen to perform" note); not a tier
    /// driver, because registration is an assumption of genuineness, not
    /// proof of delivery.
    public let vendorRegistered: Bool

    /// The live link disagrees with the e-marker's claim. A pointer for the
    /// UI ("see the Negotiation breakdown"); it gates off confirmation (we
    /// won't claim delivery while readings conflict) but never itself sets a
    /// tier.
    public let contradiction: Bool

    /// True when green was earned by watching the cable perform.
    public var isConfirmed: Bool { tier == .green }

    // MARK: Primitive init (unit-tested directly)

    /// - Parameters:
    ///   - flags: the static e-marker trust flags (notes only).
    ///   - vendorRegistered: whether the vendor ID is in the USB-IF list.
    ///   - dataConfirmed: the live link carried the cable's full claimed speed.
    ///   - powerConfirmed: a PD contract carried the cable's full rated power.
    ///   - contradiction: the link and e-marker disagree (gates confirmation).
    ///   - sessionFailed: session monitoring corroborated non-delivery
    ///     (repeated/sustained data degradation or out-of-spec resistance
    ///     under load). This is the only path to red. It outranks
    ///     confirmation: a cable that performed earlier but then demonstrably
    ///     failed is red, not green.
    public init(
        flags: [TrustFlag],
        vendorRegistered: Bool,
        dataConfirmed: Bool,
        powerConfirmed: Bool,
        contradiction: Bool,
        sessionFailed: Bool = false
    ) {
        self.flags = flags
        self.vendorRegistered = vendorRegistered
        self.contradiction = contradiction

        // Corroborated non-delivery wins outright. Red is never "confirmed
        // delivering", so it carries no confirmed dimensions.
        if sessionFailed {
            self.tier = .red
            self.confirmedBy = []
            return
        }

        // A live disagreement between the e-marker and the link gates off
        // confirmation: we won't claim the cable delivered while two readings
        // contradict each other.
        var confirmed: Set<Dimension> = []
        if !contradiction {
            if dataConfirmed { confirmed.insert(.data) }
            if powerConfirmed { confirmed.insert(.power) }
        }

        if confirmed.isEmpty {
            self.tier = .amber
            self.confirmedBy = []
        } else {
            self.tier = .green
            self.confirmedBy = confirmed
        }
    }
}

extension CableTrust {
    // MARK: Convenience init (derives the behavioural signals)

    /// Build a verdict from the static report plus the live diagnostics.
    /// Derivation lives in one tested place.
    ///
    /// - Parameters:
    ///   - report: the static e-marker trust report (its flags become notes).
    ///   - vendorRegistered: `VendorDB.isRegistered(vendorID)`.
    ///   - dataLink: the port's data-link diagnostic, or nil when there's no
    ///     active link to judge.
    ///   - negotiatedWatts: the winning PD contract's wattage, or nil.
    ///   - ratedWatts: the cable e-marker's rated wattage, or nil.
    ///   - sessionVerdict: the running `SessionMonitor` verdict for this
    ///     connection, or nil when nothing is being watched. Only
    ///     `.notPerforming` drives red; `.caution` / `.performing` leave the
    ///     tier to the green/amber logic (a caution is not yet a conviction).
    public init(
        report: CableTrustReport,
        vendorRegistered: Bool,
        dataLink: DataLinkDiagnostic?,
        negotiatedWatts: Int?,
        ratedWatts: Int?,
        sessionVerdict: SessionMonitor.Verdict? = nil
    ) {
        // `.fine` can fire from the host/device floor with no cable speed
        // claim involved. Only treat it as confirmation when the cable
        // actually advertised a speed the link could meet, or we'd assert
        // "delivered its claim" for a claim the cable never made.
        let hasCableSpeedClaim = dataLink?.facts.cableGbps != nil
        let behaviour = CableTrust.behaviour(
            for: dataLink?.bottleneck,
            hasCableSpeedClaim: hasCableSpeedClaim
        )

        // Power is confirmed only when we've watched the cable carry its full
        // rated power. Carrying less is an honest lower bound (useful copy)
        // but not confirmation of the rating.
        let powerConfirmed: Bool
        if let negotiated = negotiatedWatts, let rated = ratedWatts, rated > 0 {
            powerConfirmed = negotiated >= rated
        } else {
            powerConfirmed = false
        }

        self.init(
            flags: report.flags,
            vendorRegistered: vendorRegistered,
            dataConfirmed: behaviour.dataConfirmed,
            powerConfirmed: powerConfirmed,
            contradiction: behaviour.contradiction,
            sessionFailed: sessionVerdict == .notPerforming
        )
    }

    /// Map a data-link bottleneck to the two behavioural booleans. Extracted
    /// so the rules are testable without building a full `DataLinkDiagnostic`.
    ///
    /// Data is confirmed only by two cases: the link ran right up to the
    /// cable's own rating (`.cableLimit`, which only fires when a cable claim
    /// exists), or it ran at the fastest the parties support (`.fine`) AND the
    /// cable advertised a speed. `.fine` alone isn't enough: it can come from
    /// the host/device floor with no cable claim, and confirming a claim the
    /// cable never made would be a false green. `.cableContradictsActive` is
    /// the e-marker and link disagreeing with no tie-breaker: a pointer, not
    /// confirmation. Every other case is someone else's limit (host, device)
    /// or an unattributable shortfall, none of which is the cable's fault, so
    /// none confirm and none contradict.
    ///
    /// - Parameter hasCableSpeedClaim: whether the cable advertised a usable
    ///   speed (from its e-marker or the controller). Gates the `.fine` case.
    public static func behaviour(
        for bottleneck: DataLinkDiagnostic.Bottleneck?,
        hasCableSpeedClaim: Bool
    ) -> (dataConfirmed: Bool, contradiction: Bool) {
        switch bottleneck {
        case .cableLimit:
            return (true, false)
        case .fine:
            return (hasCableSpeedClaim, false)
        case .cableContradictsActive:
            return (false, true)
        case .blockedBySecurity:
            // A security block is not a cable-trust signal: the cable's
            // capabilities are not in question, only the user's approval state.
            return (false, false)
        case .hostLimit, .deviceLimit, .degraded, .unknownCable, .none:
            return (false, false)
        }
    }
}

```

### Core Architecture Module: `Sources/WhatCableCore/Cable/CableTrustReport.swift`
```
import Foundation

/// Heuristic flags raised against a cable's e-marker data. We trust the
/// e-marker by design, so wording is hedged: "looks unusual," never "this
/// cable is fake." A blank vendor ID in particular reads as a calm note
/// when the rest of the e-marker is well-formed (see `zeroVendorID`); it
/// only escalates to a warning when other capability data is inconsistent.
public struct CableTrustReport: Hashable {
    public let flags: [TrustFlag]

    public var isEmpty: Bool { flags.isEmpty }

    public init(flags: [TrustFlag]) {
        self.flags = flags
    }

    /// Build a report from an SOP' / SOP'' e-marker identity. Returns an
    /// empty report when no flags fire so callers can decide whether to
    /// render anything.
    ///
    /// - Parameters:
    ///   - identity: the cable's e-marker (SOP' / SOP'') Discover Identity.
    ///   - partner: the same port's SOP/partner identity, when present. A
    ///     cable plugged in on its own can answer at the SOP address and
    ///     declare a registered vendor there even though its e-marker reads
    ///     a blank vendor ID. In that case the cable does carry a vendor
    ///     identity, so the blank-e-marker reading is a neutral note, not a
    ///     counterfeit signal. See issue #250.
    public init(identity: USBPDSOP, partner: USBPDSOP? = nil) {
        guard identity.endpoint == .sopPrime || identity.endpoint == .sopDoublePrime else {
            self.flags = []
            return
        }

        // The e-marker endpoint can be present with no identity VDOs read: a
        // connection at 3A or below, with no Thunderbolt, never wakes the
        // e-marker, so its vendor ID parses as 0 with no capability data. That
        // is "not read on this connection", not a blank or suspicious cable,
        // and there is nothing to judge. Emit no flags so we don't fire a
        // false zeroVendorID warning. A genuinely zeroed cable still carries
        // its VDOs (a populated ID header and Cable VDO), so it is unaffected.
        guard !identity.vdos.isEmpty else {
            self.flags = []
            return
        }

        // Belt and braces for issue #542. The flag catalogue below judges
        // cable e-marker data, and a VCONN-powered device's VDOs are not
        // that, so there is nothing here to judge. Strict `isCable`, not the
        // looser `identifiesAsCable` heuristic: the point is to exclude
        // responders that positively declare a non-cable product type.
        guard identity.idHeader?.isCable == true else {
            self.flags = []
            return
        }

        var collected: [TrustFlag] = []

        // Does the plug (SOP partner) declare itself a cable with a
        // USB-IF-registered vendor ID? Only then does the partner identity
        // belong to *this cable* (not a connected device), so only then can
        // it soften a blank e-marker VID. We require registration, not just
        // a non-zero value: a registered VID is real proof of a known maker.
        //
        // We additionally refuse to soften when the plug's DFP product type
        // decodes as a Power Brick (DFP raw 3, USB PD R3.2 Table 6.34). A
        // registered charger on the far end of a VID-less cable is a connected
        // device, not the cable itself, so its VID says nothing about the
        // cable's origin — crediting it would present the brick's maker (Anker,
        // Apple, Samsung, …) as the cable's. The raw-DFP-3 bit pattern also
        // matches non-compliant cables that put their UFP cable type in the
        // DFP field; those lose the partner note as a result but keep a calm
        // zeroVendorID note rather than a counterfeit warning. The DFP raw 4
        // (active-cable lookalike) case still softens, since `.reserved4` is
        // not a real product type.
        let partnerIsRegisteredCable = partner.map {
            $0.identifiesAsCable
                && $0.idHeader?.dfpProductType != .powerBrick
                && $0.vendorID != 0
                && VendorDB.isRegistered($0.vendorID)
        } ?? false

        // A blank vendor ID reads very differently depending on whether the
        // rest of the e-marker holds up. A cable that still presents a
        // well-formed Cable VDO (in-spec capability bits, no decode warnings)
        // but no vendor ID is overwhelmingly a genuine cable that simply
        // never had a USB-IF VID burned in: across the customer-probe corpus,
        // every zeroed-VID cable pairs the blank ID with a valid capability
        // word (e.g. issue #252's Native Union 240W cable). A blank ID with a
        // missing or malformed VDO is the shape that actually warrants
        // caution. This corroboration drives the flag's severity, note vs
        // warning, not whether it fires.
        let cableVDOCorroborates = identity.cableVDO.map { $0.decodeWarnings.isEmpty } ?? false

        // Vendor ID handling:
        //   0x0000: no value. Fires zeroVendorID UNLESS the plug identifies
        //           the same cable as a registered vendor, in which case it's
        //           a neutral note (the cable does have an identity, just at a
        //           different address).
        //   0xFFFF: spec-defined "vendor opted out of USB-IF registration."
        //           Legitimate per spec, so this is neutral metadata, not a
        //           trust flag. Surfaced via the vendor-name path (see
        //           VendorDB.name) so the UI describes it without a warning.
        //   anything else not in the bundled USB-IF list: if the VID still
        //           resolves to a recognised maker via the community usb.ids
        //           list, that is a neutral note (vidCommunityKnownNotUSBIF).
        //           If it resolves to nothing (or only the junk "Unknown"
        //           name), it fires the vidNotInUSBIFList warning (H3).
        if identity.vendorID == 0 {
            if partnerIsRegisteredCable, let partner {
                collected.append(.eMarkerVIDBlankRegisteredPartner(partner.vendorID))
            } else {
                collected.append(.zeroVendorID(corroborated: cableVDOCorroborates))
            }
        } else if identity.vendorID == 0xFFFF {
            // Intentionally no flag.
        } else if !VendorDB.isRegistered(identity.vendorID) {
            // The VID is not in our bundled USB-IF list. Two sub-cases: a
            // recognised maker from the community usb.ids list (a real brand
            // our subset simply lacks) reads as a calm note; a VID that
            // resolves to nothing, or to a placeholder name, keeps the
            // warning, since on a clone cable that is the shape worth a
            // closer look. The usb.ids list carries a few placeholders
            // ("Unknown", "Prototype product Vendor ID") that must not soften.
            let name = VendorDB.name(for: identity.vendorID)
            let recognisedBrand = name.map {
                $0 != "Unknown" && !$0.contains("Vendor ID")
            } ?? false
            if recognisedBrand {
                collected.append(.vidCommunityKnownNotUSBIF(identity.vendorID))
            } else {
                collected.append(.vidNotInUSBIFList(identity.vendorID))
            }
        }

        if let cv = identity.cableVDO {
            for warning in cv.decodeWarnings {
                switch warning {
                case .reservedSpeedEncoding(let bits):
                    collected.append(.reservedSpeedEncoding(bits))
                case .reservedCurrentEncoding(let bits):
                    collected.append(.reservedCurrentEncoding(bits))
                case .reservedCableLatencyEncoding(let bits):
                    collected.append(.reservedCableLatencyEncoding(bits))
                case .invalidVDOVersion(let bits):
                    collected.append(.invalidVDOVersion(bits))
                case .invalidCableTermination(let bits):
                    collected.append(.invalidCableTermination(bits))
                case .eprClaimedWithLowMaxVoltage:
                    collected.append(.eprClaimedWithLowMaxVoltage)
                }
            }
        }

        self.flags = collected
    }
}

public enum TrustFlag: Hashable {
    /// How strongly a flag should read. A `.warning` is a real "this looks
    /// unusual" signal; a `.note` is neutral, informational context that
    /// happens to live in the same list (so the UI can render it calmly
    /// rather than as an alarm).
    public enum Severity: Hashable {
        case note
        case warning
    }

    /// E-marker present but vendor ID is zero. Many genuine cables ship
    /// without a USB-IF vendor ID, so this is not a fault on its own. The
    /// associated `corroborated` flag is true when the cable still presents
    /// a well-formed Cable VDO (real capability bits, no decode warnings):
    /// in that case the blank ID is a calm `.note`. When the VDO is missing
    /// or malformed, `corroborated` is false and the flag reads as a
    /// `.warning`, since a blank ID alongside bad capability data is the
    /// shape worth a closer look.
    ///
    /// Note: the spec-defined sentinel `0xFFFF` (vendor opted out of
    /// USB-IF registration) is intentionally NOT a TrustFlag: it's
    /// allowed by the PD spec, so flagging it as a warning would be
    /// misleading. It's surfaced via VendorDB / the cable report instead.
    case zeroVendorID(corroborated: Bool)

    /// The e-marker's vendor ID is blank, but the plug (SOP partner)
    /// identifies this same cable as a USB-IF-registered vendor. The cable
    /// does carry a vendor identity, so this is a neutral note, not a
    /// counterfeit signal. Associated value is the plug's registered VID.
    case eMarkerVIDBlankRegisteredPartner(Int)

    /// Cable VDO speed field uses a reserved bit pattern (5, 6, or 7).
    /// Real e-marker chips shouldn't 
```

### Core Architecture Module: `Sources/WhatCableCore/Cable/SessionMonitor.swift`
```
import Foundation

/// Watches one connected cable over time and decides whether it is actually
/// *delivering* what it claims. This is the bedrock for the trust model's
/// red tier (see `research/cable-trust-model.md`): a single bad reading is
/// never enough to convict a cable, so the verdict is built from corroborated
/// evidence accumulated across a connection, not from one snapshot.
///
/// The model is deliberately a value type fed one observation at a time. The
/// platform watcher owns a `var monitor = SessionMonitor()` and calls
/// `monitor.record(_:)` each poll; the verdict is then read off `verdict`.
/// Keeping it pure (no `Date`, no IOKit, no I/O) is what lets the replay
/// tests drive a whole session as a plain array of observations and assert
/// exactly when it does, and does not, go red.
///
/// **Asymmetry (load-bearing).** Measurement can *confirm* delivery cheaply
/// but must only *convict* on corroborated evidence:
/// - one transient bad poll (a reseat, a current spike) never reaches red,
/// - a host or device limit is never the cable's fault and never reaches red,
/// - red needs either a degradation that *repeats* (dropped, recovered,
///   dropped again) or one that is *sustained* well past a debounce window,
///   or resistance that stays out of the spec budget under load.
public struct SessionMonitor: Equatable, Sendable {

    /// What a single poll says about whether the cable delivered its claim on
    /// the data link. Derived from `DataLinkDiagnostic.Bottleneck` via
    /// `DataDelivery.from(_:hasCableSpeedClaim:)` so the rules live in one
    /// tested place, the same way `CableTrust.behaviour(...)` does it.
    public enum DataDelivery: Equatable, Sendable {
        /// The link carried the cable's full claimed speed (or ran right up
        /// to the cable's own rating). Evidence the cable performs.
        case confirmed
        /// The link came up below what the cable claims, on a path where the
        /// host and device could both go faster. The cable (or its
        /// connection) is the honest suspect. One of these alone is a
        /// caution, not a conviction.
        case belowClaim
        /// Nothing demanding to judge: the cap is the host or the device, the
        /// cable made no claim, or the readings merely disagree. Neither
        /// confirms nor degrades.
        case notApplicable
    }

    /// One poll's worth of evidence. `fingerprint` identifies the connection
    /// (port + cable). When it changes, a different cable is plugged in and
    /// the session resets, so two cables' evidence can never be merged.
    public struct Observation: Equatable, Sendable {
        public let fingerprint: String
        public let dataDelivery: DataDelivery
        /// The resistance tier, but only when the estimate is `stable`; pass
        /// `nil` otherwise (a converging or unreliable estimate is no
        /// evidence). See `CableResistanceEstimate.tier(ratedFiveA:)`.
        public let resistanceTier: CableResistanceEstimate.Tier?
        /// The port controller's lifetime overcurrent trip count
        /// (`AppleHPMInterface.overcurrentCount`), or `nil` when unknown. The
        /// monitor watches the *in-session delta*: the count when the cable
        /// was plugged in is the baseline, and any rise while it stays plugged
        /// is a real overcurrent event on this connection.
        public let overcurrentCount: Int?
        /// The port controller's lifetime hard-reset count
        /// (`PortHealthCounters.hardResetCount`), or `nil` when unknown.
        /// Read as an in-session delta, exactly like `overcurrentCount`: the
        /// count at plug-in is the baseline and only a rise while the cable
        /// stays connected is evidence about this connection.
        public let hardResetCount: Int?
        /// The port controller's lifetime attach count
        /// (`PortHealthCounters.attachCount`), or `nil` when unknown. The
        /// companion to `hardResetCount`: a rise here means someone
        /// re-seated the connector, which explains a reset rather than
        /// indicting the cable.
        public let attachCount: Int?

        public init(
            fingerprint: String,
            dataDelivery: DataDelivery,
            resistanceTier: CableResistanceEstimate.Tier?,
            overcurrentCount: Int? = nil,
            hardResetCount: Int? = nil,
            attachCount: Int? = nil
        ) {
            self.fingerprint = fingerprint
            self.dataDelivery = dataDelivery
            self.resistanceTier = resistanceTier
            self.overcurrentCount = overcurrentCount
            self.hardResetCount = hardResetCount
            self.attachCount = attachCount
        }
    }

    /// The running assessment of the current connection.
    public enum Verdict: String, Equatable, Sendable {
        /// No corroborated problem. Either confirmed delivery or simply
        /// nothing demanding has stressed the cable yet.
        case performing
        /// One degradation or one out-of-spec reading has been seen, but not
        /// enough to convict. A soft heads-up, never the cable's fault yet.
        case caution
        /// Corroborated non-delivery: repeated or sustained data degradation,
        /// or resistance out of the spec budget under load. This is the
        /// behavioural red tier. Wording stays observational ("isn't
        /// performing as expected"), never "fake".
        case notPerforming
    }

    // MARK: Debounce thresholds
    //
    // These are conservative on purpose (erring toward never convicting a
    // good cable) and will be tuned once the engine has watched real
    // hardware. At a ~2s poll, a streak of 3 is roughly 6 seconds.

    /// A single degradation episode this long (consecutive `belowClaim`
    /// polls with no recovery) counts as sustained, not transient.
    static let sustainedDegradationPolls = 3
    /// This many separate degradation episodes (each ended by a recovery)
    /// counts as repeating, the classic marginal-cable flap.
    static let repeatedEpisodeCount = 2
    /// Consecutive stable out-of-spec resistance readings before resistance
    /// counts as a real fault rather than one transient under a current spike.
    static let sustainedHighResistancePolls = 2
    /// The in-session hard-reset delta has to reach this before the ratio
    /// rule can fire. One reset is ordinary renegotiation; two or more with
    /// no re-seat to explain them is the shape worth flagging.
    static let minimumHardResetDelta = 2

    // MARK: Accumulated state (reset on a fingerprint change)

    private var fingerprint: String?
    /// Distinct data-degradation episodes seen so far. An episode opens on
    /// the first `belowClaim` and closes only on a `confirmed` recovery, so a
    /// gap of `notApplicable` polls does not split one episode in two.
    private var dataEpisodeCount = 0
    private var inDataEpisode = false
    private var currentEpisodePolls = 0
    private var longestEpisodePolls = 0
    /// Consecutive stable out-of-spec resistance readings.
    private var highResistanceStreak = 0
    private var longestHighResistanceStreak = 0
    /// The overcurrent trip count when this connection's first count was
    /// seen. The delta against the latest count is the events on this cable.
    private var overcurrentBaseline: Int?
    private var overcurrentEvents = 0
    /// Baselines for the lifetime hard-reset and attach counters, taken
    /// together from the first observation that carries both. The rule
    /// compares two deltas, so they only mean something anchored at the same
    /// instant: an observation carrying one counter without the other sets
    /// no baseline at all.
    private var hardResetBaseline: Int?
    private var attachBaseline: Int?
    private var hardResetEvents = 0
    private var attachEvents = 0
    /// Total observations recorded this session (lets the UI show "watched
    /// for N polls" without the engine needing a clock).
    public private(set) var observationCount = 0

    public init() {}

    /// Fold one poll into the session. Returns the resulting verdict for
    /// convenience; it is also available on `verdict`.
    @discardableResult
    public mutating func record(_ observation: Observation) -> Verdict {
        // A different cable on the line is a different session. Reset before
        // recording so the new cable starts from a clean slate.
        if observation.fingerprint != fingerprint {
            reset(to: observation.fingerprint)
        }

        observationCount += 1
        recordDataDelivery(observation.dataDelivery)
        recordResistance(observation.resistanceTier)
        recordOvercurrent(observation.overcurrentCount)
        recordHardResets(count: observation.hardResetCount, attaches: observation.attachCount)
        return verdict
    }

    private mutating func reset(to fingerprint: String) {
        self.fingerprint = fingerprint
        dataEpisodeCount = 0
        inDataEpisode = false
        currentEpisodePolls = 0
        longestEpisodePolls = 0
        highResistanceStreak = 0
        longestHighResistanceStreak = 0
        overcurrentBaseline = nil
        overcurrentEvents = 0
        hardResetBaseline = nil
        attachBaseline = nil
        hardResetEvents = 0
        attachEvents = 0
        observationCount = 0
    }

    private mutating func recordDataDelivery(_ delivery: DataDelivery) {
        switch delivery {
        case .belowClaim:
            if !inDataEpisode {
                inDataEpisode = true
                dataEpisodeCount += 1
                currentEpisodePolls = 0
            }
            currentEpisodePolls += 1
            longestEpisodePolls = max(longestEpisodePolls, currentEpisodePolls)
        case .confirmed:
            // A clean recovery ends the current episode. The next degradation
            // will count as a separate
```

### Core Architecture Module: `Sources/WhatCableCore/Database/CableDB.swift`
```
import Foundation
import SQLite3

/// Read-only SQLite-backed lookup for vendors and known cables.
///
/// Loaded lazily on first use from the bundled `whatcable.db`. All rows
/// are read into in-memory dictionaries on init, then the database handle
/// is closed. For ~14k vendors and a handful of cables this is a few
/// hundred KB of resident memory, same as the old TSV loader.
///
/// Uses the system SQLite3 C API (a macOS system framework), so there's
/// no SPM dependency to add.
public enum CableDB {
    /// Vendor entry with provenance tracking.
    struct VendorEntry {
        let name: String
        /// "usbif", "usbids", or "manual".
        let source: String
    }

    private static let store: Store = Store.load()

    /// Look up a vendor name by VID. Returns names from any source
    /// (USB-IF, usb.ids, manual). Returns nil for unknown VIDs and
    /// for VID 0 (which is filtered at the presentation layer by
    /// `VendorDB`, not here).
    public static func vendorName(vid: Int) -> String? {
        store.vendors[vid]?.name
    }

    /// True only if the VID is in USB-IF's official published list.
    /// Used by `CableTrustReport` to decide whether to fire the
    /// `vidNotInUSBIFList` flag. A VID present via usb.ids or manual
    /// override returns false here, preserving the trust signal
    /// semantics.
    public static func isUSBIFRegistered(_ vid: Int) -> Bool {
        store.vendors[vid]?.source == "usbif"
    }

    /// Look up known cables by identity: the (VID, PID) pair, discriminated
    /// by Cable VDO when more than one row shares that pair.
    ///
    /// Identity is still the VID + PID (see #161): a zero VID or zero PID
    /// cannot be pinned to a brand, so both return an empty array. (A
    /// non-zero VID with a zero PID still resolves the silicon vendor via
    /// VendorDB, but never a curated retail brand.)
    ///
    /// One (VID, PID) pair can now curate more than one row, for two
    /// distinct reasons:
    /// - **Capability variants** (#239): one PID identifies the e-marker
    ///   chip rather than the cable model, so cables of different capability
    ///   (e.g. a 3 A and a 5 A tier) ship under the same VID + PID and are
    ///   told apart only by Cable VDO.
    /// - **Same OEM cable, different retail brands** (#505): the identical
    ///   fingerprint, VID + PID + Cable VDO all matching, sold under more
    ///   than one sleeve brand.
    ///
    /// `cableVDO` resolves the first case: pass the cable's actual Cable VDO
    /// raw value (0 if the cable has none). If any curated row's Cable VDO
    /// matches exactly, only those rows are returned (a variant match, which
    /// may still be more than one row for the #505 case). Otherwise, if any
    /// curated row was entered with no Cable VDO recorded (0), those rows are
    /// returned as an unversioned fallback. Otherwise the cable's VDO doesn't
    /// match any curated variant, and this returns nothing rather than
    /// guessing: an unknown variant must not inherit another variant's brand.
    ///
    /// This does NOT reopen #239: the Cable VDO is only ever used to
    /// discriminate between variants that already matched on VID + PID. It
    /// is still never an identity key on its own, and it never widens a
    /// match to a different VID or PID.
    public static func curatedCables(
        vid: Int,
        pid: Int,
        cableVDO: UInt32
    ) -> [CuratedCable] {
        guard vid != 0, pid != 0 else { return [] }
        let rows = store.cables[CableKey(vid: vid, pid: pid)] ?? []
        let exactMatch = rows.filter { $0.cableVDO == cableVDO }
        if !exactMatch.isEmpty { return exactMatch }
        return rows.filter { $0.cableVDO == 0 }
    }

    /// USB-IF certification listings for a cable's Cert Stat XID.
    ///
    /// The XID is the 32-bit certification ID the e-marker reports (VDO[1],
    /// `PDVDO.CertStat.xid`). A single XID can return several listings:
    /// rebrands and related models share one certificate.
    ///
    /// This is neutral provenance ("who certified it, is it listed"), never
    /// a fraud verdict. An XID of 0 (or simply absent from the registry) is
    /// normal and returns an empty array. See research/usb-if-registry.md.
    public static func certifications(forXID xid: UInt32) -> [CableCert] {
        guard xid != 0 else { return [] }
        return displayable(store.certs[Int(xid)] ?? [])
    }

    /// Single choke point that drops unusable listings before any surface
    /// (PortSummary text, JSON) sees them. A listing with an empty company is
    /// a build-data defect (a malformed / schema-changed registry row) that
    /// would otherwise render as a bogus "USB-IF certified. Manufacturer:"
    /// line with nothing after it. The build script already refuses to store
    /// such rows; this is the runtime backstop. Exposed for tests.
    static func displayable(_ certs: [CableCert]) -> [CableCert] {
        certs.filter { !$0.company.isEmpty }
    }

    /// Number of vendor entries loaded. Exposed for tests.
    public static var vendorCount: Int { store.vendors.count }

    /// Total number of cable entries loaded (counts every row, not
    /// unique fingerprints). Exposed for tests.
    public static var cableCount: Int {
        store.cables.values.reduce(0) { $0 + $1.count }
    }

    /// Number of distinct (VID, PID, Cable VDO) fingerprints.
    ///
    /// `store.cables` groups by (VID, PID) only (see `CableKey`), so its
    /// `.count` is the number of distinct VID+PID pairs, not fingerprints:
    /// a pair curating two capability variants (different Cable VDO, e.g.
    /// Chant Sincere's 3A/5A rows) is one VID+PID group but two
    /// fingerprints, while a pair curating two brands on the identical
    /// fingerprint (#505: Anker Prime + UGREEN, same Cable VDO) is one
    /// VID+PID group and one fingerprint despite having two rows. Summing
    /// the distinct Cable VDO values within each group counts fingerprints
    /// correctly in both cases.
    public static var fingerprintCount: Int {
        store.cables.values.reduce(0) { $0 + Set($1.map(\.cableVDO)).count }
    }

    /// Number of distinct (VID, PID) pairs with at least one curated row.
    /// This is what `fingerprintCount` used to (incorrectly) return before
    /// it was fixed to count Cable VDO variants separately. Exposed
    /// (non-public) only so a test can show `fingerprintCount > pairCount`
    /// on real data where a VID+PID pair curates more than one capability
    /// variant. See #239, #505.
    static var pairCount: Int { store.cables.count }

    /// Number of distinct XIDs with at least one certification listing.
    /// Exposed for tests.
    public static var certXIDCount: Int { store.certs.count }
}

/// A cable identified by user reports and curated into the database.
public struct CuratedCable {
    public let brand: String
    /// The raw Cable VDO this row was curated against (0 when the row was
    /// entered without one). Used by `CableDB.curatedCables` to discriminate
    /// between capability variants sharing one (VID, PID). See #239.
    public let cableVDO: UInt32
    public let speed: String
    public let power: String
    public let type: String
    public let issueURL: String
}

/// One USB-IF certification listing for a cable, compiled offline from the
/// public certified-products registry. Neutral provenance only.
public struct CableCert {
    /// The certifying company. Usually the ODM / silicon maker (e.g.
    /// "Lintes Technology", "ACON"), NOT the retail brand on the box.
    public let company: String
    /// The certified model / part number.
    public let model: String
    /// "Pass" or "Obsolete".
    public let status: String
    /// Certification date as an ISO string. May be empty when unknown.
    public let certDate: String
    /// USB-IF vendor ID for this listing, when known (nil for listings the
    /// per-XID endpoint didn't cover). A match against the cable's own
    /// e-marker VID is a mild CONFIRMING signal; a mismatch is NOT a fraud
    /// signal (ODM rebrands legitimately differ). Never present the inverse.
    public let vendorID: Int?

    public init(company: String, model: String, status: String, certDate: String, vendorID: Int?) {
        self.company = company
        self.model = model
        self.status = status
        self.certDate = certDate
        self.vendorID = vendorID
    }
}

// MARK: - Internal types

private struct CableKey: Hashable {
    let vid: Int
    let pid: Int
}

private struct Store {
    let vendors: [Int: CableDB.VendorEntry]
    let cables: [CableKey: [CuratedCable]]
    let certs: [Int: [CableCert]]

    static func load() -> Store {
        guard let url = Bundle.module.url(forResource: "whatcable", withExtension: "db")
                ?? findResourceURL(name: "whatcable", ext: "db") else {
            return Store(vendors: [:], cables: [:], certs: [:])
        }

        var db: OpaquePointer?
        defer { sqlite3_close(db) } // sqlite3_close(nil) is a documented no-op
        guard sqlite3_open_v2(
            url.path, &db, SQLITE_OPEN_READONLY | SQLITE_OPEN_NOMUTEX, nil
        ) == SQLITE_OK else {
            return Store(vendors: [:], cables: [:], certs: [:])
        }
        guard let db else {
            return Store(vendors: [:], cables: [:], certs: [:])
        }

        let vendors = loadVendors(db: db)
        let cables = loadCables(db: db)
        let certs = loadCerts(db: db)

        return Store(vendors: vendors, cables: cables, certs: certs)
    }

    private static func loadVendors(db: OpaquePointer) -> [Int: CableDB.VendorEntry] {
        var stmt: OpaquePointer?
        guard sqlite3_prepare_v2(
            db, "SELECT vid, name, source FROM vendors", -1, &stmt, nil
        ) == SQLITE_OK else {
            return [:]
        }
        defer { sqlite3_finalize(stmt) }

        var map: [Int: CableDB.Vendo
```

### Core Architecture Module: `Sources/WhatCableCore/Database/EmarkerSilicon.swift`
```
import Foundation

/// Vendor IDs belonging to the companies that make e-marker chips, as opposed
/// to the companies that make cables.
///
/// A cable whose e-marker was never reprogrammed answers Discover Identity
/// with its chip maker's default vendor ID, so the port card ends up naming
/// the silicon supplier as if it were the cable brand. 72 of 764 SOP'
/// readings in the corpus (9.4%, across 65 machines) carry one of these five
/// IDs, and 56 of those 72 also report product ID 0, the factory-default
/// shape.
///
/// All five resolve in the bundled `vendors` table with source `usbif`, so
/// this is a hint about where a name came from, not a fallback for a name
/// that is missing. It is a presentation hint only: it must never become a
/// trust signal or change a verdict, because a factory-default vendor ID is
/// ordinary on genuine hardware.
public enum EmarkerSilicon {
    /// Short vendor name when `vid` is an e-marker silicon maker's own VID,
    /// nil otherwise. The names are short because they read inside a sentence.
    public static func shortName(for vid: Int) -> String? {
        switch vid {
        case 0x315C: return "CPS"       // Chengdu Convenientpower Semiconductor
        case 0x2109: return "VIA"       // VIA Labs
        case 0x2E87: return "Injoinic"
        case 0x2E99: return "Hynetek"
        case 0x04B4: return "Cypress"
        default: return nil
        }
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #650** (2026-11-19): **[Bug] Separate controller information from cable information**
  *Symptoms*: ### What's wrong  I have a cable plugged in and this software identifies it simultaneously as 10 GB and 40 GB and 80 GB.  Please separate out:  - Controller information and speed (put next to port information at top) - Cable information (keep in the cable notes) - Link information (put below next to the monitor connection)  ### Mac model  M4 Pro MacBook Pro  ### macOS version  16  ### WhatCable version  0.5.14  ### Cable  Apple Thunderbolt 3 cable  ### What's plugged into the other end?  Viewsonic 24" TB monitor  ### `whatcable --json --raw` output  ```shell NONE ```  ### System Information cross-check (optional)  _No response_  ### How often does this happen?  Every time  ### Anything else  <img width="1512" height="949" alt="Image" src="https://github.com/user-attachments/assets/08ce31d9-8f88-44b0-9a74-8d5c6a170745" /> <img width="821" height="396" alt="Image" src="https://github.com/user-attachments/assets/7f48aa68-1f8b-4682-a6fe-a882b81cf60b" />
  **Post-Mortem & Fix Analysis**:
  > I mean... I sort of see your point, but all of those details you mentioned _are_ cable details. Technically. They're just a bit jumbled.  The cable is: * Capable of USB connections at up to 10 Gbps * Capable of Thunderbolt links at up to 80 Gbps * Currently serving as a 40 Gbps Thunderbolt link  All three of those things can be true at the same time. Arguably, a couple of them could be reworded. (like, "Cable Speed: USB 3.2 Gen 2 (10 Gbps)" doesn't make it clear enough that that's _only_ the USB speed rating for the cable, not the overall speed rating — of which there isn't just a single one.)  But it's not really any different from the details (also present in that same list) that the cable: * Is rated for up to 100W USB PD * Is connected to a charger advertising 97 W * Has negotiated a 97 W USB power transfer  And more crucially, the fact that the monitor advertises 40 Gbps, and the fact that the cable is currently CARRYING 40 Gbps, are completely different things that shouldn't be c
  > Today I learned that a cable can support a USB data rate and a thunderbolt sat rate and those are two independent numbers which can go up and down per cable.   ---  When I installed the software, my goal was:  1. Plug-in cable. 2. Identify capabilities of cable. 3. Print sticker.  The name of the software made me think that's what it would do. But actually, it does not.

- **Issue #641** (2026-10-10): **[Bug] A blank settings window opens at launch**
  *Symptoms*: ### What's wrong  On app launch a blank setting window opens: <img width="1042" height="625" alt="Image" src="https://github.com/user-attachments/assets/48bc5eb8-5e79-47f9-8490-9eef89653330" />  ### Mac model  Mac Studio M5 Max  ### macOS version  27.0.1  ### WhatCable version  1.5.0b9  ### Cable  _No response_  ### What's plugged into the other end?  _No response_  ### `whatcable --json --raw` output  ```shell N/A ```  ### System Information cross-check (optional)  _No response_  ### How often does this happen?  Every time  ### Anything else  _No response_
  **Post-Mortem & Fix Analysis**:
  > Hi @i0ntempest, this should be fixed in beta 10, just shipped along with improvements to power diagnostics.

### D4: Resource Lifecycle & Leak Defenses
- Memory allocation, socket lifecycle, and handle cleanup observed from bug fixes and PR deltas.

### D5: Boundary Deserialization & Encoding
- Schema deserialization, payload validation, and untrusted input guards.

### D6: Cross-Platform & Runtime Gotchas
- Platform variance, OS-specific gotchas, and environment discrepancies detected in issue reports.

### D7: Build, CI/CD, Deployment & Tooling
- Toolchain requirements, dependencies, and packaging specs verified against remote manifests.

### D8: Forensic Bug Fixes & Real Production Code Patches
Observed empirical fixes and code patches:

### Incident Patch 1: `9d4ad910` (2026-12-18)
**Commit Message**: Mirror from private (55be6185)

**File**: `.github/workflows/pages.yml` (removed, +0/-44)
```diff
@@ -1,44 +0,0 @@
-name: Deploy Pages
-
-on:
-  push:
-    branches: [main]
-  workflow_dispatch:
-
-permissions:
-  pages: write
-  id-token: write
-
-concurrency:
-  group: pages
-  cancel-in-progress: false
-
-jobs:
-  deploy:
-    name: Build and deploy to GitHub Pages
-    runs-on: ubuntu-latest
-    environment:
-      name: github-pages
-      url: ${{ steps.deployment.outputs.page_url }}
-
-    steps:
-      - uses: actions/checkout@v4
-        with:
-          submodules: false
-
-      - uses: oven-sh/setup-bun@v2
-
-      - name: Install dependencies
-        run: bun install --frozen-lockfile
-
-      - name: Build site
-        run: bun run site:build
-
-      - uses: actions/configure-pages@v5
-
-      - uses: actions/upload-pages-artifact@v3
-        with:
-          path: docs
-
-      - id: deployment
-        uses: actions/deploy-pages@v4
```

**File**: `.gitignore` (modified, +0/-4)
```diff
@@ -41,10 +41,6 @@ node_modules/
 # Local author crib sheet for the blog (gitignored by convention)
 BLOG.md
 
-# Decap CMS fallback media folder. The /admin uploader sends images to R2 via
-# the custom media library, but Decap still requires media_folder set. This
-# folder should never receive real files; ignore it just in case.
-src/blog/uploads/
 AGENTS.md
 
 # Wrangler / Miniflare local state (geolocates the developer)
```

**File**: `bun.lock` (removed, +0/-281)
```diff
@@ -1,281 +0,0 @@
-{
-  "lockfileVersion": 1,
-  "configVersion": 1,
-  "workspaces": {
-    "": {
-      "name": "whatcable-site",
-      "devDependencies": {
-        "@11ty/eleventy": "^3.0.0",
-        "@11ty/eleventy-plugin-rss": "^2.0.2",
-        "@11ty/eleventy-plugin-syntaxhighlight": "^5.0.0",
-      },
-    },
-  },
-  "packages": {
-    "@11ty/dependency-tree": ["@11ty/dependency-tree@4.0.2", "", { "dependencies": { "@11ty/eleventy-utils": "^2.0.1" } }, "sha512-RTF6VTZHatYf7fSZBUN3RKwiUeJh5dhWV61gDPrHhQF2/gzruAkYz8yXuvGLx3w3ZBKreGrR+MfYpSVkdbdbLA=="],
-
-    "@11ty/dependency-tree-esm": ["@11ty/dependency-tree-esm@2.0.4", "", { "dependencies": { "@11ty/eleventy-utils": "^2.0.7", "acorn": "^8.15.0", "dependency-graph": "^1.0.0", "normalize-path": "^3.0.0" } }, "sha512-MYKC0Ac77ILr1HnRJalzKDlb9Z8To3kXQCltx299pUXXUFtJ1RIONtULlknknqW8cLe19DLVgmxVCtjEFm7h0A=="],
-
-    "@11ty/eleventy": ["@11ty/eleventy@3.1.5", "", { "dependencies": { "@11ty/dependency-tree": "^4.0.2", "@11ty/dependency-tree-esm": "^2.0.4", "@11ty/eleventy-dev-server": "^2.0.8", "@11ty/eleventy-plugin-bundle": "^3.0.7", "@11ty/eleventy-utils": "^2.0.7", "@11ty/lodash-custom": "^4.17.21", "@11ty/posthtml-urls": "^1.0.2", "@11ty/recursive-copy": "^4.0.4", "@sindresorhus/slugify": "^2.2.1", "bcp-47-normalize": "^2.3.0", "chokidar": "^3.6.0", "debug": "^4.4.3", "dependency-graph": "^1.0.0", "entities": "^6.0.1", "filesize": "^10.1.6", "gray-matter": "^4.0.3", "iso-639-1": "^3.1.5", "js-yaml": "^4.1.1", "kleur": "^4.1.5", "liquidjs": "^10.25.0", "luxon": "^3.7.2", "markdown-it": "^14.1.1", "minimist": "^1.2.8", "moo": "0.5.2", "node-retrieve-globals": "^6.0.1", "nunjucks": "^3.2.4", "picomatch": "^4.0.3", "please-upgrade-node": "^3.2.0", "posthtml": "^0.16.7", "posthtml-match-helper": "^2.0.3", "semver": "^7.7.4", "slugify": "^1.6.8", "tinyglobby": "^0.2.15" }, "bin": { "eleventy": "cmd.cjs" } }, "sha512-hZ0g6MwZyRxCqXsPm82gIM304LraKbUz3ZmezOSjsqxttZG6cHTib3Qq8QkESJoKwnr+yX1eyfOkPC5/mEgZnQ=="],
-
-    "@11ty/eleventy-dev-server": ["@11ty/eleventy-dev-server@2.0.8", "", { "dependencies": { "@11ty/eleventy-utils": "^2.0.1", "chokidar": "^3.6.0", "debug": "^4.4.0", "finalhandler": "^1.3.1", "mime": "^3.0.0", "minimist": "^1.2.8", "morphdom": "^2.7.4", "please-upgrade-node": "^3.2.0", "send": "^1.1.0", "ssri": "^11.0.0", "urlpattern-polyfill": "^10.0.0", "ws": "^8.18.1" }, "bin": { "eleventy-dev-server": "cmd.js" } }, "sha512-15oC5M1DQlCaOMUq4limKRYmWiGecDaGwryr7fTE/oM9Ix8siqMvWi+I8VjsfrGr+iViDvWcH/TVI6D12d93mA=="],
-
-    "@11ty/eleventy-plugin-bundle": ["@11ty/eleventy-plugin-bundle@3.0.7", "", { "dependencies": { "@11ty/eleventy-utils": "^2.0.2", "debug": "^4.4.0", "posthtml-match-helper": "^2.0.3" } }, "sha512-QK1tRFBhQdZASnYU8GMzpTdsMMFLVAkuU0gVVILqNyp09xJJZb81kAS3AFrNrwBCsgLxTdWHJ8N64+OTTsoKkA=="],
-
-    "@11ty/eleventy-plugin-rss": ["@11ty/eleventy-plugin-rss@2.0.4", "", { "dependencies": { "@11ty/eleventy-utils": "^2.0.0", "@11ty/posthtml-urls": "^1.0.1", "debug": "^4.4.0", "posthtml": "^0.16.6" } }, "sha512-LF60sGVlxGTryQe3hTifuzrwF8R7XbrNsM2xfcDcNMSliLN4kmB+7zvoLRySRx0AQDjqhPTAeeeT0ra6/9zHUQ=="],
-
-    "@11ty/eleventy-plugin-syntaxhighlight": ["@11ty/eleventy-plugin-syntaxhighlight@5.0.2", "", { "dependencies": { "prismjs": "^1.30.0" } }, "sha512-T6xVVRDJuHlrFMHbUiZkHjj5o1IlLzZW+1IL9eUsyXFU7rY2ztcYhZew/64vmceFFpQwzuSfxQOXxTJYmKkQ+A=="],
-
-    "@11ty/eleventy-utils": ["@11ty/eleventy-utils@2.0.7", "", {}, "sha512-6QE+duqSQ0GY9rENXYb4iPR4AYGdrFpqnmi59tFp9VrleOl0QSh8VlBr2yd6dlhkdtj7904poZW5PvGr9cMiJQ=="],
-
-    "@11ty/lodash-custom": ["@11ty/lodash-custom@4.17.21", "", {}, "sha512-Mqt6im1xpb1Ykn3nbcCovWXK3ggywRJa+IXIdoz4wIIK+cvozADH63lexcuPpGS/gJ6/m2JxyyXDyupkMr5DHw=="],
-
-    "@11ty/posthtml-urls": ["@11ty/posthtml-urls@1.0.3", "", { "dependencies": { "evaluate-value": "^2.0.0", "http-equiv-refresh": "^2.0.1", "list-to-array": "^1.1.0", "parse-srcset": "^1.0.2" } }, "sha512-1YvhnkaNlFnnJic1rBMWmTC2adbuy+JQiBfl1Hecr1Wjjik1pQZmGyk/eC9zKX/FQv52s2Nht1Gi/UwhYqrBeg=="],
-
-    "@11ty/recursive-copy": ["@11ty/recursive-copy@4.0.4", "", { "dependencies": { "errno": "^1.0.0", "junk": "^3.1.0", "minimatch": "^3.1.5", "slash": "^3.0.0" } }, "sha512-oI7m8pa7/IAU/3lqRU9vjBbs20iKFo7x+1K9kT3aVira6scc1X9MjBdgLCHzLJeJ7iB6wydioA+kr9/qPnvmlQ=="],
-
-    "@sindresorhus/slugify": ["@sindresorhus/slugify@2.2.1", "", { "dependencies": { "@sindresorhus/transliterate": "^1.0.0", "escape-string-regexp": "^5.0.0" } }, "sha512-MkngSCRZ8JdSOCHRaYd+D01XhvU3Hjy6MGl06zhOk614hp9EOAp5gIkBeQg7wtmxpitU6eAL4kdiRMcJa2dlrw=="],
-
-    "@sindresorhus/transliterate": ["@sindresorhus/transliterate@1.6.0", "", { "dependencies": { "escape-string-regexp": "^5.0.0" } }, "sha512-doH1gimEu3A46VX6aVxpHTeHrytJAG6HgdxntYnCFiIFHEM/ZGpG8KiZGBChchjQmG0XFIBL552kBTjVcMZXwQ=="],
-
-    "a-sync-waterfall": ["a-sync-waterfall@1.0.1", "", {}, "sha512-RYTOHHdWipFUliRFMCS4X2Yn2X8M87V/OpSqWzKKOGhzqyUxzyVmhHDH9sAvG+ZuQf/TAOFsLCpMw09I1ufUnA=="],
-
-    "acorn": ["acorn@8.16.0", "", { "bin": { 
```

**File**: `data/known-cables.md` (modified, +3/-3)
```diff
@@ -274,7 +274,7 @@ the workflow is:
 
 ```bash
 swift scripts/sync-cable-reports.swift     # pulls rows from gh
-swift scripts/render-known-cables.swift    # rebuilds docs/cables.html
+swift scripts/build-cable-db.swift         # rebuilds the db and data/web/ for the site
 ```
 
 The sync script reads every closed `cable-report` issue via `gh`, parses
@@ -293,8 +293,8 @@ After running the sync:
 2. If the report shows a trust-signal pattern (marketing / e-marker
    mismatch, unregistered VID + no cert, zeroed fields, impossible PDOs),
    add a bullet to the Patterns section above.
-3. Re-run the renderer if you edited the markdown again.
-4. Commit `data/known-cables.md` and `docs/cables.html` together.
+3. Re-run `swift scripts/build-cable-db.swift` if you edited the markdown again.
+4. Commit `data/known-cables.md`, the bundled db and `data/web/` together.
 
 If you need to fix a row by hand (say a vendor name TSV entry was wrong
 upstream), edit `data/known-cables.md` directly. The sync script will
```

**File**: `docs/CNAME` (removed, +0/-1)
```diff
@@ -1 +0,0 @@
-www.whatcable.uk
\ No newline at end of file
```

**File**: `docs/admin/config.yml` (removed, +0/-77)
```diff
@@ -1,77 +0,0 @@
-# Decap CMS configuration for the WhatCable blog.
-# Auth happens client-side via the shim in index.html.
-
-backend:
-  name: github
-  repo: darrylmorley/whatcable-app
-  branch: main
-
-publish_mode: editorial_workflow
-
-# Required by Decap even when a custom media_library is in use. If the custom
-# media library ever fails to load, Decap will commit images to this folder
-# via the GitHub API on a branch (so the local .gitignore won't help). If you
-# ever see files appear in src/blog/uploads/ on a `cms/posts/*` branch, the
-# custom uploader has broken and needs investigating.
-media_folder: "src/blog/uploads"
-public_folder: "/blog/uploads"
-
-# Custom media library: every image upload goes through the Cloudflare Worker
-# to the R2 `images` bucket. See src/admin/index.html for the plugin.
-media_library:
-  name: r2-uploader
-
-site_url: https://whatcable.uk
-display_url: https://whatcable.uk
-logo_url: https://whatcable.uk/icon.png
-
-collections:
-  - name: posts
-    label: Blog posts
-    label_singular: Post
-    description: WhatCable blog posts. Drafts open a PR; merging publishes via the mirror.
-    folder: "src/blog/posts"
-    create: true
-    slug: "{{year}}-{{month}}-{{day}}-{{fields.slug}}"
-    extension: md
-    format: yaml-frontmatter
-    summary: "{{title}} ({{commit_date | date('YYYY-MM-DD')}})"
-    fields:
-      - { label: "Title", name: "title", widget: "string" }
-      - { label: "Slug", name: "slug", widget: "string", hint: "Lowercase, hyphen-separated. Used in the URL and filename." }
-      - label: "Publish date"
-        name: "date"
-        widget: "datetime"
-        default: "{{now}}"
-        date_format: "YYYY-MM-DD"
-        time_format: false
-        format: "YYYY-MM-DD"
-        hint: "Date the post goes live. Used in the URL and shown on the post page."
-      - { label: "Summary", name: "summary", widget: "string", hint: "One sentence shown in post lists and the RSS feed." }
-      - label: "Category"
-        name: "category"
-        widget: "select"
-        default: "Notes"
-        options:
-          - "Releases"
-          - "Deep dives"
-          - "Investigations"
-          - "Guides"
-          - "Notes"
-      - label: "Tags"
-        name: "tags"
-        widget: "list"
-        required: false
-        default: []
-        hint: "Lowercase, one per line."
-      - { label: "Body", name: "body", widget: "markdown" }
-      - label: "FAQs"
-        name: "faqs"
-        widget: "list"
-        required: false
-        collapsed: true
-        summary: "{{fields.q}}"
-        hint: "Optional Q&A pairs. Shown as a section below the post and exposed as FAQPage JSON-LD schema for search engines and AI assistants."
-        fields:
-          - { label: "Question", name: "q", widget: "string" }
-          - { label: "Answer", name: "a", widget: "markdown" }
```

**File**: `docs/admin/index.html` (removed, +0/-249)
```diff
@@ -1,249 +0,0 @@
-<!DOCTYPE html>
-<html lang="en">
-<head>
-  <meta charset="utf-8" />
-  <meta name="viewport" content="width=device-width, initial-scale=1" />
-  <meta name="robots" content="noindex, nofollow" />
-  <title>WhatCable Admin</title>
-</head>
-<body>
-<script>
-// WhatCable admin: Decap CMS loader + PAT shim + R2 media uploader.
-//
-// Decap doesn't natively support fine-grained GitHub PATs as its auth mode.
-// The shim below prompts on first visit for a PAT, validates it against the
-// GitHub user endpoint, and stores the user object under the localStorage key
-// Decap reads from (`decap-cms-user`). Decap's GitHub backend then uses that
-// token for all subsequent API calls (commit, branch, PR).
-//
-// Image uploads use the custom media library registered below, which POSTs
-// the file to /api/media/upload (Cloudflare Worker) and inserts the returned
-// public R2 URL into the markdown body.
-
-(function () {
-  const STORAGE_KEY = 'decap-cms-user';
-  const DECAP_SRC = 'https://unpkg.com/decap-cms@3.12.2/dist/decap-cms.js';
-  const DECAP_SRI = 'sha384-Vwwn7nyPZTJRhuncX5Dci57xwjBjzTzQLSJefKuvOaT3x952fh4vT96UuHDi34zb';
-  // Relative URL: same origin as /admin (whatcable.uk), so no CORS preflight.
-  const UPLOAD_ENDPOINT = '/api/media/upload';
-  const ALLOWED_TYPES = 'image/png,image/jpeg,image/gif,image/webp,image/avif,image/svg+xml';
-
-  function showMessage(text) {
-    // Plain-text DOM construction (no innerHTML) to keep this XSS-free.
-    while (document.body.firstChild) document.body.removeChild(document.body.firstChild);
-
-    const wrap = document.createElement('div');
-    wrap.style.fontFamily = 'system-ui, sans-serif';
-    wrap.style.padding = '2rem';
-    wrap.style.maxWidth = '42rem';
-    wrap.style.lineHeight = '1.5';
-
-    const h1 = document.createElement('h1');
-    h1.style.fontSize = '1.25rem';
-    h1.style.margin = '0 0 1rem';
-    h1.textContent = 'WhatCable admin';
-
-    const p1 = document.createElement('p');
-    p1.textContent = text;
-
-    const p2 = document.createElement('p');
-    const link = document.createElement('a');
-    link.href = '';
-    link.textContent = 'Reload';
-    p2.appendChild(link);
-    p2.appendChild(document.createTextNode(' to try again.'));
-
-    wrap.appendChild(h1);
-    wrap.appendChild(p1);
-    wrap.appendChild(p2);
-    document.body.appendChild(wrap);
-  }
-
-  async function promptAndStore() {
-    const pat = window.prompt(
-      'Paste your GitHub fine-grained personal access token.\n\n' +
-      'It must be scoped to the configured repository and have Contents: R/W and Pull requests: R/W.'
-    );
-    if (!pat) {
-      showMessage('Sign-in cancelled.');
-      return false;
-    }
-
-    let user;
-    try {
-      const res = await fetch('https://api.github.com/user', {
-        headers: {
-          Authorization: 'token ' + pat,
-          Accept: 'application/vnd.github+json',
-        },
-      });
-      if (!res.ok) {
-        throw new Error('GitHub rejected the token (HTTP ' + res.status + ').');
-      }
-      user = await res.json();
-    } catch (err) {
-      showMessage('Sign-in failed: ' + (err && err.message ? err.message : err) + '.');
-      return false;
-    }
-
-    localStorage.setItem(STORAGE_KEY, JSON.stringify({
-      token: pat,
-      backendName: 'github',
-      login: user.login,
-      name: user.name || user.login,
-      avatar_url: user.avatar_url,
-    }));
-    // Reload so Decap initialises with a populated user object.
-    location.reload();
-    return true;
-  }
-
-  function loadDecap() {
-    // Manual init lets us register the custom media library before Decap starts.
-    window.CMS_MANUAL_INIT = true;
-
-    const s = document.createElement('script');
-    s.src = DECAP_SRC;
-    s.integrity = DECAP_SRI;
-    s.crossOrigin = 'anonymous';
-    s.onload = function () {
-      try {
-        registerMediaLibrary();
-        registerPreviewStyle();
-        registerPreviewTemplate();
-      } catch (err) {
-        console.error('Failed to register Decap plugins', err);
-      }
-      window.CMS.init();
-    };
-    s.onerror = function () {
-      showMessage('Could not load the Decap CMS script. Check your network and try again.');
-    };
-    document.body.appendChild(s);
-  }
-
-  function registerPreviewStyle() {
-    // Loads /admin/preview.css into the preview iframe so the right-hand
-    // pane shows the post in the live site's typography and FAQ styling.
-    window.CMS.registerPreviewStyle('/admin/preview.css');
-  }
-
-  function registerPreviewTemplate() {
-    // Custom preview for the `posts` collection. Renders the title, summary,
-    // the body field (Markdown rendered to HTML by Decap), and any FAQs as
-    // expanded <details> cards so the author can see all answer text at once.
-    //
-    // `h` is preact's createElement, exposed on window by the Decap bundle.
-    const h = window.h;
-
-    function PostPreview(props) {
-      cons
```

**File**: `docs/admin/preview.css` (removed, +0/-153)
```diff
@@ -1,153 +0,0 @@
-/* Styles for the Decap CMS preview iframe.
- *
- * Mirrors the live site's typography, palette, and FAQ layout closely
- * enough to give the author a realistic sense of how the post will look.
- * Deliberately skips the site nav and footer to keep the preview focused
- * on the post body. Not a pixel-perfect mockup.
- */
-
-:root {
-  color-scheme: light;
-  --ink: #0e1620;
-  --ink-soft: #364152;
-  --muted: #6a7585;
-  --line: #e3e8ef;
-  --line-soft: #eef2f7;
-  --bg: #fafbfc;
-  --panel: #ffffff;
-  --accent: #0c8ca6;
-  --accent-strong: #0a7188;
-  --accent-soft: #e6f4f7;
-}
-
-body {
-  margin: 0;
-  background: var(--bg);
-  color: var(--ink);
-  font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
-  font-size: 16px;
-  line-height: 1.6;
-  -webkit-font-smoothing: antialiased;
-}
-
-.preview-wrap {
-  padding: 24px 32px 48px;
-  max-width: 720px;
-  margin: 0 auto;
-}
-
-h1 {
-  font-size: 32px;
-  font-weight: 800;
-  letter-spacing: -0.01em;
-  margin: 0 0 12px;
-  color: var(--ink);
-}
-h2 {
-  font-size: 20px;
-  font-weight: 700;
-  margin: 32px 0 12px;
-  color: var(--ink);
-}
-h3 {
-  font-size: 17px;
-  font-weight: 700;
-  margin: 24px 0 10px;
-  color: var(--ink);
-}
-
-p {
-  margin: 0 0 14px;
-  color: var(--ink-soft);
-}
-
-.subtitle {
-  color: var(--muted);
-  font-size: 14px;
-  margin: 0 0 24px;
-}
-
-ul, ol {
-  margin: 0 0 14px;
-  padding-left: 20px;
-  color: var(--ink-soft);
-}
-li { margin-bottom: 6px; }
-
-a {
-  color: var(--accent);
-  text-decoration: none;
-}
-a:hover { text-decoration: underline; }
-
-code, pre {
-  font-family: "JetBrains Mono", ui-monospace, SFMono-Regular, Menlo, monospace;
-  font-size: 0.9em;
-}
-pre {
-  background: var(--line-soft);
-  border: 1px solid var(--line);
-  border-radius: 10px;
-  padding: 14px 16px;
-  overflow-x: auto;
-}
-code {
-  background: var(--line-soft);
-  padding: 1px 6px;
-  border-radius: 5px;
-}
-pre code {
-  background: none;
-  padding: 0;
-}
-
-blockquote {
-  margin: 18px 0;
-  padding: 12px 18px;
-  border-left: 3px solid var(--accent);
-  background: var(--accent-soft);
-  color: var(--ink-soft);
-  border-radius: 0 8px 8px 0;
-}
-blockquote p:last-child { margin-bottom: 0; }
-
-hr {
-  border: none;
-  border-top: 1px solid var(--line);
-  margin: 32px 0;
-}
-
-img {
-  display: block;
-  max-width: 100%;
-  border-radius: 10px;
-  border: 1px solid var(--line);
-  box-shadow: 0 2px 8px rgba(15, 23, 42, 0.08);
-  margin: 20px 0;
-}
-
-/* FAQ section — mirrors the live site's collapsible cards. The preview
- * forces them to render open by default so the author can see all the
- * answer text without clicking each one. */
-.faq-section { margin-top: 40px; }
-.faq-section h2 { margin-bottom: 16px; }
-.faq-item {
-  border: 1px solid var(--line);
-  border-radius: 8px;
-  background: var(--panel);
-  margin-bottom: 8px;
-  padding: 14px 18px;
-}
-.faq-item > summary {
-  list-style: none;
-  cursor: pointer;
-  padding: 0;
-  font-weight: 600;
-  color: var(--ink);
-  margin-bottom: 8px;
-}
-.faq-item > summary::-webkit-details-marker { display: none; }
-.faq-answer {
-  color: var(--ink-soft);
-}
-.faq-answer > :last-child { margin-bottom: 0; }
```

---

### Incident Patch 2: `b391f811` (2026-12-18)
**Commit Message**: Mirror from private (9c142d42)

**File**: `Sources/WhatCableCore/Resources/ca.lproj/Localizable.strings` (modified, +8/-0)
```diff
@@ -1010,3 +1010,11 @@
 "Ejecting" = "S'està expulsant";
 /* Eject button tooltip and VoiceOver action for a USB drive. */
 "Eject" = "Expulsa";
+
+/* Licence: activation refused because the key is on its device limit. */
+"Remove one to use Pro on this Mac:" = "Elimina'n un per fer servir Pro en aquest Mac:";
+"Or buy another licence:" = "O compra una altra llicència:";
+"Buy" = "Compra";
+"Remove %@ from this licence?" = "Vols eliminar %@ d'aquesta llicència?";
+"It will lose Pro the next time it opens WhatCable online." = "Perdrà Pro la propera vegada que obri WhatCable amb connexió.";
+"Could not remove that Mac. Check your internet connection and try again." = "No s'ha pogut eliminar aquest Mac. Comprova la connexió a internet i torna-ho a provar.";
```

**File**: `Sources/WhatCableCore/Resources/ca.lproj/Localizable.stringsdict` (modified, +16/-0)
```diff
@@ -99,5 +99,21 @@
 			<string>L’enllaç s’ha tallat almenys %lld vegades mentre aquesta finestra era oberta.</string>
 		</dict>
 	</dict>
+	<key>This key is already used on %lld Macs.</key>
+	<dict>
+		<key>NSStringLocalizedFormatKey</key>
+		<string>%#@count@</string>
+		<key>count</key>
+		<dict>
+			<key>NSStringFormatSpecTypeKey</key>
+			<string>NSStringPluralRuleType</string>
+			<key>NSStringFormatValueTypeKey</key>
+			<string>lld</string>
+			<key>one</key>
+			<string>Aquesta clau ja s'utilitza en %lld Mac.</string>
+			<key>other</key>
+			<string>Aquesta clau ja s'utilitza en %lld Macs.</string>
+		</dict>
+	</dict>
 </dict>
 </plist>
```

**File**: `Sources/WhatCableCore/Resources/de.lproj/Localizable.strings` (modified, +8/-0)
```diff
@@ -1006,3 +1006,11 @@
 "Ejecting" = "Wird ausgeworfen";
 /* Eject button tooltip and VoiceOver action for a USB drive. */
 "Eject" = "Auswerfen";
+
+/* Licence: activation refused because the key is on its device limit. */
+"Remove one to use Pro on this Mac:" = "Entferne einen, um Pro auf diesem Mac zu nutzen:";
+"Or buy another licence:" = "Oder kaufe eine weitere Lizenz:";
+"Buy" = "Kaufen";
+"Remove %@ from this licence?" = "%@ von dieser Lizenz entfernen?";
+"It will lose Pro the next time it opens WhatCable online." = "Er verliert Pro, sobald er WhatCable das nächste Mal online öffnet.";
+"Could not remove that Mac. Check your internet connection and try again." = "Dieser Mac konnte nicht entfernt werden. Prüfe deine Internetverbindung und versuche es erneut.";
```

**File**: `Sources/WhatCableCore/Resources/de.lproj/Localizable.stringsdict` (modified, +16/-0)
```diff
@@ -99,5 +99,21 @@
 			<string>Die Verbindung ist mindestens %lld-mal abgebrochen, während dieses Fenster offen war.</string>
 		</dict>
 	</dict>
+	<key>This key is already used on %lld Macs.</key>
+	<dict>
+		<key>NSStringLocalizedFormatKey</key>
+		<string>%#@count@</string>
+		<key>count</key>
+		<dict>
+			<key>NSStringFormatSpecTypeKey</key>
+			<string>NSStringPluralRuleType</string>
+			<key>NSStringFormatValueTypeKey</key>
+			<string>lld</string>
+			<key>one</key>
+			<string>Dieser Schlüssel wird bereits auf %lld Mac verwendet.</string>
+			<key>other</key>
+			<string>Dieser Schlüssel wird bereits auf %lld Macs verwendet.</string>
+		</dict>
+	</dict>
 </dict>
 </plist>
```

**File**: `Sources/WhatCableCore/Resources/en.lproj/Localizable.strings` (modified, +8/-0)
```diff
@@ -1012,3 +1012,11 @@
 "Ejecting" = "Ejecting";
 /* Eject button tooltip and VoiceOver action for a USB drive. */
 "Eject" = "Eject";
+
+/* Licence: activation refused because the key is on its device limit. */
+"Remove one to use Pro on this Mac:" = "Remove one to use Pro on this Mac:";
+"Or buy another licence:" = "Or buy another licence:";
+"Buy" = "Buy";
+"Remove %@ from this licence?" = "Remove %@ from this licence?";
+"It will lose Pro the next time it opens WhatCable online." = "It will lose Pro the next time it opens WhatCable online.";
+"Could not remove that Mac. Check your internet connection and try again." = "Could not remove that Mac. Check your internet connection and try again.";
```

**File**: `Sources/WhatCableCore/Resources/en.lproj/Localizable.stringsdict` (modified, +16/-0)
```diff
@@ -99,5 +99,21 @@
 			<string>The link dropped at least %lld times while this screen was open.</string>
 		</dict>
 	</dict>
+	<key>This key is already used on %lld Macs.</key>
+	<dict>
+		<key>NSStringLocalizedFormatKey</key>
+		<string>%#@count@</string>
+		<key>count</key>
+		<dict>
+			<key>NSStringFormatSpecTypeKey</key>
+			<string>NSStringPluralRuleType</string>
+			<key>NSStringFormatValueTypeKey</key>
+			<string>lld</string>
+			<key>one</key>
+			<string>This key is already used on %lld Mac.</string>
+			<key>other</key>
+			<string>This key is already used on %lld Macs.</string>
+		</dict>
+	</dict>
 </dict>
 </plist>
```

**File**: `Sources/WhatCableCore/Resources/es.lproj/Localizable.strings` (modified, +8/-0)
```diff
@@ -1006,3 +1006,11 @@
 "Ejecting" = "Expulsando";
 /* Eject button tooltip and VoiceOver action for a USB drive. */
 "Eject" = "Expulsar";
+
+/* Licence: activation refused because the key is on its device limit. */
+"Remove one to use Pro on this Mac:" = "Elimina uno para usar Pro en este Mac:";
+"Or buy another licence:" = "O compra otra licencia:";
+"Buy" = "Comprar";
+"Remove %@ from this licence?" = "¿Eliminar %@ de esta licencia?";
+"It will lose Pro the next time it opens WhatCable online." = "Perderá Pro la próxima vez que abra WhatCable con conexión.";
+"Could not remove that Mac. Check your internet connection and try again." = "No se pudo eliminar ese Mac. Comprueba tu conexión a internet e inténtalo de nuevo.";
```

**File**: `Sources/WhatCableCore/Resources/es.lproj/Localizable.stringsdict` (modified, +16/-0)
```diff
@@ -99,5 +99,21 @@
 			<string>El enlace se cortó al menos %lld veces mientras esta ventana estaba abierta.</string>
 		</dict>
 	</dict>
+	<key>This key is already used on %lld Macs.</key>
+	<dict>
+		<key>NSStringLocalizedFormatKey</key>
+		<string>%#@count@</string>
+		<key>count</key>
+		<dict>
+			<key>NSStringFormatSpecTypeKey</key>
+			<string>NSStringPluralRuleType</string>
+			<key>NSStringFormatValueTypeKey</key>
+			<string>lld</string>
+			<key>one</key>
+			<string>Esta clave ya se usa en %lld Mac.</string>
+			<key>other</key>
+			<string>Esta clave ya se usa en %lld Macs.</string>
+		</dict>
+	</dict>
 </dict>
 </plist>
```

#### Recent Merged Pull Requests:
- **PR #687** (2026-12-18): Italian language update (@bovirus)
- **PR #686** (2026-12-18): Traditional Chinese language update (@jimmyorz)
- **PR #684** (2026-12-08): Add Catalan (ca) translation (@rgrvlsk)
- **PR #680** (2026-12-01): Traditional Chinese language update (@jimmyorz)
- **PR #679** (2026-12-01): Update Localizable.strings (@bovirus)
- **PR #678** (2026-11-24): Traditional Chinese language update (@jimmyorz)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
