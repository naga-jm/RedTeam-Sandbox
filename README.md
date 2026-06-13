# Ethical Hacking Lab Portfolio

A collection of hands-on labs completed as part of an Ethical Hacking / Penetration Testing course. Each lab was performed in an isolated virtual lab environment (Kali Linux, Ubuntu, Metasploitable 2, Windows 7, and Windows 10 VMs) and documents the tools, commands, and findings for each exercise.

> **Disclaimer:** All activities documented here were performed against systems and networks I owned or was explicitly authorized to test, within a controlled academic lab environment (private `192.168.x.x` ranges). This content is for educational purposes only. Do not attempt these techniques against systems you do not own or have explicit, written permission to test.

## Labs

| Lab | Topic | Tools |
|-----|-------|-------|
| [Lab 2](lab02-netcat-relay/) | Netcat file transfer & firewall-bypass relay | Netcat, iptables |
| [Lab 3](lab03-recon-ng/) | OSINT reconnaissance | Recon-ng |
| [Lab 4](lab04-nmap/) | Network scanning & service detection | Nmap, nslookup, host |
| [Lab 5](lab05-scapy/) | Packet crafting, sniffing & traceroute internals | Scapy, tcpdump |
| [Lab 6](lab06-ettercap/) | MITM attacks & session hijacking | Ettercap, Wireshark |
| [Lab 7](lab07-meterpreter-port-forwarding/) | Meterpreter post-exploitation | Metasploit, Meterpreter |
| [Lab 8](lab08-midterm-nessus-scan/) | Vulnerability scanning & backdoor detection | Nessus, Metasploit |
| [Lab 9–10](lab09-10-metasploit-modules/) | Metasploit modules & client-side exploitation | Metasploit, msfvenom |
| [Lab 11](lab11-windows-cmd-recon/) | Windows user enumeration (SID/RID cycling) | sid2user, user2sid, enum, Recon-ng |
| [Lab 12](lab12-remote-command-execution/) | Remote command execution | PsExec, sc, wmic, Netcat |
| [Lab 13](lab13-hydra-password-guessing/) | Password guessing & wordlist analysis | xHydra, pw-inspector |

## Skills Demonstrated
- Network reconnaissance and OSINT (Recon-ng, Nmap, WHOIS)
- Packet analysis and crafting (Scapy, tcpdump, Wireshark)
- Man-in-the-middle attacks (Ettercap, ARP poisoning)
- Exploitation and post-exploitation with Metasploit/Meterpreter
- Vulnerability scanning with Nessus and database integration
- Windows enumeration and remote command execution (PsExec, WMIC, SC)
- Password attacks (Hydra) and credential policy analysis
- Firewall evasion and relay/pivot techniques
