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
### Parrot Network Adapters
![Parrot adapter 1](Screenshots/parrot-network-adapters/parrot-network-adapter-1.png)
![Parrot adapter 2](Screenshots/parrot-network-adapters/parrot-network-adapter-2.png)
### Target Network Adapters
![Metasploitable 2 adapter](Screenshots/targets-network-adapters/metasploitable-2-network-adapter.png)
[Windows 7 adapter](Screenshots/targets-network-adapters/win-7-network-adapter.png)
### IP addresses
![Metasploitable 2 IP](Screenshots/ip-addresses/metasploitable-2-IP-address.png)
![Parrot IP](Screenshots/ip-addresses/parrot-IP-address.png)
![Windows 7 IP](Screenshots/ip-addresses/win-7-IP-address.png)
### Ping tests
![Parrot ping test](Screenshots/ping-tests/parrot-ping-test.png)
![Metasploitable 2 ping test (failed, expected)](<Screenshots/ping-tests/metasploitable-2-ping-test(failed).png>)
![Windows 7 ping test (failed, expected)](<Screenshots/ping-tests/win-7-ping-test(failed).png>)
### Nessus
![nessusd running](Screenshots/nessus-service/nessusd-running.png)
![Nessus dashboard](Screenshots/nessus-service/nessus-dashboard.png)