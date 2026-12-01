# Splunk SIEM Detection Lab — SMB Brute Force

A home SIEM lab that ingests Windows security telemetry into **Splunk**, detects an SMB
password-guessing attack end to end, and packages the detections as scheduled alerts, a
dashboard, Sigma rules, and an incident report.

Built entirely on **Apple Silicon (ARM)** — where Splunk officially supports none of the
components natively — which turned the build into a real exercise in working around
platform constraints (see *Engineering notes* below).

---

## Labs in this repo

- **Lab 1 — Host detection (SMB brute force)** — complete; documented below and at the repo root.
- **Lab 2 — Network detection (DoS / DDoS)** — in progress; see [`network-detection/`](network-detection/).

---

## Architecture

```
Kali (attacker)  --SMB brute force-->  Windows 11 (target)
                                           |
                                   Universal Forwarder
                                           |
                                      TCP 9997
                                           v
                              Splunk Enterprise (Docker, on the Mac)
                                           |
                                    SPL detections,
                                 alerts, and dashboard
```

| Component | Role | Notes |
|---|---|---|
| Splunk Enterprise | SIEM / indexer + search | Runs in Docker (x86-64 under Rosetta) on an Apple Silicon Mac |
| Universal Forwarder | Ships Windows logs to Splunk | On Windows 11 ARM, running under x64 emulation |
| Windows 11 VM | Target + log source | Sysmon (ARM build), Security + PowerShell logging |
| Kali VM | Attacker | NetExec (`nxc`) SMB password guessing |

**Log sources ingested:** Windows Security, Sysmon/Operational, PowerShell/Operational
(index `wineventlog`, shipped as XML for the Splunk add-ons to parse).

---

## Detections

| ID | What it catches | MITRE ATT&CK |
|---|---|---|
| **S1** | 5+ failed network logons (4625, Logon Type 3) from one source in 5 min | T1110, T1110.001 |
| **S2** | Failures **followed by a success** (4625 → 4624) from the same source — a brute force that worked | T1110, T1078 |
| **S3** | Account lockouts (4740) | T1110 (impact) |

Each is saved as a scheduled, throttled **alert** (S1, S2) and surfaced on a **dashboard**.
A vendor-neutral **Sigma** version of the brute-force rule is in `sigma/`.

---

## Results (live attack, 2026-12-01)

Detection **S2** fired on a real simulated attack:

| src_addr | failures | successes | account | window (UTC) |
|---|---|---|---|---|
| 192.168.56.3 | 12 | success | labuser | 08:43:56 → 08:49:24 |

The attacker guessed `labuser`'s password over SMB after 12 failed network logons and
authenticated successfully — caught by S2 and documented in `reports/IR-001-smb-brute-force.md`.

**Tuning note:** the raw S2 result also counted `ANONYMOUS LOGON` session noise as
"successes"; the rule was tuned to exclude it so the success count reflects genuine account
logons only.

---

## Evidence

**1. Telemetry flowing into Splunk** — Windows Security and PowerShell logs arriving from the forwarder on `wrk-target`:

![Data ingestion](screenshots/01-data-ingestion.png)

**2. The attack** — SMB password guessing from Kali with NetExec: failed logons, then a success:

![Kali SMB brute force](screenshots/02-kali-smb-bruteforce.png)

**3. Detection S1** — 12 failed network logons from a single source (`192.168.56.3`) against `labuser`:

![Detection S1](screenshots/03-detection-s1.png)

**4. Detection S2** — the brute force that succeeded: failures *and* a success from the same source:

![Detection S2](screenshots/04-detection-s2.png)

**5. Scheduled alert** — S2 saved as a cron-scheduled alert that adds to Triggered Alerts:

![S2 scheduled alert](screenshots/05-alert-s2-scheduled.png)

**6. Dashboard** — failed-logon timeline, most-targeted accounts, and the detection tables:

![Dashboard — charts](screenshots/06-dashboard-1.png)

![Dashboard — detection tables](screenshots/06-dashboard-2.png)

---

## Repo layout

```
splunk-detection-lab/
├── README.md
├── detections/                 # S1-S5 as .spl, each with its ATT&CK mapping
├── sigma/                      # smb_bruteforce.yml
├── dashboards/                 # smb_brute_force_detection.xml (+ exported PDF)
├── forwarder/                  # inputs.conf
├── screenshots/                # data check, detections, triggered alerts, dashboard
└── reports/                    # IR-001-smb-brute-force.md (NIST 800-61)
```

---

## Engineering notes (Apple Silicon / ARM)

Splunk ships no native ARM builds for several of these pieces, so the lab required
workarounds — each a small troubleshooting story in its own right:

- **Splunk Enterprise** has no ARM64 build → ran the official Docker image under **Rosetta**
  x86-64 emulation on the Mac, with persistent volumes for the index and config.
- **Universal Forwarder** has no Windows-ARM build → ran the x64 MSI under Windows 11's
  **x64 emulation**; the service runs and ships logs reliably.
- **Sysmon** → used the **ARM64 build** (`Sysmon64a.exe`), since the x64 kernel driver won't
  load on ARM Windows.
- **Networking** → VirtualBox host-only behaves differently on Apple Silicon; the forwarder
  targets the Mac's LAN IP, and VM-to-VM required opening the Windows host firewall.

---

## Skills demonstrated

Splunk (ingest, SPL, alerts, Dashboard Studio/Simple XML) · Windows security logging
(Event IDs 4625/4624/4740, Logon Types, Sysmon) · MITRE ATT&CK mapping · detection
engineering and tuning · Sigma · incident response write-up (NIST SP 800-61) ·
containers and cross-architecture troubleshooting.
