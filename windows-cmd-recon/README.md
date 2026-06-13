# Lab 11 – Windows User Enumeration via Command Line (SID/RID Cycling, Recon-ng)

## Objective
Use Recon-ng and Nmap to fingerprint a Windows target, then enumerate local user accounts via SID/RID cycling (`sid2user`/`user2sid`), test enumeration with the `enum` tool, and demonstrate creating/removing a local admin account.

## 1. Reconnaissance Module & Hostname Discovery
**Q1 — Full Recon-ng module for reverse-resolving netblocks to hosts:**
```
[recon-ng] > modules load recon/netblocks-hosts/reverse_resolve
```

**Q2 — Nmap script to identify a hostname:**
```bash
nmap -n --script=smb-os-discovery <target_ip_address>
```

## 2. RID Cycling — Regular User Accounts
**Q3 —** The loop starts at **1000** because regular Windows user accounts are assigned RIDs starting from 1000. The output revealed accounts: **georgia, frank, monk**.

```cmd
C:\> for /L %i in (1000,1,1010) do @sid2user \\192.168.159.144 5 21 1817208411 17951566663 987704576 %i
```

![Step 1](screenshots/step01.png)
![Step 2](screenshots/step02.png)

## 3. RID Cycling — Built-in Accounts
**Q4 —** The loop starts at **500** to check built-in accounts such as the original **Administrator** and **Guest**.

```cmd
C:\Tools> for /L %i in (500,1,501) do @sid2user \\192.168.159.144 5 21 1817208411 17951566663 987704576 %i
```

![Step 3](screenshots/step03.png)

## 4. Enumeration with Low-Privilege Credentials
```cmd
C:\> enum -u frank -p knarf -U 192.168.159.144
```

**Result:** Access denied — `frank:knarf` lacks the administrative privileges required for user enumeration with `enum`.

![Step 4](screenshots/step04.png)

## 5. Creating, Verifying, and Removing a Local Admin Account
On Windows 10 command prompt:

```cmd
C:\> net user susan 123456 /add
C:\> net localgroup Administrators susan /add
C:\> net user susan
C:\> runas /u:susan cmd.exe
```
A new shell launched successfully as **susan**, confirming admin group membership.

Cleanup:
```cmd
C:\> net localgroup Administrators susan /delete
C:\> net localgroup Administrators
C:\> net user susan /delete
C:\> net user
```

![Step 5](screenshots/step05.png)
![Step 6](screenshots/step06.png)
![Step 7](screenshots/step07.png)
![Step 8](screenshots/step08.png)
![Step 9](screenshots/step09.png)
![Step 10](screenshots/step10.png)
![Step 11](screenshots/step11.png)
![Step 12](screenshots/step12.png)

## 6. Searching for Sensitive Files
```cmd
where /R C:\ password.txt
```
Found `C:\Users\georgia\Documents\password.txt`.

![Step 13](screenshots/step13.png)

## 7. Updating the PATH Environment Variable
- Right-click **This PC → Properties → Advanced system settings → Environment Variables**.
- Under **System variables**, edited the `Path` variable.

![Step 14](screenshots/step14.png)
![Step 15](screenshots/step15.png)

## 8. Reverse DNS Lookups and Port Scanning
Wrote a `for` loop to perform reverse `nslookup` on a range of IPs, identifying the Ubuntu target at **192.168.159.138**. Created a `.bat` script that reads ports from `port.txt` and runs `nc` against each one.

![Step 16](screenshots/step16.png)
![Step 17](screenshots/step17.png)
![Step 18](screenshots/step18.png)
![Step 19](screenshots/step19.png)

## 9. Remaining Lab Instructions (Optional)

### Hostname Discovery
On Windows 7:
```cmd
C:\> ping -a 192.168.159.144
```
Result: **DESKTOP-1MMO0E9**

### SID Discovery
```cmd
C:\> cd C:\Tools
C:\> net use \\<Windows10_IP> knarf /u:frank
C:\> user2sid \\192.168.159.144 DESKTOP-1MMO0E9
```
From the output, X=1, Y=5, and the domain/computer identifier is the remainder of the SID.

```cmd
C:\> for /L %i in (1000,1,1010) do @sid2user \\<Windows10_IP> <SID_starting_with_Y> %i
C:\> for /L %i in (500,1,501) do @sid2user \\192.168.159.144 5 21 1817208411 17951566663 987704576 %i
```

![Step 20](screenshots/step20.png)
![Step 21](screenshots/step21.png)
![Step 22](screenshots/step22.png)
![Step 23](screenshots/step23.png)

### Enumeration with Valid Credentials
```cmd
C:\> enum -u georgia -p password123 -U <Windows10_IP>
C:\> enum -u georgia -p password123 -G <Windows10_IP>
```

Repeated with a different credential set (`frank:knarf`), and prepared a wordlist for dictionary-based enumeration:

```cmd
C:\> copy "C:\Program Files\Cain\Wordlists\Wordlist.txt" "C:\Tools\enum\enum"
C:\> type wordlist.txt | find /c /v ""
C:\> more wordlist.txt
C:\> enum -u monk -f wordlist.txt -D 192.168.159.144
```

![Step 24](screenshots/step24.png)
![Step 25](screenshots/step25.png)
![Step 26](screenshots/step26.png)
![Step 27](screenshots/step27.png)
![Step 28](screenshots/step28.png)
![Step 29](screenshots/step29.png)
![Step 30](screenshots/step30.png)
![Step 31](screenshots/step31.png)
![Step 32](screenshots/step32.png)

## Key Takeaways
- RID cycling (`sid2user`/`user2sid`) can enumerate Windows local accounts even without prior knowledge of usernames, since RIDs follow predictable ranges (500–501 for built-ins, 1000+ for regular users).
- The `enum` tool's success depends entirely on the privilege level of the supplied credentials.
- Even simple `net user`/`net localgroup` commands can be used to create, verify, and remove privileged accounts — useful for both legitimate administration and persistence techniques.
- Sensitive files (e.g., `password.txt`) left in user directories are an easy win for an attacker performing local file searches.
