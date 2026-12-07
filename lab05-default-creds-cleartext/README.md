# Lab 5: Default Credentials and Cleartext Services (Metasploitable 2)

## Goal
Find weak logins and unencrypted services on Metasploitable 2 with Nessus, then prove one of them by capturing a login in plain text.

## Method
**Part A: Nessus findings.** I searched the results of `Lab02-Metasploitable2-Scan` (Nessus Essentials) for `telnet`, `ftp`, `rlogin`, `vnc` and `unencrypted`, and recorded five findings about weak logins and unencrypted services. No new scan was needed.

**Part B: Manual proof.** I captured an FTP login with Wireshark on the lab network and read the credentials from the capture.

## Findings
| # | Finding | Severity | Port | Why it matters | Fix |
|---|---|---|---|---|---|
| 1 | Unencrypted Telnet Server | Medium | 23 (Telnet) | Logins, passwords and commands travel as readable text, so anyone watching the network can capture them. The banner even advertises the default login msfadmin/msfadmin | Disable Telnet and use SSH instead |
| 2 | FTP Server Detection | Info | 21 (vsFTPd 2.3.4), 2121 (ProFTPD 1.3.1) | Two FTP servers are exposed. FTP sends credentials in cleartext, and the banners reveal old software versions | Replace FTP with SFTP or FTPS, and upgrade or remove the old servers |
| 3 | rlogin Service Detection | High | 513 (rlogin) | An old remote login service that sends data in cleartext and can allow logins without passwords through trust files | Comment out the `login` line in `/etc/inetd.conf` and restart inetd, or disable the service and use SSH |
| 4 | VNC Server 'password' Password | Critical | 5900 (VNC) | Nessus logged in with the password "password". Anyone on the network could take control of the system | Secure the VNC service with a strong password |
| 5 | VNC Server Unencrypted Communication Detection | Info | 5900 (VNC) | The VNC security type in use (VNC authentication) does not fully encrypt the session | Nessus gives no solution here. Common practice is to tunnel VNC through SSH or a VPN |

## How I Proved It (Cleartext FTP Login)
1. Started a Wireshark capture on Parrot's lab interface (192.168.56.102) with the display filter `ftp`.
2. Logged in to the FTP service on Metasploitable 2 (192.168.56.101) from the terminal with the default account `msfadmin`.
3. Stopped the capture and found the `USER msfadmin` and `PASS msfadmin` packets.
4. The username and password were readable in the packet details, with no decoding needed.

This confirms what the scanner reported: anyone who can see the network traffic can read FTP logins. The same applies to Telnet and rlogin.

## Key Takeaways
- A scanner finding is a claim. Reproducing it by hand, as I did with FTP, turns it into evidence.
- Cleartext protocols (Telnet, FTP, rlogin) expose credentials to anyone on the network path. The fix is an encrypted alternative: SSH, SFTP or FTPS.
- Default and weak credentials (msfadmin/msfadmin, the VNC password "password") rate Critical because they need no skill to abuse.
- Info findings still matter. The FTP and VNC detection results revealed old software and weak protocols.
- Findings 1 to 4 are good candidates to fix in Lab 9 (disable the legacy services, set a strong VNC password), then rescan to show the change.

## Evidence
![Search: telnet](Screenshots/search-telnet.png)
![Finding 1: Unencrypted Telnet Server](Screenshots/finding-1.png)
![Search: ftp](Screenshots/search-ftp.png)
![Finding 2: FTP Server Detection](Screenshots/finding-2.png)
![Search: rlogin](Screenshots/search-rlogin.png)
![Finding 3: rlogin Service Detection](Screenshots/finding-3.png)
![Search: vnc](Screenshots/search-vnc.png)
![Finding 4: VNC 'password' Password](Screenshots/finding-4.png)
![Search: unencrypted](Screenshots/search-unencrypted.png)
![Finding 5: VNC unencrypted communication](Screenshots/finding-5.png)
![FTP login in the terminal](Screenshots/ftp-login-terminal.png)
![Wireshark showing the FTP credentials in cleartext](Screenshots/wireshark-ftp-cleartext.png)
![Wireshark Follow TCP Stream](Screenshots/wireshark-follow-stream.png)

> Done only on lab machines I own, on an isolated network. The credentials shown are the published defaults of Metasploitable 2.