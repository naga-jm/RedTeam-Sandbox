# Lab 2 – Netcat File Transfer & Firewall-Bypass Relay

## Objective
Transfer a file from Kali Linux to a Windows 10 host using Netcat, then build a Netcat relay on Ubuntu to pivot traffic across a firewall and obtain a root-level shell on the victim machine.

## Part 1 — File Transfer with Netcat
A file (`whoami.exe`) was sent from Kali Linux to a Windows 10 machine using a Netcat **listener** on the Kali side and a **receiver** on the Windows side. The transferred file was verified inside the `C:\tools` folder on the target.

![Step 1](screenshots/step01.png)
![Step 2](screenshots/step02.png)
![Step 3](screenshots/step03.png)
![Step 4](screenshots/step04.png)

## Part 2 — Netcat Relay to Bypass Firewall Restrictions

1. Existing firewall rules were flushed on Ubuntu:
   ```bash
   sudo iptables -F
   ```
   New firewall rules were then applied to restrict direct access.

2. A Netcat relay was set up on Ubuntu:
   - As **root**, a listener was started on port `3333`.
   - As the non-root user **georgia**, a second terminal relayed traffic from port `2222` to `3333`.

3. From Kali Linux, a connection was made to port `2222` on the victim (Ubuntu) machine.

4. The relay forwarded the connection to the root listener on port `3333`, resulting in a **root-level shell** on the victim — successfully bypassing the firewall restriction that blocked direct access to port `3333`.

![Step 5](screenshots/step05.png)
![Step 6](screenshots/step06.png)
![Step 7](screenshots/step07.png)
![Step 8](screenshots/step08.png)
![Step 9](screenshots/step09.png)

## Key Takeaways
- Netcat can be used for simple, unauthenticated file transfer between hosts.
- A Netcat relay (two chained listeners) can pivot traffic between ports/users, effectively bypassing firewall rules that block direct access to a specific port.
- Running a relay as a non-privileged user but forwarding to a root-owned listener can escalate the effective privilege of an incoming connection.
