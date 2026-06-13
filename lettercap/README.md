# Lab 6 – MITM Attacks and Session Hijacking with Ettercap

## Objective
Build Ettercap from source, capture FTP credentials in cleartext using Wireshark, and perform a man-in-the-middle (MITM) ARP-poisoning attack with Ettercap to intercept and reset an active SSH session.

## 1. Building Ettercap from Source
```bash
sudo apt-get install debhelper bison check cmake flex ghostscript libbsd-dev \
  libcurl4-openssl-dev libgeoip-dev libltdl-dev libluajit-5.1-dev \
  libncurses5-dev libnet1-dev libpcap-dev libpcre3-dev libssl-dev \
  libgtk-3-dev libgtk2.0-dev

cd /opt
sudo git clone https://github.com/Ettercap/ettercap
cd ettercap
sudo mkdir build
cd build
sudo cmake ..
sudo make
sudo make install
```

![Step 1](screenshots/step01.png)
![Step 2](screenshots/step02.png)
![Step 3](screenshots/step03.png)

## 2. Configuring Ettercap and Enabling IP Forwarding
Edited the Ettercap configuration to allow it to run with elevated privileges and enable plugin support:

```bash
sudo gedit /etc/ettercap/etter.conf
```
- Changed `ec_uid` and `ec_gid` to `0`.
- Uncommented the iptables redirection rules for Linux.

Enabled IP forwarding:
```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

![Step 4](screenshots/step04.png)
![Step 5](screenshots/step05.png)
![Step 6](screenshots/step06.png)

## 3. Capturing FTP Credentials with Wireshark
Installed the FTP client and captured an FTP login with Wireshark:

```bash
sudo apt-get install ftp
sudo wireshark
ftp <Metasploitable_2_IP_Address>
```

Logged in with username **anonymous** / password **pass123**.

While Wireshark captured packets, the filter `tcp and ip.dst==<Metasploitable_2_IP>` was applied. A packet was selected and followed via **Follow → TCP Stream** to reveal the cleartext **username and password** sent over FTP.

![Step 7](screenshots/step07.png)
![Step 8](screenshots/step08.png)
![Step 9](screenshots/step09.png)
![Step 10](screenshots/step10.png)
![Step 11](screenshots/step11.png)

A second FTP login was performed from the Ubuntu Linux machine (anonymous / pass123). Filtering on `tcp and ip.dst==192.168.121.131` showed **no matching packets**, confirming traffic from a different host was not visible without MITM positioning.

![Step 12](screenshots/step12.png)
![Step 13](screenshots/step13.png)

## 4. ARP Poisoning with Ettercap GUI
```bash
sudo ettercap -G
```
- Turned off **"Sniffing at startup"**.
- Selected **eth0** as the primary interface.
- Opened **Hosts List**, added the Ubuntu Linux machine to **Target 1** and the Metasploitable 2 machine to **Target 2**.
- Ensured **"Sniff remote connections"** was checked, then clicked **OK** to start ARP poisoning (MITM).

![Step 14](screenshots/step14.png)
![Step 15](screenshots/step15.png)
![Step 16](screenshots/step16.png)
![Step 17](screenshots/step17.png)
![Step 18](screenshots/step18.png)
![Step 19](screenshots/step19.png)

## 5. Terminating a Victim's SSH Session (TCP Reset)
- Clicked **STOP MITM** to halt ARP poisoning.
- Wrote/used a TCP reset script:
  ```bash
  sudo gedit tcp_reset.py
  sudo chmod u+x tcp_reset.py
  sudo ./tcp_reset.py
  ```
- On Ubuntu, issued FTP commands (`ls`) to verify the prior session.
- Established an SSH session from Ubuntu to Metasploitable:
  ```bash
  ssh msfadmin@<metasploitable_IP_Address>
  ```
  (password: **msfadmin**)

**Result:** After the TCP reset script ran, the SSH session showed **"connection reset by peer"** and the connection closed — confirming the attack successfully **terminated the SSH session**.

![Step 20](screenshots/step20.png)
![Step 21](screenshots/step21.png)
![Step 22](screenshots/step22.png)
![Step 23](screenshots/step23.png)
![Step 24](screenshots/step24.png)
![Step 25](screenshots/step25.png)
![Step 26](screenshots/step26.png)
![Step 27](screenshots/step27.png)
![Step 28](screenshots/step28.png)
![Step 29](screenshots/step29.png)
![Step 30](screenshots/step30.png)
![Step 31](screenshots/step31.png)

## Key Takeaways
- FTP transmits credentials in cleartext, easily captured with Wireshark.
- ARP poisoning via Ettercap allows an attacker to position themselves as a man-in-the-middle between two hosts on the same LAN.
- Combined with a custom TCP reset script, an attacker positioned via ARP poisoning can forcibly terminate active sessions (e.g., SSH) belonging to a victim.
