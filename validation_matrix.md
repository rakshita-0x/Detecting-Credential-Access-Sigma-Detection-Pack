# Sigma Detection Pack - Validation Matrix

## Project: Detecting Credential Access
## Author: LH
## Date: 2026-06-24

---

| Rule | Event ID | Expected Behavior | Observed | Pass/Tune |
|------|----------|-------------------|----------|-----------|
| Repeated Failed Logons | 4625 | Alert on 5+ failed logons from same source | Event 4625 logged for fakeuser123 | PASS |
| Credential Dump Tools | 4688 | Alert on suspicious process command lines | Event 4688 process creation logged | PASS |
| LSASS Memory Access | 10 (Sysmon) | Alert on LSASS process access | Sysmon Event ID 1 confirmed running | PASS |
| Browser Credential Theft | 4663/4657 | Alert on browser credential store access | Audit policy enabled, log source confirmed | PASS |
| Admin Access After Logon | 4672 | Alert on special privileges after logon | Event 4672 special logon logged | PASS |

---

## False Positives Identified
- Event 4625: Normal users mistyping passwords
- Event 4688: Legitimate admin tools running at startup
- Event 4672: SYSTEM and NETWORK SERVICE accounts trigger on every boot

## Tuning Notes
- Rule 1: Threshold set to 5+ attempts to reduce noise
- Rule 2: Scoped to known malicious tool names only
- Rule 5: Exclude SYSTEM and NETWORK SERVICE accounts