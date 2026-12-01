# Lab 2: Network Vulnerability Scan (Metasploitable 2)

## Goal
Run an unauthenticated vulnerability scan against Metasploitable 2 and learn to read the results: severity, CVSS score, evidence and remediation.

## Scan Details
| Item | Value |
|---|---|
| Scan name | Lab02-Metasploitable2-Scan |
| Scanner | Nessus Essentials on Parrot (192.168.56.102) |
| Target | Metasploitable 2 (192.168.56.101) |
| Template | Basic Network Scan (no credentials) |
| Duration | About 2 hours |

## Results Summary
| Severity | Count |
|---|---|
| Critical | 7 |
| High | 5 |
| Medium | 18 |
| Low | 7 |
| Info | 76 |
| **Total** | **113** |

## Top 5 Critical Findings
| # | Finding | Severity | Port | Fix |
|---|---|---|---|---|
| 1 | Debian OpenSSH/OpenSSL Package Random Number Generator Weakness (SSL Check) | Critical | 25 (SMTP), 5432 (PostgreSQL) | Regenerate all SSH, SSL and VPN keys on the host |
| 2 | Canonical Ubuntu Linux SEoL (8.04.x) | Critical | 80 (HTTP) | Upgrade to a supported Ubuntu version |
| 3 | Debian OpenSSH/OpenSSL Package Random Number Generator Weakness | Critical | 22 (SSH) | Regenerate all SSH, SSL and VPN keys on the host |
| 4 | VNC Server 'password' Password | Critical | 5900 (VNC) | Set a strong VNC password |
| 5 | SSL Version 2 and 3 Protocol Detection | Critical | 25 (SMTP), 5432 (PostgreSQL) | Disable SSL 2.0/3.0 and use TLS 1.2 or higher |

> Findings 1 and 3 share one root cause (the Debian weak-key bug), reported by two separate Nessus plugins on different services.

## Key Takeaways
- An unauthenticated scan shows what an outside attacker would see.
- Many findings come from outdated and legacy services.
- An end-of-life OS (Ubuntu 8.04) can't be patched, so the only fix is to upgrade or replace it.
- A default VNC password and obsolete SSL versions are simple misconfigurations, yet Nessus rates them Critical.

## Evidence
![Scan settings](Screenshots/scan-settings.png)
![Scan summary](Screenshots/scan-summary.png)
![Vulnerabilities list](Screenshots/vulnerabilities-list.png)
![Critical finding 1](Screenshots/critical-finding-detail-1.png)
![Critical finding 2](Screenshots/critical-finding-detail-2.png)
![Critical finding 3](Screenshots/critical-finding-detail-3.png)
![Critical finding 4](Screenshots/critical-finding-detail-4.png)
![Critical finding 5](Screenshots/critical-finding-detail-5.png)

> Scanned only a lab machine I own, on an isolated network.