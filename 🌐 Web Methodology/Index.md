---
aliases: [Web, Web Methodology, Web Index]
tags: [oscp, web, moc]
---
# Index

**Rule:** enumerate before you attack. A version banner, a vhost or a config file is worth more than a payload you guessed.

## Exam

Web is the usual entry point on a standalone machine. The order that pays:

```text
1. curl -I, HTML source, robots.txt, sitemap.xml
2. vhosts — often the real app is on a name, not on the IP
3. directory brute with extensions
4. CMS or app version → searchsploit
5. only then: a technique from the exploitation list
```

> Do not open Burp before you know the stack. Fingerprinting first.

## The two halves

| Half | Note | What it answers |
| --- | --- | --- |
| Enumeration | [[OSCP/TTP/🌐 Web Methodology/Enumeration/Index\|Enumeration]] | what is running, where, which version |
| Exploitation | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Index\|Exploitation]] | which technique, given a signal |

> Enumeration ends when you have a **signal**: a login form, an upload, a parameter, a version. Exploitation starts from that signal.

## Flow

```text
port 80/443
   ↓
Fingerprinting        server, language, CMS, headers
   ↓
Virtual Hosts         a name that serves a different app
   ↓
Directory & Files     backups, configs, .git, admin panels
   ↓
CMS WordPress / IIS   version → known issues
   ↓
Find Exploit          searchsploit, NSE, public PoC
   ↓
Exploitation/Index    pick the technique from the signal
   ↓
shell → Post-exploitation
```

## Enumeration notes

| Note | Use |
| --- | --- |
| [[OSCP/TTP/🌐 Web Methodology/Enumeration/Fingerprinting\|Fingerprinting]] | server, language, CMS, headers, TLS cert |
| [[OSCP/TTP/🌐 Web Methodology/Enumeration/Virtual Hosts\|Virtual Hosts]] | `Host:` fuzzing, vhost discovery |
| [[OSCP/TTP/🌐 Web Methodology/Enumeration/Directory & Files\|Directory & Files]] | dir brute, backups, config files |
| [[OSCP/TTP/🌐 Web Methodology/Enumeration/CMS WordPress\|CMS WordPress]] | WordPress enumeration and attacks |
| [[OSCP/TTP/🌐 Web Methodology/Enumeration/Git\|Git]] | exposed `.git`, history, secrets |
| [[OSCP/TTP/🌐 Web Methodology/Enumeration/IIS\|IIS]] | IIS fingerprint, WebDAV, `web.config` |
| [[OSCP/TTP/🌐 Web Methodology/Enumeration/Find Exploit\|Find Exploit]] | `searchsploit`, NSE, version matching |

## Exploitation notes

| Signal | Technique |
| --- | --- |
| Login form, cookie, JWT | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Authentication & Access Control\|Authentication & Access Control]] |
| Upload form, media library | [[OSCP/TTP/🌐 Web Methodology/Exploitation/File Upload\|File Upload]] |
| `?page=`, `?file=`, `?include=` | [[OSCP/TTP/🌐 Web Methodology/Exploitation/File Inclusion\|File Inclusion]] |
| `../` in a path | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Directory Traversal\|Directory Traversal]] |
| `ping`, `host`, `ip` parameter | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Command Injection\|Command Injection]] |
| `id=`, `user=`, `search=` | [[OSCP/TTP/🌐 Web Methodology/Exploitation/SQL Injection/SQL Injection\|SQL Injection]] |
| `url=`, `image=`, `webhook=` | [[OSCP/TTP/🌐 Web Methodology/Exploitation/SSRF\|SSRF]] |
| XML body, SOAP | [[OSCP/TTP/🌐 Web Methodology/Exploitation/XXE\|XXE]] |
| Input rendered in a template | [[OSCP/TTP/🌐 Web Methodology/Exploitation/SSTI\|SSTI]] |
| `O:8:`, `rO0AB`, `__type` | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Deserialization\|Deserialization]] |
| 403 on a path | [[OSCP/TTP/🌐 Web Methodology/Exploitation/HTTP Verb Tampering\|HTTP Verb Tampering]] |
| `redirect=`, `next=`, `return=` | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Open Redirect\|Open Redirect]] |
| `/api/`, JSON body | [[OSCP/TTP/🌐 Web Methodology/Exploitation/APIs\|APIs]] |
| Input echoed back | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Cross-Site Scripting\|Cross-Site Scripting]] |
| Version banner, public PoC | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Web Exploits\|Web Exploits]] |

> The full decision table, with the blind-test and bypass notes, is in [[OSCP/TTP/🌐 Web Methodology/Exploitation/Index|Exploitation Index]].

## After a foothold

| Have | Go to |
| --- | --- |
| Shell | [[OSCP/TTP/🔐 Post-exploitation/Privilege Escalation/Linux/Playbook\|Linux privesc]] · [[OSCP/TTP/🔐 Post-exploitation/Privilege Escalation/Windows/Playbook\|Windows privesc]] |
| Credentials | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index\|Password Attacks]] |
| Need to upload a tool | [[OSCP/TTP/🧩 Pre-exploitation/File Transfer/Linux\|File Transfer — Linux]] |

## Related

- [[OSCP/TTP/🌐 Web Methodology/Playbook|Playbook]] — the procedure
- [[OSCP/TTP/🌐 Web Methodology/Checklist|Checklist]] — the tick-list
- [[OSCP/TTP/🛰️ Network Services/Index|Network Services Index]] — port → service
- [[OSCP/TTP/Conventions|Conventions]] — note types and skeletons
- [[OSCP/TTP/Exam Playbook|Exam Playbook]] — first 15 minutes
