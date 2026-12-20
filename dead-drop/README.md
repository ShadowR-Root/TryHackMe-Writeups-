# 🔐 TryHackMe — Dead Drop Walkthrough

**Difficulty:** Intermediate  
**Room:** Dead Drop  
**Platform:** TryHackMe  
**Focus:** Web Exploitation, Linux, Android APK Analysis, Network Pivoting and Active Directory

---

## 1. 🔎 Initial Enumeration

I started by enumerating the network to identify active hosts and their exposed services.

### Nmap scan

```bash
sudo nmap -sV -sC 192.168.11.0/24
```

The scan revealed multiple active hosts. The most interesting ones were:

**Host: 192.168.11.200**

| Port | Service | Version |
|---|---|---|
| 22 | SSH | OpenSSH 9.6p1 |
| 80 | HTTP | Node.js Express |

**Host: 192.168.11.250**

| Port | Service | Version |
|---|---|---|
| 22 | SSH | OpenSSH 7.6p1 |
| 139 | SMB | Samba |
| 443 | HTTPS | Unknown |
| 445 | SMB | Samba 4.7.6 |
| 8080 | HTTP Proxy | Squid 3.5.27 |

The first host exposed a web application running on Node.js Express, while the second host exposed SMB and other network services.

Time to investigate the web application. 👀

## 2. 🌐 Initial Access — SQL Injection

I opened the website and found a login page.

I decided to test it for basic SQL injection vulnerabilities.

After trying a simple SQL injection payload, I managed to bypass the login and access the administrator dashboard.

**Credentials used:**

- Username: `admin'--`
- Password: Random text

And just like that, we had access to the admin panel.

*The login page really said: authentication is optional today.* 💀

## 3. 🐚 Getting a Reverse Shell

After gaining access to the administrator dashboard, I attempted to upload a PHP reverse shell.

However, that approach didn't work.

Since the application was running on Node.js Express, I decided to try a JavaScript-based reverse shell instead.

After setting up a listener on port 4444, I successfully obtained a shell.

```bash
nc -lvnp 4444
```

**Lesson:** Always consider the technology stack when investigating an application. A PHP payload might not work in a Node.js environment.

## 4. 🔑 Credential Discovery and Cracking

After obtaining the shell, I explored the filesystem and discovered a backup directory containing credential information.

One of the entries belonged to `svc-drop`.

The hash started with `$6$`, indicating SHA-512 crypt rather than NTLM.

I saved the hash and attempted to crack it using John the Ripper.

```bash
john --format=sha512crypt --wordlist=/usr/share/wordlists/rockyou.txt hash1.txt
```

Eventually, I recovered the password:

**Username:** `svc-drop`

**Password:** `dropsofjupiter`

John can take a while, especially on slower hardware. I considered Hashcat as an alternative, but my laptop struggles with heavier workloads.

*My laptop watching me launch another cracking session:* 🗿

## 5. 📡 SSH Access and APK Discovery

With the recovered credentials, I connected to the SSH server.

```bash
ssh svc-drop@192.168.11.200
```

While exploring the backup directory, I discovered something unexpected:

`deaddrop-mobile.apk`

An Android application!

I transferred it to my local machine using SCP.

```bash
scp svc-drop@192.168.11.200:/home/svc-drop/backup/deaddrop-mobile.apk /path/to/your/local/destination
```

## 6. 📱 Android APK Reverse Engineering

This was an unexpected part of the challenge.

I had never reverse-engineered an Android APK before, and I wasn't particularly familiar with Java.

However, I knew the basics of programming from Python and was learning C.

Since this was primarily an Active Directory challenge rather than a dedicated reverse-engineering challenge, I decided to look for potentially exposed credentials instead of attempting to understand the entire application.

I used JADX to decompile and inspect the APK.

```bash
jadx-gui
```

I searched for recognizable credential-related names, such as `username` and `password`, and inspected the relevant code.

Eventually, I discovered another set of credentials:

- **Username:** `j.harris`
- **Password:** `DropsOfJupiter2026!`

Unexpected discovery, but I'll take it! 😂

## 7. 🔀 Network Pivoting

I initially couldn't connect to the internal host directly.

I decided to use the SSH access I had already obtained to establish a SOCKS proxy.

```bash
ssh -N -f -D 1080 svc-drop@192.168.11.200
```

I also configured ProxyChains in:

```text
/etc/proxychains4.conf
```

This allowed me to route supported connections through the SSH tunnel and access the internal network.

## 8. 🏢 Active Directory Enumeration

Next, I investigated the Active Directory environment.

I used BloodHound to examine the available relationships and permissions associated with `j.harris`.

During enumeration, I discovered that the account had the `AddMember` permission.

This was an important finding because it indicated that the account could potentially add members to a particular group.

## 9. ⬆️ Active Directory Privilege Escalation

After researching the permission, I discovered that the `AddMember` relationship could be used to add `j.harris` to the `ITSupport-Admins` group.

I used BloodyAD through ProxyChains to perform the group membership change.

```bash
proxychains4 bloodyad --host 192.168.11.100 -d deaddrop.loc -u j.harris -p 'DropsOfJupiter2026!' add groupMember 'ITSupport-Admins' j.harris
```

The command added `j.harris` to the `ITSupport-Admins` group.

And that was the final step of the attack chain!

## 10. 🏁 Conclusion

After completing the attack chain, I successfully obtained the room flag:

```text
THM{d34d_dr0p_d0m41n_pwn3d}
```

I'm not revealing where the flag was located. You'll have to find that yourself! 😉

---

## 🧠 What I Learned

This room exposed me to several areas of cybersecurity:

1. Network enumeration using Nmap.
2. Identifying and exploiting SQL injection.
3. Understanding application technology stacks.
4. Obtaining shell access.
5. Linux credential discovery and password cracking.
6. Basic Android APK reverse engineering using JADX.
7. SSH-based network pivoting.
8. Active Directory enumeration using BloodHound.
9. Understanding and abusing AD group membership permissions.

**My favourite unexpected part:** Reverse-engineering the Android APK. I hadn't done Android reverse engineering before, but I managed to find the information I needed without having to master Java first.

**Final thoughts:** Dead Drop was an interesting multi-stage challenge that required moving between different areas of cybersecurity rather than relying on a single vulnerability.

GG! 🏴‍☠️