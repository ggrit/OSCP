# SNMP — 161, 162 UDP

## Goal

Hostname, users, processes, software. Useful OIDs beat a port scan.

## Enumeration

### Footprinting

```shell
sudo nmap -sU --open -p 161 <ip>/<CIDR> -oG open-snmp.txt   # find hosts with SNMP
nmap <ip> -p 161,162 -sU -sC -sV                            # version, community, sysDescr
nmap <ip> -p 161,162 -sU --script snmp*                     # all snmp scripts
```

### Community string bruteforce

```shell
onesixtyone -c /usr/share/seclists/Discovery/SNMP/common-snmp-community-strings.txt <ip>
```

> Always try `public` and `private` first.

### OID enumeration

```shell
snmpwalk -v2c -c <community> <ip>                 # whole tree
snmpwalk -v2c -c <community> <ip> <OID>           # single subtree
snmpwalk -v2c -c <community> -Oa <ip>             # hex → ASCII
braa <community>@<ip>:.1.3.6.*                    # fast individual OIDs
```

### Local configuration (after foothold)

```shell
cat /etc/snmp/snmpd.conf | grep -v "#" | sed -r '/^\s*$/d'
```

## Useful OIDs

| OID | What |
| --- | --- |
| `1.3.6.1.2.1.1.1.0` | sysDescr (OS version) |
| `1.3.6.1.2.1.1.5.0` | sysName (hostname) |
| `1.3.6.1.2.1.2.2.1.2` | interfaces |
| `1.3.6.1.2.1.25.4.2.1.2` | running processes |
| `1.3.6.1.2.1.25.6.3.1.2` | installed software |
| `1.3.6.1.4.1.77.1.2.25` | Windows users (if exposed) |

## Attacks

Full list with commands: [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/161,162-UDP SNMP/SNMP Attacks|SNMP Attacks]].

| # | Attack | Dedicated note |
|---|--------|----------------|
| 1 | Default community strings | — |
| 2 | Community string bruteforce | — |
| 3 | OID enumeration → users, software, creds | — |
| 4 | Read-write community → config change | — |

## Dangerous Settings

```shell
rwuser noauth                                  # full OID tree without authentication
rwcommunity <community> <IPv4 address>         # full OID tree from any host
rwcommunity6 <community> <IPv6 address>        # same, IPv6
```

## Next

| Finding | Go to |
| --- | --- |
| Users | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index\|Password Attacks]] |
| Software / version | `searchsploit <software> <version>` |
| Password strings in OIDs | try them on SSH, SMB, web |

## Seen in

- **ClamAV** (PG Linux) — 161/udp `snmp` open, community `public`, `snmp-netstat` and `snmp-processes` exposed. [[OSCP/Proving Grounds/Linux/ClamAV/SNMP|SNMP]]

  ```shell
  nmap <ip> -sU -p 161 -sC -sV
  onesixtyone -c <wordlist> <ip>
  ```

- **Nibbles** (PG Linux) — 161/udp `open|filtered`, not confirmed. [[OSCP/Proving Grounds/Linux/Nibbles/Port Scan|Port Scan]]

  ```shell
  nmap <ip> -sU -p 161 -sV
  ```

- **Bratarina** (PG Linux) — 161/udp `open|filtered`, not confirmed. [[OSCP/Proving Grounds/Linux/Bratarina/Port Scanning|Port Scanning]]

  ```shell
  nmap <ip> -sU -p 161 -sV
  ```

- **AuthBy** (PG Windows) — 161/udp and 162/udp `open|filtered`, not confirmed. [[OSCP/Proving Grounds/Windows/AuthBy/Port Scan|Port Scan]]

  ```shell
  nmap <ip> -sU -p 161,162 -sV
  ```

## Tool

[[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/161,162-UDP SNMP/onesixtyone|onesixtyone]] · [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/161,162-UDP SNMP/snmpwalk|snmpwalk]] · [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/161,162-UDP SNMP/braa|braa]]
