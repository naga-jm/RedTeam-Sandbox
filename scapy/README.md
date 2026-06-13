# Lab 5 – Packet Crafting, Sniffing & Traceroute Internals with Scapy

## Objective
Use `tcpdump` and `Scapy` to analyze ARP, TCP, ICMP, and UDP traffic; understand the three-way handshake and connection resets; inspect traceroute's use of TTL and UDP; write packet sniffers; and craft/spoof packets including an ICMP echo-reply spoofer and a UDP port scanner.

## 1. ARP and TCP Fundamentals
- **ARP** is required because Kali only knows the Ubuntu machine's IP, not its MAC address — ARP resolves IP-to-MAC mappings for data-link delivery.
- A **TCP SYN** packet was sent from Kali to Ubuntu on port 80 (HTTP) to check if a web server was listening.
- `tcpdump` showed the **source port used by Kali was port 20**.

```bash
tcpdump -nn host <Kali_IP> and host <Ubuntu_IP> and not arp
```

![Step 1](screenshots/step01.png)
![Step 2](screenshots/step02.png)

## 2. Analyzing the Handshake / Reset
- Port 80 on Ubuntu was **closed** — it responded with `RST` instead of `SYN-ACK`, meaning no service was listening.
- Sequence observed: Kali → Ubuntu `SYN` (port 80), Ubuntu → Kali `[S]` (SYN-ACK), then Kali → Ubuntu `RST` (connection aborted instead of completing the handshake).
- Possible reasons Kali reset the connection: it may have been part of an Nmap scan (testing for open ports without completing the connection), the source port (20) may be reserved, or a firewall restricted it.

![Step 3](screenshots/step03.png)
![Step 4](screenshots/step04.png)

## 3. Scapy Basics — Sending/Receiving Packets
```python
ans, unans = sr(...)
ans[0]
ans[0][0]   # packet sent
ans[0][1]   # packet received
```

![Step 5](screenshots/step05.png)
![Step 6](screenshots/step06.png)

## 4. ICMP Echo Requests (Ping) via Scapy
```bash
tcpdump -nnX icmp
```
```python
packet = IP(dst="<Windows10_IP>")/ICMP()/"Hello"
response = srloop(packet, count=3)
ls(ICMP)
```

**Result:** Scapy sent three ICMP Echo Requests to the Windows 10 machine, which replied with three Echo Replies, confirming it was online.

![Step 7](screenshots/step07.png)
![Step 8](screenshots/step08.png)
![Step 9](screenshots/step09.png)

## 5. Port Scanning with Scapy
Analysis of scan output showed **ports 21 and 22 open** (responded with `[S]` flags) and **ports 20, 23–30 closed** (responded with `[R]` flags).

![Step 10](screenshots/step10.png)
![Step 11](screenshots/step11.png)

## 6. Traceroute Internals
```bash
tcpdump -nnv -s0 host <Kali_IP> and not arp -w p.pcap
traceroute -n 8.8.8.8
```
```python
packets = rdpcap("p.pcap")
packets[0]
```

- **Transport protocol used by traceroute:** UDP (`proto=udp`).
- **Initial TTL:** 1.
- **Initial destination port:** 33434.
- Traceroute sends UDP packets to high-numbered ports starting at 33434 with progressively increasing TTL values. Each packet expires at successive routers, which respond with **ICMP Time Exceeded**, until the destination returns **ICMP Port Unreachable**, completing the trace.

![Step 12](screenshots/step12.png)
![Step 13](screenshots/step13.png)
![Step 14](screenshots/step14.png)

## 7. Writing a Custom Sniffer
```python
help(sniff)
```
```bash
cd /tmp
sudo gedit sniff.py
sudo python3 sniff.py
```
A Python sniffer was written to capture only ICMP packets originating from the Windows 10 VM. After pinging `8.8.8.8` from Windows, the sniffer's output was verified.

![Step 15](screenshots/step15.png)
![Step 16](screenshots/step16.png)
![Step 17](screenshots/step17.png)

## 8. Spoofed UDP Packet
A Python script was written (on Kali) to craft and send a spoofed UDP packet containing the payload `"Hello World"`, with the source IP forged to appear as the Windows 10 VM and the destination set to the Ubuntu VM.

```bash
# Ubuntu - set up listener
nc -luvp 3333

# Kali - send spoofed packet
sudo python3 sniff.py
```

**Result:** Ubuntu received the "Hello World" UDP packet, confirming the spoofed packet was successfully delivered. A follow-up test using `nc -lvp 3333` (default TCP mode) received nothing, since UDP packets are ignored by a TCP listener.

![Step 18](screenshots/step18.png)
![Step 19](screenshots/step19.png)
![Step 20](screenshots/step20.png)
![Step 21](screenshots/step21.png)

## 9. Scapy-Based Port Scanner (TCP 10–100)
A Python script using Scapy was written to scan Metasploitable's TCP ports 10–100.

```bash
sudo python3 sniff.py
```

**Result:** Ports **21, 22, 23, 25, 53, 80** responded as open (`[S]`); all remaining ports in the range were closed (`[R]`).

![Step 22](screenshots/step22.png)
![Step 23](screenshots/step23.png)
![Step 24](screenshots/step24.png)
![Step 25](screenshots/step25.png)
![Step 26](screenshots/step26.png)

## 10. ICMP Echo-Reply Spoofer (Network Sweeper)
A Python script using Scapy's `sniff()` function was implemented:
- Filters for `icmp` traffic.
- `prn=spoof_icmp_reply` is called for every captured packet.
- For each **ICMP Echo Request (type=8)**, the script fabricates a spoofed **ICMP Echo Reply (type=0)** by swapping source/destination IPs and replicating the `id` and `seq` fields.

**Test:** From Windows 10, `ping 4.3.2.1` was issued. After running the spoofing script on Kali, successful replies were observed from `4.3.2.1` — even though that address does not exist — proving the spoofed replies worked. A normal ping to `8.8.8.8` was also observed for comparison.

![Step 27](screenshots/step27.png)
![Step 28](screenshots/step28.png)
![Step 29](screenshots/step29.png)
![Step 30](screenshots/step30.png)
![Step 31](screenshots/step31.png)
![Step 32](screenshots/step32.png)
![Step 33](screenshots/step33.png)
![Step 34](screenshots/step34.png)
![Step 35](screenshots/step35.png)
![Step 36](screenshots/step36.png)

## Key Takeaways
- Scapy provides fine-grained control for crafting, sending, sniffing, and analyzing packets at multiple OSI layers.
- TCP flags (`SYN`, `SYN-ACK`, `RST`) reveal port state and connection behavior.
- Traceroute's TTL-incrementing UDP probes and ICMP error responses can be reconstructed and understood via raw packet capture.
- IP spoofing can be used (in a lab setting) to forge ICMP replies, demonstrating why source-IP validation matters for network security.
