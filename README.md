# Detecting Credential Access — Sigma Detection Pack

A hands-on detection engineering project focused on building, validating, and tuning Sigma rules for credential access behaviors on Windows endpoints.

## Project Overview
This project simulates real SOC detection engineering work. I built 5 Sigma rules targeting credential access techniques, validated them in a live Windows 10 lab, and documented the results.

## Lab Setup
- Windows 10 Pro VM (VMware Workstation Pro 17)
- Sysmon v15.21 installed and running
- Windows Security logs enabled
- Log sources: Windows Security, Sysmon Operational

## Detection Rules

| Rule | Event ID | Severity |
|------|----------|----------|
| Repeated Failed Logons | 4625 | Medium |
| Credential Dump Tools | 4688 | High |
| LSASS Memory Access | 10 (Sysmon) | High |
| Browser Credential Theft | 4663/4657 | Medium |
| Admin Access After Logon | 4672 | Medium |

## Validation Results
All 5 rules were tested in an isolated lab environment using benign simulations. Results documented in `validation_matrix.md`.

## Files
- `rule1_failed_logons.yml`
- `rule2_credential_dump_tools.yml`
- `rule3_lsass_access.yml`
- `rule4_browser_credential_theft.yml`
- `rule5_admin_access_after_logon.yml`
- `validation_matrix.md`

## ATT&CK Coverage
- Tactic: Credential Access
- Techniques: T1110, T1003, T1555