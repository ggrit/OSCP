# SNMP Attacks

## Overview

| # | Attack | Needs | Result |
|---|--------|-------|--------|
| 1 | Default community strings | nothing | full OID tree |
| 2 | Community string bruteforce | wordlist | valid community |
| 3 | OID enumeration | valid community | users, software, processes, creds |
| 4 | Read-write community | `rwcommunity` | config change, sometimes RCE |

## 1. Default community strings

Always try `public` and `private` first.

```shell
snmpwalk -v2c -c public <ip>
snmpwalk -v2c -c private <ip>
```

## 2. Community string bruteforce

```shell
onesixtyone -c /usr/share/seclists/Discovery/SNMP/common-snmp-community-strings.txt <ip>
```

## 3. OID enumeration

```shell
snmpwalk -v2c -c <community> <ip>
snmpwalk -v2c -c <community> -Oa <ip>          # hex → ASCII
braa <community>@<ip>:.1.3.6.*                 # fast individual OIDs
```

Look for: hostname, OS version, running processes, installed software, user accounts, and sometimes passwords in scripts or command lines.

## 4. Read-write community

If the community is read-write (`rwcommunity`), you can change values. In some cases this leads to command execution (e.g. writing to a script path or a scheduled job).

```shell
snmpset -v2c -c <community> <ip> <OID> <type> <value>
```

> Only use this on hosts in scope, and avoid changes that break the service.

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/161,162-UDP SNMP/SNMP|SNMP]] — main note
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/161,162-UDP SNMP/onesixtyone|onesixtyone]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/161,162-UDP SNMP/snmpwalk|snmpwalk]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/161,162-UDP SNMP/braa|braa]]
