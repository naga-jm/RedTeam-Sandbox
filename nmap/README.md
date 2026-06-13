# Lab 4 – Network Scanning and Service Detection with Nmap

## Objective
Use Nmap and supporting tools (`nslookup`, `host`, `ping`, NSE scripts) to identify hosts, detect services on non-standard ports, enumerate web server configuration, and gather WHOIS/IP-range information for a target organization.

## 1. Service Version Detection
Nmap's default service database (`nmap-services`) maps known ports to services, but a service running on a non-standard port can be misidentified. The `-sV` (version scan) option sends probes and analyzes responses to correctly identify the running service.

```bash
# nmap -n -sV <Ubuntu_IP-Address>
```

## 2. Resolving Target IP Addresses
Used multiple lookup methods to resolve `www.ucmo.edu`:

```bash
nslookup www.ucmo.edu
host www.ucmo.edu
```

![Step 1](screenshots/step01.png)
![Step 2](screenshots/step02.png)

## 3. Enumerating robots.txt via NSE
Ran the `http-robots.txt` script against the UCM web server on both HTTP and HTTPS ports:

```bash
nmap -n --script=http-robots.txt 153.91.1.10 -p 80,443
nmap -n --script=http-robots.txt 153.91.1.10 -p 80
```

**Result:** When scanning only port 80, the script returned no disallowed entries — indicating UCM's server serves `robots.txt` **only over HTTPS** as a security/configuration choice.

![Step 3](screenshots/step03.png)
![Step 4](screenshots/step04.png)
![Step 5](screenshots/step05.png)

## 4. SSH Configuration & Service Verification
Edited SSH daemon configuration and reloaded the service, then verified the listening port:

```bash
nano /etc/ssh/sshd_config
killall -HUP sshd
netstat -nat | grep 22
```

![Step 6](screenshots/step06.png)
![Step 7](screenshots/step07.png)
![Step 8](screenshots/step08.png)

## 5. Host Discovery and Nmap Service Files
From Kali Linux (root), identified the Ubuntu target IP and ran a basic scan:

```bash
nmap -n 192.168.121.128
```

Reviewed/edited Nmap's service definition files:

```bash
sudo gedit /usr/share/nmap/nmap-services
sudo gedit /usr/share/nmap/nmap-service-probes
nmap -n -sV 192.168.121.128
```

![Step 9](screenshots/step09.png)
![Step 10](screenshots/step10.png)
![Step 11](screenshots/step11.png)
![Step 12](screenshots/step12.png)
![Step 13](screenshots/step13.png)

## 6. OS Detection on Windows 10 Target
```bash
nmap -n --script=smb-os-discovery 192.168.121.130
ping www.ucmo.edu
nmap -O 192.168.121.130 -oX /tmp/Win10_Scan.xml
```

![Step 14](screenshots/step14.png)
![Step 15](screenshots/step15.png)
![Step 16](screenshots/step16.png)

## 7. WHOIS Lookup via Nmap NSE
```bash
nmap --script whois-ip 153.91.1.10
```

**Result:** Two open ports were identified. The `whois-ip` script pulled registration data from ARIN showing UCM's IP range (153.91.0.0 – 153.91.255.255), organization name "University of Central Missouri," country US, and technical contact details.

![Step 17](screenshots/step17.png)
![Step 18](screenshots/step18.png)
![Step 19](screenshots/step19.png)
![Step 20](screenshots/step20.png)

## Key Takeaways
- `-sV` is essential for correctly identifying services on non-standard ports.
- NSE scripts (`http-robots.txt`, `smb-os-discovery`, `whois-ip`) extend Nmap far beyond simple port scanning into web enumeration, OS fingerprinting, and organizational reconnaissance.
- WHOIS data obtained via Nmap can reveal an organization's full IP allocation range and administrative contacts.
