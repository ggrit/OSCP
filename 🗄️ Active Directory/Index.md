---
aliases: [AD, Active Directory, AD Index]
tags: [oscp, ad, moc]
---
# Index

**Rule:** you already have credentials. Enumerate the domain, pick the path, then attack. Do not scan blindly.

## Exam

1. [[OSCP/TTP/🗄️ Active Directory/Playbook|Playbook]] — the playbook: rules, credential table, steps, blockers
2. [[OSCP/TTP/🗄️ Active Directory/Checklist|Checklist]] — the tick-list: 11 areas, from network recon to DCSync

The AD set is 3 machines (10 + 10 + 20). Every one must be compromised for full points.

## Order of work

```text
1. nxc smb <range>            → who is local admin
2. nxc ldap <dc>              → users, groups, computers, policy
3. bloodhound-python          → shortest path to Domain Admin
4. attack from the path       → Credential Access
5. move laterally             → Lateral Movement
6. DC                         → dump, proof.txt
```

## Enumeration

| Note | Use |
| --- | --- |
| [[OSCP/TTP/🗄️ Active Directory/Enumeration/Index\|Enumeration]] | nxc, Impacket, PowerView, ACL, SPN — start here |
| [[OSCP/TTP/🗄️ Active Directory/Enumeration/Tools/Bloodhound\|Bloodhound]] | graph, queries, Owned |
| [[OSCP/TTP/🗄️ Active Directory/Enumeration/Tools/SharpHound\|SharpHound]] | collector from a Windows host |
| [[OSCP/TTP/🗄️ Active Directory/Enumeration/Tools/Powerview.ps1\|Powerview.ps1]] | PowerShell enumeration |
| [[OSCP/TTP/🗄️ Active Directory/Enumeration/Tools/LDAPSearch.ps1\|LDAPSearch.ps1]] | raw LDAP with .NET |
| [[OSCP/TTP/🗄️ Active Directory/Enumeration/Tools/net.exe\|net.exe]] | built-in, no upload |
| [[OSCP/TTP/🗄️ Active Directory/Enumeration/Tools/PsLoggedOn.exe\|PsLoggedOn.exe]] | who is logged on |
| [[OSCP/TTP/🗄️ Active Directory/Enumeration/Tools/kerbrute\|kerbrute]] | userenum and spray over Kerberos |
| [[OSCP/TTP/🗄️ Active Directory/Enumeration/Tools/LAPSToolkit.ps1\|LAPSToolkit.ps1]] | LAPS enumeration |

## Credential Access

| Note | Attack |
| --- | --- |
| [[OSCP/TTP/🗄️ Active Directory/Credential Access/Kerberoasting\|Kerberoasting]] | TGS for an SPN, crack offline |
| [[OSCP/TTP/🗄️ Active Directory/Credential Access/AS-REP Roasting\|AS-REP Roasting]] | pre-auth disabled, crack offline |
| [[OSCP/TTP/🗄️ Active Directory/Credential Access/Password Spraying\|Password Spraying]] | one password, many users |
| [[OSCP/TTP/🗄️ Active Directory/Credential Access/LSASS\|LSASS]] | dump memory, get hashes |
| [[OSCP/TTP/🗄️ Active Directory/Credential Access/DCSync\|DCSync]] | replicate hashes from the DC |
| [[OSCP/TTP/🗄️ Active Directory/Credential Access/Shadow Copies\|Shadow Copies]] | copy `NTDS.dit` and parse it |
| [[OSCP/TTP/🗄️ Active Directory/Credential Access/LAPS\|LAPS]] | read the local admin password |
| [[OSCP/TTP/🗄️ Active Directory/Credential Access/Notes Theory\|Notes Theory]] | NTLM, Kerberos, LDAP — why it works |

### Tools

| Tool | Use |
| --- | --- |
| [[OSCP/TTP/🗄️ Active Directory/Credential Access/Tools/Mimikatz\|Mimikatz]] | hashes, tickets, DCSync |
| [[OSCP/TTP/🗄️ Active Directory/Credential Access/Tools/Rubeus\|Rubeus]] | Kerberos from Windows |
| [[OSCP/TTP/🗄️ Active Directory/Credential Access/Tools/lsassy\|lsassy]] | remote LSASS dump |
| [[OSCP/TTP/🗄️ Active Directory/Credential Access/Tools/procdump\|procdump]] | local LSASS dump |
| [[OSCP/TTP/🗄️ Active Directory/Credential Access/Tools/pypykatz\|pypykatz]] | parse a dump on Kali |

## Lateral Movement

| Note | Have |
| --- | --- |
| [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/Pass the Hash\|Pass the Hash]] | NTLM hash |
| [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/OverPass the Hash\|OverPass the Hash]] | NTLM hash, need Kerberos |
| [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/Pass The Ticket\|Pass The Ticket]] | TGT or TGS |
| [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/Golden Ticket\|Golden Ticket]] | `krbtgt` hash |
| [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/Silver Ticket\|Silver Ticket]] | service account hash |
| [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/NTLM Relay\|NTLM Relay]] | code execution + SMB signing off |
| [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/WMI\|WMI]] | local admin, port 135 |
| [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/WinRM\|WinRM]] | local admin or Remote Management Users |
| [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/DCOM\|DCOM]] | local admin, port 135 |
| [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/RDP\|RDP]] | password, or hash with Restricted Admin |
| [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/Scheduled Tasks & Services\|Scheduled Tasks & Services]] | local admin, PsExec blocked |
| [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/GPO Abuse\|GPO Abuse]] | write access on a linked GPO |
| [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/RBCD\|RBCD]] | write on a computer object + an account with an SPN |

### Tools

| Tool | Use |
| --- | --- |
| [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/Tools/PsExec\|PsExec]] | service-based execution |
| [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/Tools/ntlmrelayx\|ntlmrelayx]] | relay the authentication |
| [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/Tools/Responder\|Responder]] | SMB server for the trigger |
| [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/Tools/Ligolo-ng\|Ligolo-ng]] | pivot into internal subnets |
| [[OSCP/TTP/🧩 Pre-exploitation/Shells/Windows/Windows Shells\|Windows Shells]] | PowerShell payloads and UTF-16LE base64 for `-enc` |

### Documented elsewhere

These are used constantly in AD but belong to another section. Do not duplicate them here.

| Tool | Note | Use |
| --- | --- | --- |
| Impacket | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/Impacket Tools\|Impacket Tools]] | `psexec`, `wmiexec`, `secretsdump`, `getTGT`, `ticketer` |
| NetExec | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/NetExec\|NetExec]] | `smb`, `ldap`, `winrm`, `wmi` |
| evil-winrm | [[OSCP/TTP/🔐 Post-exploitation/Privilege Escalation/Windows/Tools/evil-winrm\|evil-winrm]] | WinRM shell |
| xfreerdp | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3389 RDP/Tools/xfreerdp\|xfreerdp]] | RDP client, pass-the-hash |
| hashcat | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Tools/Hashcat\|Hashcat]] | crack Kerberoast and AS-REP hashes |

## Related

- [[OSCP/TTP/🛰️ Network Services/Index|Network Services Index]] — standalone machines
- [[OSCP/TTP/Exam Playbook|Exam Playbook]] — first 15 minutes, every service command
- [[OSCP/TTP/🔀 Lateral Movement/Playbook|Pivoting Procedure]]
