---
aliases: [Web Checklist, Web Enumeration Checklist, Web Methodology Checklist]
tags: [oscp, web, checklist, enumeration]
---
# Web Enumeration Checklist

> One page, to run on every HTTP port. Tick each box, note the finding, move on. Exploitation is in [[OSCP/TTP/🌐 Web Methodology/Playbook|Playbook]].

## How to use

```text
1. Fingerprint before you fuzz — a version string beats a guessed payload
2. Tick the box only when you have read the output
3. One signal is enough: stop enumerating, go exploit
4. Time-box: 20–30 minutes for the whole page
```

> The most common waste of time on a web target is a long directory brute against the wrong vhost. Steps 1 and 2 come before step 3 for that reason.

## 0. The 60-second check

```shell
curl -I http://<ip>
curl -s http://<ip> | head -50
```

| Output | Meaning | Go to |
| --- | --- | --- |
| `Server: Apache/2.4.x` | version in the banner | §4 |
| `X-Powered-By: PHP/8.x` | PHP stack | §3 |
| `PHPSESSID` / `JSESSIONID` / `ASP.NET_SessionId` | PHP / Java / ASP.NET | §1 |
| `wp-content` in the HTML | WordPress | §4 |
| `Location:` to a hostname | vhosts exist | §2 |
| Login form | credentials to attack | §5 |

## 1. Fingerprint

```shell
curl -s -I http://<ip> | grep -iE 'server|x-powered-by|set-cookie|x-aspnet|x-generator'
whatweb -a 3 http://<ip>
```

- [ ] Server and version recorded
- [ ] Language and framework recorded
- [ ] Cookie name noted — it names the stack
- [ ] `robots.txt` and `sitemap.xml` read
- [ ] HTML source and JS files read — comments, API paths, credentials
- [ ] TLS certificate checked for internal hostnames (CN / SAN)

```shell
openssl s_client -connect <ip>:443 -servername <host> </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

- [ ] Any hostname in the certificate added to the vhost candidate list

> Full note: [[OSCP/TTP/🌐 Web Methodology/Enumeration/Fingerprinting|Fingerprinting]].

## 2. Virtual hosts

```shell
curl -s http://<ip> | wc -c
curl -s -H "Host: doesnotexist.<domain>" http://<ip> | wc -c
```

- [ ] The two sizes compared — equal means that size is your filter
- [ ] A redirect to a hostname followed
- [ ] Vhost fuzzing run when the sizes differ
- [ ] Every vhost found added to `/etc/hosts` **immediately**
- [ ] Fingerprinting **restarted** on each new vhost — it is a different app

> A vhost is a different application, not a different page. Restart from step 1 on every name you find.

> Full note: [[OSCP/TTP/🌐 Web Methodology/Enumeration/Virtual Hosts|Virtual Hosts]].

## 3. Directories and files

Manual first — it costs seconds:

```shell
curl -s http://<ip>/robots.txt
curl -s http://<ip>/sitemap.xml
curl -s http://<ip>/.git/HEAD
curl -s -I http://<ip>/server-status
```

- [ ] `robots.txt`, `sitemap.xml`, `.git/HEAD`, `favicon.ico` requested
- [ ] Directory brute run with extensions (`php,txt,html,bak,old,zip`)
- [ ] A small wordlist first (`common.txt`), a bigger one only if nothing turns up
- [ ] Backup and config files requested by hand
- [ ] Any 200 on a backup or config **read**, not just noted

```text
/.env  /.env.bak  /config.php  /config.php.bak  /wp-config.php
/web.config  /appsettings.json  /application.properties
/backup.zip  /backup.sql  /db.sql  /dump.sql  /Thumbs.db
```

- [ ] Credentials found in a config reused on SSH, SMB, the database — before looking for an exploit

> Full note: [[OSCP/TTP/🌐 Web Methodology/Enumeration/Directory & Files|Directory & Files]].

## 4. CMS and version

```shell
curl -s http://<ip>/ | grep -i generator
curl -s http://<ip>/readme.html | head
curl -s http://<ip>/wp-json/wp/v2/users
```

- [ ] CMS and exact version identified
- [ ] Users enumerated — for the password attacks
- [ ] Plugins and themes listed with versions
- [ ] `searchsploit <product> <version>` run against the exact version
- [ ] A version range in the exploit title checked against the CVE, not trusted

> Full notes: [[OSCP/TTP/🌐 Web Methodology/Enumeration/CMS WordPress|CMS WordPress]] · [[OSCP/TTP/🌐 Web Methodology/Enumeration/Find Exploit|Find Exploit]].

## 5. Pick the technique

Open the note, do not work from memory. The commands live there.

| Signal | Technique | Note |
| --- | --- | --- |
| Login form, cookie, JWT | Authentication & Access Control | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Authentication & Access Control\|Authentication]] |
| Upload form, media library | File Upload | [[OSCP/TTP/🌐 Web Methodology/Exploitation/File Upload\|File Upload]] |
| `?page=`, `?file=`, `?include=` | File Inclusion | [[OSCP/TTP/🌐 Web Methodology/Exploitation/File Inclusion\|File Inclusion]] |
| `../` in a path parameter | Directory Traversal | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Directory Traversal\|Directory Traversal]] |
| `ping`, `host`, `ip` parameter | Command Injection | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Command Injection\|Command Injection]] |
| `id=`, `user=`, `search=` | SQL Injection | [[OSCP/TTP/🌐 Web Methodology/Exploitation/SQL Injection/SQL Injection\|SQL Injection]] |
| `url=`, `image=`, `webhook=` | SSRF | [[OSCP/TTP/🌐 Web Methodology/Exploitation/SSRF\|SSRF]] |
| XML body, SOAP, `.docx` upload | XXE | [[OSCP/TTP/🌐 Web Methodology/Exploitation/XXE\|XXE]] |
| Input rendered in a template | SSTI | [[OSCP/TTP/🌐 Web Methodology/Exploitation/SSTI\|SSTI]] |
| `O:8:`, `rO0AB`, `__type` | Deserialization | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Deserialization\|Deserialization]] |
| 403 on a path | HTTP Verb Tampering | [[OSCP/TTP/🌐 Web Methodology/Exploitation/HTTP Verb Tampering\|HTTP Verb Tampering]] |
| `/api/`, JSON body | APIs | [[OSCP/TTP/🌐 Web Methodology/Exploitation/APIs\|APIs]] |
| Version banner, public PoC | Web Exploits | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Web Exploits\|Web Exploits]] |

- [ ] Technique chosen from the signal, not from habit
- [ ] The note for that technique open
- [ ] One parameter tried against several attacks before discarding it (`?file=` can be LFI, traversal or SSRF)
- [ ] Blind case tested with a delay or an out-of-band request, not assumed negative

> **`sqlmap` is prohibited** on the OSCP+ exam. Everything manual, or your own script.

## 6. Shell and proof

```shell
nc -lvnp 443
```

- [ ] Listener running before the payload is triggered
- [ ] TTY upgraded: `python3 -c 'import pty; pty.spawn("/bin/bash")'`
- [ ] `id` confirms the user
- [ ] `local.txt` read from its original location
- [ ] Screenshot with the file content **and** the target IP

> A webshell is **not** proof. The screenshot needs an interactive shell.

## Findings summary

| Found | Next |
| --- | --- |
| Version banner | `searchsploit`, then [[OSCP/TTP/🌐 Web Methodology/Exploitation/Web Exploits\|Web Exploits]] |
| New vhost | `/etc/hosts`, restart from §1 |
| Backup or config file | read it, reuse the credentials |
| Login form | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index\|Password Attacks]] |
| Upload form | [[OSCP/TTP/🌐 Web Methodology/Exploitation/File Upload\|File Upload]] |
| Parameter with a path | [[OSCP/TTP/🌐 Web Methodology/Exploitation/File Inclusion\|File Inclusion]] · [[OSCP/TTP/🌐 Web Methodology/Exploitation/Directory Traversal\|Directory Traversal]] |
| SQL error | [[OSCP/TTP/🌐 Web Methodology/Exploitation/SQL Injection/SQL Injection\|SQL Injection]] |
| Command output in the response | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Command Injection\|Command Injection]] |
| Shell | [[OSCP/TTP/🔐 Post-exploitation/Index\|Post-exploitation]] |
| Nothing found | re-read the source and the JS, then §2 again |

## Next

| Situation | Go to |
| --- | --- |
| Found something | [[OSCP/TTP/🌐 Web Methodology/Playbook\|Playbook]] |
| Need the commands | [[OSCP/TTP/🌐 Web Methodology/Enumeration/Index\|Enumeration]] · [[OSCP/TTP/🌐 Web Methodology/Exploitation/Index\|Exploitation]] |
| Shell obtained | [[OSCP/TTP/🔐 Post-exploitation/Index\|Post-exploitation]] |
| Another host behind this one | [[OSCP/TTP/🔀 Lateral Movement/Index\|Lateral Movement]] |

## Related

- [[OSCP/TTP/🌐 Web Methodology/Playbook|Playbook]] — the procedure
- [[OSCP/TTP/🌐 Web Methodology/Index|Index]] — the router
- [[OSCP/TTP/🌐 Web Methodology/Enumeration/Index|Enumeration]]
- [[OSCP/TTP/🌐 Web Methodology/Exploitation/Index|Exploitation]]
- [[OSCP/TTP/Conventions|Conventions]]

## Seen in

- **WEB02** (Challenge Lab 2 - Relia) — vhost `web02.relia.com` found inside `umbraco.pdf` on an anonymous FTP share, together with credentials; the vhost exposed Umbraco 7 on port 14080. [[OSCP/Challange Labs/Challange 2 - Relia/Penetration Test/External/192.168.X.247 WEB02/Recon/Initial Access|WEB02 Initial Access]]
- **DEMO** (Challenge Lab 2 - Relia) — service on `127.0.0.1:8000` reached with `ssh -L`, then `nmap localhost` and `gobuster` against `127.0.0.1:8000`. [[OSCP/Challange Labs/Challange 2 - Relia/Penetration Test/External/192.168.X.246 DEMO/Exploit/Local Port Forwarding|Local Port Forwarding]]
