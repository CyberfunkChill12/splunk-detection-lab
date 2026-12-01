# IR-001 — SMB Brute Force Against Local Account `labuser`

**Status:** Closed (lab exercise) · **Severity:** High · **Analyst:** Humza Nadeem
**Date of activity:** 2026-12-01 · **SIEM:** Splunk Enterprise

---

## 1. Summary

A single source host (`192.168.56.3`) conducted a password-guessing attack over SMB
against the local account `labuser` on the Windows 11 host `wrk-target`. The attacker
generated 12 failed network logons in roughly five minutes and ultimately authenticated
successfully, indicating the account password was guessed. The activity was detected by a
scheduled Splunk correlation search (detection **S2**) that flags failed logons followed by
a success from the same source.

## 2. Timeline (UTC)

| Time (UTC) | Event |
|---|---|
| 08:43:56 | First failed network logon (4625, Logon Type 3) from `192.168.56.3` |
| 08:43–08:49 | 12 failed logons against `labuser` from the same source |
| 08:49:24 | Successful network logon (4624) from `192.168.56.3` — password guessed |
| 08:49 | Detection S2 matches: failures ≥ 5 **and** success ≥ 1 from one source |

## 3. Detection

- **Rule:** S2 — "Brute force that worked" (failed logons followed by a successful network
  logon from the same source IP).
- **Logic:** correlate `EventCode=4625` and `EventCode=4624` where `LogonType=3`, grouped by
  source IP; alert when `failures >= 5 AND successes >= 1`.
- **Why high-fidelity:** failed logons alone are routine noise; failures *followed by a
  success from the same source* strongly suggest a credential compromise, not a typo.
- **MITRE ATT&CK:** T1110 Brute Force · T1110.001 Password Guessing · T1078 Valid Accounts.

## 4. Analysis

- **Source:** `192.168.56.3` (attacker host, NetExec/`nxc` SMB module).
- **Target account:** `labuser` (local account on `wrk-target`).
- **Logon type:** 3 (network) — consistent with SMB authentication, not interactive logon.
- **Failure reason:** `0xC000006A` (bad password) on the failed attempts, i.e. password
  guessing against a valid username rather than user enumeration.
- **Outcome:** successful 4624 from the same source confirms the guess succeeded.
- **Tuning note:** the raw S2 result also counted `ANONYMOUS LOGON` successes, which are SMB
  session-setup noise rather than real credential use. The rule was tuned to exclude
  `ANONYMOUS LOGON` so the "success" count reflects genuine account logons only.

## 5. Containment

- Disable the `labuser` account.
- Block the source IP `192.168.56.3` at the host firewall.
- Isolate the host if any post-authentication activity is observed.

## 6. Eradication & Recovery

- Reset the `labuser` password to a strong, unique value.
- Check for attacker persistence: new local accounts, new services, scheduled tasks,
  unexpected run keys.
- Re-enable the account once validated.

## 7. Lessons Learned

- Enforce an account lockout threshold so repeated failures lock the account (event 4740).
- Require MFA for any remote/network authentication path.
- Limit SMB exposure; never leave weak passwords on reachable accounts.
- In production, tune the failure threshold and add allow-lists for known scanners to keep
  the alert high-signal.
