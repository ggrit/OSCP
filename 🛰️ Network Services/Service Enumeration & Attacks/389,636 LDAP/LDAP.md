# LDAP — 389, 636

## Goal

Users, groups, computers, descriptions, and the base DN. An anonymous bind or a readable directory is loot, not a detail.

> 389 is LDAP in clear, 636 is LDAPS. On a domain controller both are open, and the domain name is usually in the certificate or in the `rootDSE`.

## Enumeration

### Footprinting

```shell
nmap <ip> -p 389,636 -sV -sC
nmap <ip> -p 389 --script ldap-rootdse,ldap-search
nmap <ip> -p 389 --script "ldap* and not brute"
```

> `ldap-rootdse` returns the `rootDSE`: naming contexts, supported controls, and often the domain name. That is the base DN for every query below.

### Anonymous bind

```shell
ldapsearch -x -H ldap://<ip> -s base namingcontexts
```

> `-x` is simple authentication with no credentials. If it answers, the directory allows anonymous reads — enumerate everything before touching a password.

```shell
ldapsearch -x -H ldap://<ip> -b "DC=<domain>,DC=<tld>"
```

> Dumps the whole tree. Long output: redirect it to a file and grep.

### Targeted queries

```shell
ldapsearch -x -H ldap://<ip> -b "DC=<domain>,DC=<tld>" "(objectClass=user)" sAMAccountName description
```

> `description` is where passwords get left. One query, ten seconds.

```shell
ldapsearch -x -H ldap://<ip> -b "DC=<domain>,DC=<tld>" "(objectClass=user)" sAMAccountName userAccountControl
```

> `userAccountControl` flags: `4194304` = pre-auth disabled (AS-REP roastable), `65536` = password not required, `512` = normal account.

```shell
ldapsearch -x -H ldap://<ip> -b "DC=<domain>,DC=<tld>" "(servicePrincipalName=*)" sAMAccountName servicePrincipalName
```

> Accounts with an SPN are Kerberoastable.

```shell
ldapsearch -x -H ldap://<ip> -b "DC=<domain>,DC=<tld>" "(adminCount=1)" sAMAccountName
```

> `adminCount=1` marks accounts that were in a privileged group — often still are, or were and kept the flag.

### With credentials

```shell
ldapsearch -x -H ldap://<ip> -D '<user>@<domain>' -w '<pass>' -b "DC=<domain>,DC=<tld>" "(objectClass=user)" sAMAccountName
```

> `-D` is the bind DN, `-w` the password. Use it when anonymous bind is refused.

```shell
ldapsearch -x -H ldaps://<ip>:636 -D '<user>@<domain>' -w '<pass>' -b "DC=<domain>,DC=<tld>"
```

> LDAPS on 636 when 389 is filtered. A self-signed certificate needs `LDAPTLS_REQCERT=never` in front of the command.

### Automated

```shell
nxc ldap <dc> -u '<user>' -p '<pass>' -d <domain> --users --groups --computers --pass-pol
```

> The fastest full picture when you have credentials. Full command set: [[OSCP/TTP/🗄️ Active Directory/Enumeration/Index|AD Enumeration]].

```shell
ldapdomaindump -u '<domain>\<user>' -p '<pass>' <ip> -o ldapdump/
```

> Writes HTML and JSON files: users, groups, computers, policy. Readable offline.

```shell
windapsearch -d <domain> -u '<user>' -p '<pass>' --dc <ip> -m users
```

> `-m` selects the module: `users`, `groups`, `computers`, `privileged-users`, `da`.

## What to look for

```text
description field        → passwords left by admins
adminCount=1             → was privileged, often still is
servicePrincipalName     → Kerberoastable
userAccountControl       → AS-REP roastable, no password required
memberOf                 → nested groups, the path to Domain Admin
objectClass=computer     → hostnames, OS versions
```

## Attacks

Full list with commands: [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/389,636 LDAP/LDAP Attacks|LDAP Attacks]].

| # | Attack | Dedicated note |
|---|--------|----------------|
| 1 | Anonymous bind | — |
| 2 | Attribute mining (`description`, SPN, `adminCount`) | — |
| 3 | User enumeration | [[OSCP/TTP/🗄️ Active Directory/Enumeration/Index\|AD Enumeration]] |
| 4 | Password spraying | [[OSCP/TTP/🗄️ Active Directory/Credential Access/Password Spraying\|Password Spraying]] |
| 5 | LDAP relay | [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/NTLM Relay\|NTLM Relay]] |
| 6 | ADCS via LDAP | — |

## Dangerous Settings

```text
Anonymous bind allowed       → read the whole directory with no credentials
Null base search             → rootDSE leaks the domain and naming contexts
LDAP signing not required    → relay attacks (see NTLM Relay)
Channel binding off          → LDAPS relay
```

## Next

| Finding | Go to |
| --- | --- |
| Domain name and base DN | [[OSCP/TTP/🗄️ Active Directory/Enumeration/Index\|AD Enumeration]] |
| Users with an SPN | [[OSCP/TTP/🗄️ Active Directory/Credential Access/Kerberoasting\|Kerberoasting]] |
| Pre-auth disabled | [[OSCP/TTP/🗄️ Active Directory/Credential Access/AS-REP Roasting\|AS-REP Roasting]] |
| Credentials in `description` | reuse them, then `nxc smb <range>` |
| LDAP signing off | [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/NTLM Relay\|NTLM Relay]] |

## Related

- [[OSCP/TTP/🗄️ Active Directory/Enumeration/Index|AD Enumeration]] — the full command set with credentials
- [[OSCP/TTP/🛰️ Network Services/Index|Network Services Index]]
- [[OSCP/TTP/🗄️ Active Directory/Index|AD Index]]

## Seen in

- **Vault** (PG AD) — 389/tcp `Microsoft Windows Active Directory LDAP`, domain `vault.offsec`; 636/tcp `tcpwrapped`. [[OSCP/Proving Grounds/Active Directory/Vault/Port Scan|Port Scan]]
- **Hutch** (PG AD) — 389/tcp `ldap`, 636/tcp `ldapssl`, domain `hutch.offsec`. [[OSCP/Proving Grounds/Active Directory/Hutch/Port Scan|Port Scan]]

## References

- https://www.openldap.org/software/man.cgi?query=ldapsearch
- https://book.hacktricks.wiki/en/network-services-pentesting/pentesting-ldap.html
