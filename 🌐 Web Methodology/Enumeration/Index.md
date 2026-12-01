---
aliases: [Web Enumeration, 80, 443, HTTP]
tags: [oscp, recon, web, moc]
---
# Index

**Rule:** open port → fingerprint → vhost → directories → CMS → exploit. Never search for an exploit before you know the stack.

## When

Port 80, 443, 8080, 8443, 8000, 3000… or HTTP on a non-standard port (`-sV` will say so).

## Order

1. [[OSCP/TTP/🌐 Web Methodology/Enumeration/Fingerprinting|Fingerprinting]] — server, stack, headers
2. [[Virtual Hosts|Virtual Hosts]] — often *is* the foothold
3. `robots.txt` `sitemap.xml` HTML source comments
4. [[Directory & Files|Directory & Files]]
5. CMS? [[CMS WordPress|WordPress]]
6. `.git`? [[OSCP/TTP/🌐 Web Methodology/Enumeration/Git|Git]]
7. IIS / WebDAV? [[IIS|IIS]]
8. Version banner? [[OSCP/TTP/🌐 Web Methodology/Enumeration/Find Exploit|Find Exploit]]
9. Attack: [[OSCP/TTP/🌐 Web Methodology/Exploitation/Index|Web Procedure]]

## Notes

| Note | Use |
| --- | --- |
| [[OSCP/TTP/🌐 Web Methodology/Enumeration/Fingerprinting\|Fingerprinting]] | server, language, CMS, headers, TLS cert |
| [[Virtual Hosts\|Virtual Hosts]] | `Host:` header fuzzing, vhost discovery |
| [[Directory & Files\|Directory & Files]] | dir brute, backups, config files |
| [[CMS WordPress\|CMS WordPress]] | WordPress enumeration and attacks |
| [[OSCP/TTP/🌐 Web Methodology/Enumeration/Git\|Git]] | exposed `.git`, history, secrets |
| [[IIS\|IIS]] | IIS fingerprint, WebDAV, `web.config` |
| [[OSCP/TTP/🌐 Web Methodology/Enumeration/Find Exploit\|Find Exploit]] | `searchsploit`, NSE, Metasploit, version matching |

## Tools

| Tool | Use |
| --- | --- |
| [[gobuster\|gobuster]] | dir and vhost brute |
| [[ffuf\|ffuf]] | dir, vhost, parameter fuzzing |
| [[feroxbuster\|feroxbuster]] | recursive dir brute |
| [[dirsearch\|dirsearch]] | dir brute with extensions |
| [[OSCP/TTP/🌐 Web Methodology/Enumeration/Tools/wpscan\|wpscan]] | WordPress |
| [[git-dumper\|git-dumper]] | dump an exposed `.git` |
| [[Cadaver\|cadaver]] | WebDAV client |
| [[davtest\|davtest]] | WebDAV methods and executable extensions |
| [[OSCP/TTP/🌐 Web Methodology/Enumeration/Tools/curl\|curl]] | headers, methods, upload, API |
| [[whatweb\|whatweb]] | server and CMS fingerprint |
| [[OSCP/TTP/🌐 Web Methodology/Enumeration/Tools/nikto\|nikto]] | known issues, dangerous files, version hints |
| [[OSCP/TTP/🌐 Web Methodology/Enumeration/Tools/httpx\|httpx]] | probe many hosts, live web services, tech detect |
| [[OSCP/TTP/🌐 Web Methodology/Enumeration/Tools/arjun\|arjun]] | hidden GET/POST/JSON parameters |
| [[OSCP/TTP/🌐 Web Methodology/Enumeration/Tools/wafw00f\|wafw00f]] | detect a WAF in front of the app |
| [[OSCP/TTP/🌐 Web Methodology/Enumeration/Tools/cmseek\|cmseek]] | CMS detection and version |
| [[OSCP/TTP/🌐 Web Methodology/Enumeration/Tools/EyeWitness\|EyeWitness]] | screenshots of many web services |

## Next

| Finding | Go to |
| --- | --- |
| Login form | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index\|Password Attacks]] |
| Upload | [[OSCP/TTP/🌐 Web Methodology/Exploitation/File Upload\|File Upload]] |
| `page=` / `file=` | [[OSCP/TTP/🌐 Web Methodology/Exploitation/File Inclusion\|File Inclusion]] |
| SQL error / parameter | [[OSCP/TTP/🌐 Web Methodology/Exploitation/SQL Injection/SQL Injection\|SQL Injection]] |
| Command output in response | [[Command Injection\|Command Injection]] |
| Reflected input | [[Cross-Site Scripting\|Cross-Site Scripting]] |
| API / JSON | [[APIs\|APIs]] |
| Version banner | [[OSCP/TTP/🌐 Web Methodology/Enumeration/Find Exploit\|Find Exploit]] |
