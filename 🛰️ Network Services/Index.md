---
aliases: [Recon, Information Gathering, OSCP Recon]
tags: [oscp, recon, ttp, moc]
---
# Index

**Rule:** open port → service note → next step. Search for an exploit only after that.

## Exam

1. [[Exam Playbook|Exam Playbook]] — first 15 minutes on every box, plus every service command

Standalone: start from Kali, `nmap -p-`.
AD set: you already have creds, use `-Pn`, then [[OSCP/TTP/🗄️ Active Directory/Playbook|Assumed Breach]].

## Host discovery

- [[OSCP/TTP/🛰️ Network Services/Host Discovery & Port Scanning/nMap|nMap]] — includes NSE scripts and `nc` usage
- [[OSCP/TTP/🛰️ Network Services/Host Discovery & Port Scanning/From Windows|From Windows]]

## Port → note → attacks

| Port | Service | Note | Attacks |
| --- | --- | --- | --- |
| 21 | FTP | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/21 FTP/FTP\|FTP]] | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/21 FTP/FTP Attacks\|FTP Attacks]] |
| 22 | SSH | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/22 SSH/SSH\|SSH]] | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/22 SSH/SSH Attacks\|SSH Attacks]] |
| 25, 465, 587 | SMTP | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/25,465,587 SMTP/SMTP\|SMTP]] | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/25,465,587 SMTP/SMTP Attacks\|SMTP Attacks]] |
| 53 | DNS | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/53 DNS/DNS\|DNS]] | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/53 DNS/DNS Attacks\|DNS Attacks]] |
| 80, 443 | HTTP(S) | [[OSCP/TTP/🌐 Web Methodology/Enumeration/Index\|Web Enumeration]] | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Index\|Web Procedure]] |
| 110, 995 | POP3 | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/110,995 POP3/POP3\|POP3]] | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/110,995 POP3/POP3 Attacks\|POP3 Attacks]] |
| 111, 2049 | NFS | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/111,2049 NFS/NFS\|NFS]] | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/111,2049 NFS/NFS Attacks\|NFS Attacks]] |
| 135 | RPC / WMI | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/135 WMI/WMI\|WMI]] | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/135 WMI/WMI Attacks\|WMI Attacks]] |
| 139, 445 | SMB | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/SMB\|SMB]] | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Attacks/SMB Attacks\|SMB Attacks]] |
| 143, 993 | IMAP | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/143,993 IMAP/IMAP\|IMAP]] | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/143,993 IMAP/IMAP Attacks\|IMAP Attacks]] |
| 161/udp, 162 | SNMP | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/161,162-UDP SNMP/SNMP\|SNMP]] | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/161,162-UDP SNMP/SNMP Attacks\|SNMP Attacks]] |
| 512–514 | r-services | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/512,513,514 R-Services/R-Services\|R-Services]] | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/512,513,514 R-Services/R-Services Attacks\|R-Services Attacks]] |
| 623/udp | IPMI | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/623-UDP IPMI/IPMI\|IPMI]] | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/623-UDP IPMI/IPMI Attacks\|IPMI Attacks]] |
| 873 | Rsync | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/873 Rsync/Rsync\|Rsync]] | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/873 Rsync/Rsync Attacks\|Rsync Attacks]] |
| 1433 | MSSQL | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/1433 MSSQL/MSSQL\|MSSQL]] | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/1433 MSSQL/MSSQL Attacks\|MSSQL Attacks]] |
| 1521 | Oracle TNS | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/1521 Oracle TNS/Oracle TNS\|Oracle TNS]] | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/1521 Oracle TNS/Oracle TNS Attacks\|Oracle TNS Attacks]] |
| 3306 | MySQL | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3306 MySQL/MySQL\|MySQL]] | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3306 MySQL/MySQL Attacks\|MySQL Attacks]] |
| 3389 | RDP | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3389 RDP/RDP\|RDP]] | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3389 RDP/RDP Attacks\|RDP Attacks]] |
| 389, 636 | LDAP | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/389,636 LDAP/LDAP\|LDAP]] | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/389,636 LDAP/LDAP Attacks\|LDAP Attacks]] |
| 5432 | PostgreSQL | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/5432 PostgreSQL/PostgreSQL\|PostgreSQL]] | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/5432 PostgreSQL/PostgreSQL Attacks\|PostgreSQL Attacks]] |
| 5985, 5986 | WinRM | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/5985,5986 WinRM/WinRM\|WinRM]] | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/5985,5986 WinRM/WinRM Attacks\|WinRM Attacks]] |
| 6379 | Redis | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/6379 Redis/Redis\|Redis]] | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/6379 Redis/Redis Attacks\|Redis Attacks]] |

## Web

After 80/443:

1. [[OSCP/TTP/🌐 Web Methodology/Enumeration/Fingerprinting|Fingerprinting]]
2. [[Virtual Hosts|Virtual Hosts]]
3. [[Directory & Files|Directory & Files]]
4. [[CMS WordPress|CMS WordPress]]
5. [[OSCP/TTP/🌐 Web Methodology/Enumeration/Git|Git]] (if `.git` or a repo)
6. Then attacks: [[OSCP/TTP/🌐 Web Methodology/Exploitation/Index|Web Procedure]]

## AD

[[OSCP/TTP/🗄️ Active Directory/Index|AD Index]] → [[OSCP/TTP/🗄️ Active Directory/Playbook|Assumed Breach]] → [[OSCP/TTP/🗄️ Active Directory/Enumeration/Index|AD Enumeration]]

## TTP note template

Every service note should have: **Goal** · **Enumeration** · **Attacks** · **Dangerous Settings** · **Next** · **Seen in**.
