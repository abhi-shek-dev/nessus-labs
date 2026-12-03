# Lab 3: Credentialed Scan and Patch Audit (Windows 7)

## Goal
Scan Windows 7 with administrator credentials so Nessus can inspect it from the inside: missing patches, installed software and configuration.

## Scan Details
| Item | Value |
|---|---|
| Scan name | Lab03-Win7-Credentialed-Scan |
| Scanner | Nessus Essentials on Parrot (192.168.56.102) |
| Target | Windows 7 (192.168.56.103) |
| Template | Basic Network Scan with Windows credentials |
| Authentication | Local administrator account over SMB |
| Result of login | Pass |
| Duration | 33 minutes |

## Lab Preparation (Windows 7)
- Took a VirtualBox snapshot before making changes
- Allowed File and Printer Sharing through the Windows Firewall
- Started the Remote Registry service
- Set LocalAccountTokenFilterPolicy so a local admin gets full rights over the network
- Verified from Parrot: ping now succeeds and ports 135, 139 and 445 are open

## Before vs After Credentials
| | Lab 1 (no credentials) | Lab 3 (credentialed) |
|---|---|---|
| Open ports visible | None (firewall blocked) | 135, 139, 445 (checked with nmap) |
| OS detected | No | Windows 7 (build 6.1.7601) |
| Missing patches visible | No | Yes (63 remediation actions) |
| Authentication | n/a | Pass |

## Results Summary
| Severity | Count |
|---|---|
| Critical | 53 |
| High | 323 |
| Medium | 72 |
| Low | 9 |
| Info | 104 |
| **Total** | **561** |

## Top 5 Critical Findings
| # | Finding | Severity | Port | Evidence | Fix |
|---|---|---|---|---|---|
| 1 | MS11-020: Vulnerability in SMB Server Could Allow Remote Code Execution (2508429) | Critical | 445 (SMB) | Srv.sys is 6.1.7601.17514, needs 6.1.7601.17565 | Install KB2508429 |
| 2 | Microsoft Windows 7 SEoL | Critical | Whole OS | Windows 7 (build 6.1.7601) detected, which is past end of support | Upgrade to a supported Windows version |
| 3 | MS11-083: Vulnerability in TCP/IP Could Allow Remote Code Execution | Critical | 445 (SMB) | tcpip.sys is 6.1.7601.17514, needs 6.1.7601.17697 | Install KB2588516 |
| 4 | MS13-062: Vulnerability in Remote Procedure Call Could Allow Elevation of Privilege | Critical | 445 (SMB) | Rpcrt4.dll is 6.1.7601.17514, needs 6.1.7601.18205 | Install KB2849470 |
| 5 | MS13-001: Vulnerability in Windows Print Spooler Components Could Allow Remote Code Execution | Critical | 445 (SMB) | win32spl.dll is 6.1.7601.17514, needs 6.1.7601.17994 | Install KB2769369 |

> Each patch finding is proven by Nessus logging in and reading the real file version, which is what makes a credentialed scan more reliable than an outside guess.

## Key Takeaways
- The same host that showed no open ports in Lab 1 produced 561 findings once Nessus could log in.
- A credentialed scan proves a patch is missing by reading the actual file version, which makes it more accurate than a remote guess.
- Windows 7 is end of life, so many of these findings can only be fixed by upgrading the OS.
- The Remediations tab groups the findings into 63 actions, which helps decide what to fix first.

## Evidence
![Windows 7 preparation commands](Screenshots/win7-commands.png)
![Ping and nmap after the firewall change](Screenshots/ping-nmap-after.png)
![Scan settings](Screenshots/scan-settings.png)
![Credentials configuration](Screenshots/credentials-config.png)
![Authentication pass and scan summary](Screenshots/auth-success___scan-summary.png)
![Missing patches](Screenshots/missing-patches.png)
![Finding detail: MS11-020](Screenshots/finding-detail.png)

> Scanned only a lab machine I own, on an isolated network. No passwords are stored in this repository.