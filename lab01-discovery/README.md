# Lab 1: Host Discovery and Asset Inventory

## Goal
Find every live host on the lab network and build an asset inventory.

## Results
| IP | Host | OS detected | Open ports | Notes |
|---|---|---|---|---|
| 192.168.56.101 | Metasploitable 2 | not detected | 21, 22, 23, 25, 53, 80, 111, 139, 445, 512-514, 1099, 1524, 2049 | Many legacy, insecure services |
| 192.168.56.102 | Parrot | not detected | 123, 8834 | Nessus scanner itself |
| 192.168.56.103 | Windows 7 | not detected | none visible | Host firewall blocks the scan |

## Findings
- Discovery scan found 4 hosts, including 192.168.56.100 (unplanned, likely VirtualBox DHCP).
- A host firewall hides services from a scanner, even when the host is alive.

## Evidence
![Scan settings](Screenshots/scan-settings.png)
![Hosts found](Screenshots/hosts-found.png)
![Inventory hosts](Screenshots/inventory-hosts.png)
![Metasploitable details](Screenshots/inventory-metasploitable-2.png)
![Parrot details](Screenshots/inventory-parrot.png)
![Windows 7 details](Screenshots/inventory-win7.png)