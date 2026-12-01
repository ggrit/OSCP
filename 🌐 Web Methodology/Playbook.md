---
aliases: [Web Playbook, Web Methodology Playbook]
tags: [oscp, web, playbook]
---
# Playbook

## When

Port 80, 443, 8080, 8443, 8000, 3000 — or HTTP on a non-standard port (`-sV` will say so). You have no shell yet, or you have one and the web app is the way in.

## Goal

Turn an open HTTP port into an interactive shell, then into `local.txt` and `proof.txt`. Privilege escalation is a separate playbook: this one ends when you have a shell.

## Rules that decide the exam

- **`sqlmap` is prohibited.** It is an automatic exploitation tool. Everything manual, or your own script.
- **Metasploit modules: one machine only.** `msfvenom` and `multi/handler` are allowed on every machine.
- **A webshell is not proof.** You need an interactive shell, then `cat local.txt` / `proof.txt` from its original location, with the target IP visible in the screenshot.
- **Time-box**: 20–30 minutes per technique. If it does not move, go back to the signal list and pick the next one.
- **Do not modify the app** unless the exploit requires it. No deleting files, no touching the database schema.

## Order of work

```text
1. curl -I, source, robots.txt        → 2 minutes, tells you the stack
2. vhosts                             → often IS the foothold
3. directory brute with extensions    → backups, configs, panels
4. CMS / version → searchsploit       → a known CVE
5. pick the technique from the signal
6. shell → local.txt → privesc playbook
```

> Do not open Burp before step 1. A version banner is worth more than a payload you guessed.

## Step 1 — Fingerprint

```shell
curl -I http://<ip>
curl -s http://<ip> | head -50
curl -s -I http://<ip> | grep -iE 'server|x-powered-by|set-cookie|x-aspnet|x-generator'
```

> `Server`, `X-Powered-By`, `X-AspNet-Version` and the cookie name (`PHPSESSID`, `JSESSIONID`, `ASP.NET_SessionId`) identify the stack. That is what you search for later.

```shell
whatweb -a 3 http://<ip>
sudo nmap -p 80,443 -sV --script http-title,http-headers,http-server-header,http-enum <ip>
```

```shell
openssl s_client -connect <ip>:443 -servername <host> </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

> The certificate often leaks internal hostnames in CN or SAN. Those names are vhost candidates.

```shell
curl -s -I http://<ip> | grep -i location
```

> A redirect to a hostname means vhosts. Go to step 2 before anything else.

> Full note: [[OSCP/TTP/🌐 Web Methodology/Enumeration/Fingerprinting|Fingerprinting]].

## Step 2 — Virtual hosts

```shell
curl -s http://<ip> | wc -c
curl -s -H "Host: doesnotexist.<domain>" http://<ip> | wc -c
```

> Two sizes. If they differ, the server answers differently per `Host` and vhost fuzzing will pay. If they are equal, that size is your filter.

```shell
gobuster vhost -u http://<domain> -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain -t 50
```

```shell
ffuf -c -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -u http://<domain> -H "Host: FUZZ.<domain>" -fs <size>
ffuf -c -w /usr/share/seclists/Discovery/DNS/namelist.txt -u http://<ip>/ -H "Host: FUZZ" -fs <size>
```

> `-fs <size>` filters the miss size. `-ac` auto-calibrates when the size varies. `namelist.txt` is for bare names (`intranet`, `dev`, `admin`) with no domain suffix.

```shell
echo "<ip> <vhost>" | sudo tee -a /etc/hosts
```

> Add it to `/etc/hosts` the moment you find it, then **restart from step 1** on the new name. A vhost is a different app, not a different page.

> Full note: [[OSCP/TTP/🌐 Web Methodology/Enumeration/Virtual Hosts|Virtual Hosts]].

## Step 3 — Directories and files

Manual first, it costs seconds:

```shell
curl -s http://<ip>/robots.txt
curl -s http://<ip>/sitemap.xml
curl -s http://<ip>/.git/HEAD
curl -s -I http://<ip>/server-status
```

> Also read the HTML source and the JS files. Comments, API paths and credentials end up there.

```shell
gobuster dir -u http://<ip> -w /usr/share/seclists/Discovery/Web-Content/common.txt -t 50 -x php,txt,html,bak,old,zip
```

> Start with `common.txt`. A bigger list only if nothing turns up: `-x` extensions matter more than list size.

```shell
feroxbuster -u http://<ip> -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt -x php,txt,html,bak
```

> `feroxbuster` recurses on its own. Use it when the first level shows directories.

Files worth requesting by hand:

```text
/.git/HEAD  /.git/config  /.env  /.env.bak
/config.php  /config.php.bak  /wp-config.php  /web.config
/appsettings.json  /application.properties
/backup.zip  /backup.sql  /db.sql  /dump.sql
/.htaccess  /.htpasswd  /phpinfo.php  /Thumbs.db
```

> A 200 on a backup or a config is loot, not a detail. Read it, extract credentials, reuse them on SSH, SMB and the database before looking for an exploit.

> Full note: [[OSCP/TTP/🌐 Web Methodology/Enumeration/Directory & Files|Directory & Files]].

## Step 4 — CMS and version

```shell
curl -s http://<ip>/ | grep -i generator
curl -s http://<ip>/readme.html | head
curl -s http://<ip>/wp-json/wp/v2/users
```

```shell
wpscan --url http://<ip> --enumerate u,ap,at --plugins-detection aggressive
```

> `--enumerate u` gives usernames for the password attacks. `vp`/`vt` need a WPScan API token.

```shell
searchsploit <product> <version>
searchsploit -m <EDB-ID>
```

> Match the **exact** version. A range in the title (`< 2.5.26`) is a hint, not a guarantee: check the affected versions in the CVE or in the exploit header.

> Full notes: [[OSCP/TTP/🌐 Web Methodology/Enumeration/CMS WordPress|CMS WordPress]] · [[OSCP/TTP/🌐 Web Methodology/Enumeration/Find Exploit|Find Exploit]].

## Step 5 — Pick the technique

| Signal | Technique |
| --- | --- |
| Login form, cookie, JWT | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Authentication & Access Control\|Authentication & Access Control]] |
| Upload form, avatar, media library | [[OSCP/TTP/🌐 Web Methodology/Exploitation/File Upload\|File Upload]] |
| `?page=`, `?file=`, `?include=` | [[OSCP/TTP/🌐 Web Methodology/Exploitation/File Inclusion\|File Inclusion]] |
| `../` in a path parameter | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Directory Traversal\|Directory Traversal]] |
| `ping`, `host`, `ip` parameter | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Command Injection\|Command Injection]] |
| `id=`, `user=`, `search=` | [[OSCP/TTP/🌐 Web Methodology/Exploitation/SQL Injection/SQL Injection\|SQL Injection]] |
| `url=`, `image=`, `webhook=` | [[OSCP/TTP/🌐 Web Methodology/Exploitation/SSRF\|SSRF]] |
| XML body, SOAP, `.docx` upload | [[OSCP/TTP/🌐 Web Methodology/Exploitation/XXE\|XXE]] |
| Input rendered in a template | [[OSCP/TTP/🌐 Web Methodology/Exploitation/SSTI\|SSTI]] |
| `O:8:`, `rO0AB`, `__type` | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Deserialization\|Deserialization]] |
| 403 on a path | [[OSCP/TTP/🌐 Web Methodology/Exploitation/HTTP Verb Tampering\|HTTP Verb Tampering]] |
| `/api/`, JSON body | [[OSCP/TTP/🌐 Web Methodology/Exploitation/APIs\|APIs]] |
| Version banner, public PoC | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Web Exploits\|Web Exploits]] |

> One parameter can be several attacks: `?file=` may be LFI, traversal or SSRF. Try all three before discarding it.

> The full decision table, with blind tests and bypasses, is in [[OSCP/TTP/🌐 Web Methodology/Exploitation/Index|Exploitation Index]].

## Step 6 — Shell and proof

```shell
nc -lvnp 443
```

```shell
python3 -c 'import pty; pty.spawn("/bin/bash")'
```

> A reverse shell without a tty truncates output and breaks `sudo`. Upgrade it before you run anything long.

```shell
id
cat /home/<user>/local.txt
```

> `local.txt` is readable by the unprivileged user: it proves the foothold. `proof.txt` needs root — that is the next playbook.

> Shells: [[OSCP/TTP/🧩 Pre-exploitation/Shells/Web Shells/PHP|PHP Web Shell]] · [[OSCP/TTP/🧩 Pre-exploitation/Shells/Windows/Windows Shells|Windows Shells]]

## Common blockers

| Symptom | Cause | Fix |
| --- | --- | --- |
| Every path returns the same size | catch-all vhost | filter with `-fs <size>`, or find the real vhost |
| 403 on everything | WAF, or the app needs a `Host` header | try the vhost name, `X-Forwarded-For`, `X-Original-URL` |
| Dir brute finds nothing | wrong extensions, or the app is on a vhost | add `-x php,txt,bak`, then go back to step 2 |
| Upload succeeds but does not execute | extension blacklist, or wrong directory | try `.phtml`, `.phar`, magic bytes; read the file back via LFI |
| Login form rejects everything | lockout, or the user does not exist | check the policy, enumerate users first |
| Shell connects then dies | no tty, or the payload is staged | upgrade with `pty.spawn`, use a stageless payload |
| `searchsploit` finds nothing | version is patched, or the product name is wrong | search the CVE, or read the source for a custom bug |
| Tempted by `sqlmap` | it is prohibited | manual `UNION`, error, boolean, time-based |

## Proof

```shell
id
cat /home/<user>/local.txt
ip a
```

> One screenshot with all three. For `proof.txt` you need root first: [[OSCP/TTP/🔐 Post-exploitation/Index|Post-exploitation]].

## Next

| Have | Go to |
| --- | --- |
| Shell | [[OSCP/TTP/🔐 Post-exploitation/Privilege Escalation/Linux/Playbook\|Linux privesc]] · [[OSCP/TTP/🔐 Post-exploitation/Privilege Escalation/Windows/Playbook\|Windows privesc]] |
| Credentials | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index\|Password Attacks]] |
| Need to upload a tool | [[OSCP/TTP/🧩 Pre-exploitation/File Transfer/Linux\|File Transfer — Linux]] |
| Another host behind this one | [[OSCP/TTP/🔀 Lateral Movement/Index\|Lateral Movement]] |

## Related

- [[OSCP/TTP/🌐 Web Methodology/Checklist|Checklist]] — the tick-list for this playbook
- [[OSCP/TTP/🌐 Web Methodology/Index|Web Index]] — the router for this section
- [[OSCP/TTP/🌐 Web Methodology/Enumeration/Index|Enumeration Index]]
- [[OSCP/TTP/🌐 Web Methodology/Exploitation/Index|Exploitation Index]]
- [[OSCP/TTP/Conventions|Conventions]] — note types and skeletons
- [[OSCP/TTP/Exam Playbook|Exam Playbook]] — first 15 minutes
