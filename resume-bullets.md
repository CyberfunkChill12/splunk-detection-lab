# Resume bullets — Splunk SIEM Detection Lab

Use your real numbers. Claim only what you built. Two or three of these under a
**Projects** section is plenty.

## Core (brute-force detection — what you built tonight)

- Built a Splunk SIEM home lab (Splunk Enterprise + Universal Forwarder) ingesting Windows
  Security, Sysmon, and PowerShell logs; authored SPL detections mapped to MITRE ATT&CK
  (T1110 Brute Force, T1110.001 Password Guessing, T1078 Valid Accounts).

- Simulated an SMB password-guessing attack with NetExec and wrote a correlation detection
  that links failed and successful network logons (4625 → 4624, Logon Type 3) from a single
  source to flag a **successful** brute force; documented the investigation in a NIST
  SP 800-61 incident report.

- Reduced false positives by tuning the detection to exclude `ANONYMOUS LOGON` session noise
  from the success count, and authored a vendor-neutral Sigma version of the rule for
  portability across SIEMs.

## Optional extra credit (shows initiative / problem-solving)

- Deployed the full detection stack on Apple Silicon — Splunk Enterprise in Docker (x86-64
  under Rosetta emulation) with a Universal Forwarder running under Windows-on-ARM emulation —
  resolving platform/architecture gaps where native builds were unavailable.

## Tips

- On your main project line, say you've worked with **two SIEMs** (whatever you used before,
  plus **Splunk**) — recruiters and ATS filters search for SIEM product names.
- Keep a `screenshots/` folder: the S1 and S2 Statistics tables, the triggered alert, and the
  dashboard. Screenshots are evidence; a resume line is only a claim.
