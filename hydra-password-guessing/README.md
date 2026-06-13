# Lab 13 – Password Guessing with Hydra (xHydra) and Wordlist Analysis

## Objective
Use xHydra (Hydra GUI) to perform online password-guessing attacks against SSH and SMB services, capture the attack traffic with `tcpdump`, and analyze/filter password wordlists with `pw-inspector`.

## Question 1 — Single-Threaded SMB Guessing
xHydra used **one thread (task)** for SMB password guessing because the SMB protocol does not handle parallel connections efficiently. Hydra automatically reduces the task count to 1 to avoid connection issues with SMB, as shown in the tool's output.

## Question 2 — SMB Destination Port
The destination port used was **445**, as shown in the target line:
```
[DATA] attacking smb://192.168.159.135:445/Both
```
SMB communicates directly over TCP port 445.

## 1. SSH Password Guessing with xHydra
```bash
cat /usr/share/john/password.lst
sudo xhydra
```

Configuration:
- **Single Target:** `127.0.0.1`
- **Protocol:** `ssh`
- **Username:** `monk`
- **Password list:** selected via File System → `usr/share/john/password.lst`
- Enabled **"Try login as password"** and **"Try empty password"**
- Started the attack from the **Start** tab.

![Step 1](screenshots/step01.png)
![Step 2](screenshots/step02.png)
![Step 3](screenshots/step03.png)
![Step 4](screenshots/step04.png)
![Step 5](screenshots/step05.png)
![Step 6](screenshots/step06.png)

## 2. SMB Password Guessing Against Windows 7
Target: `192.168.159.135` (Windows 7). Selected the password list (`password.lst`) the same way as above.

Captured traffic during the attack:
```bash
sudo tcpdump -nn host <Windows7_IP>
```

Started the attack from the **Start** tab.

![Step 7](screenshots/step07.png)
![Step 8](screenshots/step08.png)
![Step 9](screenshots/step09.png)
![Step 10](screenshots/step10.png)
![Step 11](screenshots/step11.png)
![Step 12](screenshots/step12.png)

## 3. Filtering the Wordlist with pw-inspector

```bash
cat /usr/share/john/password.lst | pw-inspector -m 5 -l -n -s -c 2 | wc -l
```

**Explanation of the command:**
- `cat /usr/share/john/password.lst` — reads the password list file.
- `pw-inspector -m 5` — minimum password length of 5.
- `-l -n -s` — requires a lowercase letter, at least one number, and at least one special character.
- `-c 2` — requires at least **2 character classes** (from lowercase/number/special) to be present.
- `wc -l` — counts the number of matching passwords.

![Step 13](screenshots/step13.png)
![Step 14](screenshots/step14.png)
![Step 15](screenshots/step15.png)
![Step 16](screenshots/step16.png)
![Step 17](screenshots/step17.png)
![Step 18](screenshots/step18.png)

## Key Takeaways
- Protocol characteristics (e.g., SMB's connection handling) affect how brute-force tools throttle concurrency.
- xHydra provides a GUI front-end for Hydra, simplifying configuration of target, protocol, username/wordlist, and attack options.
- `pw-inspector` can filter large wordlists down to passwords meeting specific complexity policies, useful for both attack-list tuning and assessing an organization's password-policy strength.
