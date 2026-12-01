# Lab 2 — Network Detection (DoS / DDoS)  *(in progress)*

Follow-on to the host-based brute-force lab. Extends the same Splunk instance with
**network-layer** telemetry to detect volumetric and flood-style attacks that Windows event
logs can't see.

## Goal

Generate a denial-of-service flood against the Windows 11 target **inside the isolated lab**,
capture it with a network sensor, feed the sensor logs into Splunk, and write detections for
the flood pattern.

> Scope note: single-source flooding against **my own isolated lab VM** only, for detection
> purposes. The "distributed" (DDoS) pattern is simulated with rotating/spoofed source IPs so
> the detection logic matches a real many-sources-to-one-target fingerprint.

## Planned architecture

```
Kali (flood generator) -> Windows 11 target -> [Suricata/Zeek sensor] -> Splunk on Mac
```

## Planned pieces

- **Sensor:** Suricata (eve.json) and/or Zeek, shipped to Splunk via the existing forwarder
  or a Linux forwarder. Sensor placement (on the target vs. a Linux tap) TBD — depends on
  what's reliable on the Apple Silicon / VirtualBox host-only network.
- **Detections (planned):**
  - Spike in packets/connections to one destination (volumetric flood)
  - SYN flood (many half-open connections)
  - Many distinct source IPs -> one destination in a short window (DDoS fingerprint)
  - Suricata signature alerts
- **Deliverables:** `suricata/` config + rules, `detections/` SPL, `dashboards/`,
  `reports/IR-002-dos-flood.md`, screenshots.

## Status

Planned for the next session. Lab 1 (host detection) is complete and lives at the repo root.
