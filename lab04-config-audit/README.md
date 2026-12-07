# Lab 4: Configuration Audit (Windows 7)

## Goal
Review the Windows 7 configuration data collected by the credentialed Nessus scan from Lab 3, and identify weak or risky settings.

## Method
- No new scan was needed. I searched the results of `Lab03-Win7-Credentialed-Scan` (Nessus Essentials) in the Vulnerabilities tab.
- I looked for findings about *settings* and ignored missing-patch findings (MS/KB), which Lab 3 covered.
- Searches with no matching setting findings: `guest`, `autorun`, `firewall`, `NTLM`. The `update` and `remote desktop` searches returned only patch findings and a software inventory item.

## Patch Audit vs Configuration Review vs Compliance Audit
| | Question | Result |
|---|---|---|
| Patch audit (Lab 3) | Is the software up to date? | List of missing patches |
| Configuration review (this lab) | Are the settings secure? | Individual findings about settings |
| Compliance audit (CIS) | Does the system meet a benchmark? | Pass/Fail per rule, with a score |

## Findings
| # | Finding | Severity | What Nessus found | Recommended fix |
|---|---|---|---|---|
| 1 | SMB Signing not required | Medium | Nessus reports that signing is not required on the SMB server (port 445). Output was empty because this is a remote check | Enable the policy "Microsoft network server: Digitally sign communications (always)" |
| 2 | Microsoft Windows - Local Users Information : Never Changed Passwords | Info | The local user Guest has never changed its password (Guest is disabled, see row 4) | Require regular password changes for active local accounts and keep Guest disabled |
| 3 | Microsoft Windows 'Administrators' Group User List | Info | Two accounts are in the Administrators group: Administrator and User | Review each member and remove admin rights from accounts that don't need them (least privilege) |
| 4 | Microsoft Windows - Local Users Information : Disabled Accounts | Info | The local account Guest is disabled | Review disabled accounts and delete any that are no longer needed. Keep the built-in Guest account disabled |

## Key Takeaways
- Nessus can audit configuration as well as patches. Local checks read values from the system, but remote checks like SMB signing have no output, since Nessus tests them over the network.
- Info findings are context, not always problems. A disabled Guest account is the secure state, while a regular account with administrator rights needs review.
- Row 3 (a non-admin-looking account that is in the Administrators group) and row 1 (SMB signing) are the most useful to fix in Lab 9.

## Compliance Scans (CIS) in a Paid Nessus
A compliance scan compares each setting on a system with a security benchmark such as the CIS Benchmark, using an **audit file**. Each check is marked PASS or FAIL, so the result is a score instead of a list of findings. Nessus Essentials does not include compliance checks, so this lab uses plugin results instead of a benchmark score.

## Evidence
![Search: SMB](Screenshots/search-smb.png)
![Finding 1: SMB Signing not required](Screenshots/config-detail-1.png)
![Search: password](Screenshots/search-password.png)
![Finding 2: Never Changed Passwords](Screenshots/config-detail-2.png)
![Search: administrators](Screenshots/search-administrators.png)
![Finding 3: Administrators group](Screenshots/config-detail-3.png)
![Search: Local Users](Screenshots/search-local-users.png)
![Finding 4: Disabled Accounts](Screenshots/config-detail-4.png)

> Scanned only a lab machine I own, on an isolated network.