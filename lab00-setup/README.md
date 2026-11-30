# Lab 0: Setup (Isolated Network + Nessus)

## Goal
Build an isolated lab network and install Nessus Essentials on Parrot Security.

## Lab Machines
| Hostname | OS | IP | Role |
|---|---|---|---|
| Parrot | Parrot Security | 192.168.56.102 | Scanner (Nessus) |
| Metasploitable 2 | Ubuntu (intentionally vulnerable) | 192.168.56.101 | Target |
| Windows 7 | Windows 7 | 192.168.56.103 | Target |

## Network Design
- VirtualBox Host-Only network: 192.168.56.0/24
- Targets are Host-Only, so they have no internet or LAN access
- Parrot has a second NAT adapter for Nessus plugin updates

## Steps Performed
1. Changed target adapters from Bridged to Host-Only
2. Verified connectivity with ping tests
3. Confirmed targets cannot reach the internet
4. Installed and activated Nessus Essentials on Parrot

## Evidence
![Parrot adapters](screenshots/FILENAME.png)
![IP addresses](screenshots/FILENAME.png)
![Ping tests](screenshots/FILENAME.png)
![Nessus dashboard](screenshots/FILENAME.png)