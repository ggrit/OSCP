# DNS — 53

## Goal

Records, nameservers, AXFR, internal hostnames. A zone transfer is loot, not a detail.

## Enumeration

### Footprinting

```shell
nmap <ip> -p 53 -sV -sC                   # version, recursion, hostname
nmap <ip> -p 53 --script dns*             # all dns scripts (ls $(locate nmap/scripts) | grep dns)
nmap <ip> -p 53 -sU                       # UDP 53 is the usual transport
```

### Basic queries

```shell
host <hostname>                           # A record (forward lookup)
host -t NS <domain>                       # nameservers of the domain
host -t AXFR <domain> <dns-ip>            # zone transfer attempt
```

### Footprinting with `dig`

```shell
dig any <domain> @<dns-ip>                # all records (may hide some)
dig ns <domain> @<dns-ip>                 # nameservers
dig soa <domain> @<dns-ip>                # admin email, serial, refresh
dig mx <domain> @<dns-ip>                 # mail servers
dig txt <domain> @<dns-ip>                # SPF, DKIM, verification tokens
dig srv _ldap._tcp.dc._msdcs.<domain> @<dns-ip>   # AD domain controllers
```

> `@<dns-ip>` forces the query to a specific server. Without it, `dig` uses the resolver in `/etc/resolv.conf`.

### Zone transfer (AXFR)

```shell
dig axfr <domain> @<dns-ip>
host -t AXFR <domain> <dns-ip>
```

> [!tip]
> Classic is **Zone Transfer**. If it works, you get every hostname in the zone.

### Version disclosure

```shell
dig CH TXT version.bind <dns-ip>          # BIND version → search for CVEs
```

### Brute force with `host`

```shell
# Forward: resolve every name in the list
for name in $(cat list.txt); do host $name.<domain>; done

# Reverse: sweep the /24 and keep only existing hosts
for ip in $(seq 2 254); do host 10.10.10.$ip; done | grep -v "not found"
```

### Automated tools

```shell
dnsrecon -d <domain> -t std               # standard enumeration (NS, SOA, MX, TXT, SRV)
dnsrecon -d <domain> -D list.txt -t brt   # bruteforce with a wordlist
dnsenum <domain>                          # NS, MX, AXFR attempt, subdomains
```

### Local files (after foothold)

```shell
cat /etc/bind/db.<domain>                 # forward zone file
cat /etc/bind/db.<reverse-ip>             # reverse zone file
cat /etc/bind/named.conf.local            # zones and allow-transfer
cat /etc/bind/named.conf.options          # recursion, forwarders
```

## Attacks

Full list with commands: [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/53 DNS/DNS Attacks|DNS Attacks]].

| # | Attack | Dedicated note |
|---|--------|----------------|
| 1 | Zone transfer (AXFR) | — |
| 2 | Subdomain / hostname bruteforce | — |
| 3 | Record enumeration | — |
| 4 | Version disclosure | — |
| 5 | DNS tunneling / exfiltration | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/HTTP Tunneling/DNS Tunneling\|DNS Tunneling]] |
| 6 | AD-specific (adidnsdump, DnsAdmins) | — |

## Dangerous Settings

```shell
allow-query      # which hosts may send requests
allow-recursion  # which hosts may send recursive requests
allow-transfer   # which hosts may receive zone transfers
zone-statistics  # collects statistical data of zones
```

## From Windows

```cmd
nslookup <domain>
nslookup -type=<record-type> <hostname> <dns-ip>
```

## Next

| Finding | Go to |
| --- | --- |
| AXFR / new hostnames | add to `/etc/hosts`, nmap each host, [[Virtual Hosts\|Virtual Hosts]] |
| AD domain | [[OSCP/TTP/🗄️ Active Directory/Enumeration/Index\|AD Enumeration]] |
| Version | `searchsploit <server> <version>` |

## Seen in

- **Twiggy** (PG Linux) — 53/tcp `NLnet Labs NSD`. [[OSCP/Proving Grounds/Untitled/Twiggy|Twiggy]]

  ```shell
  dig axfr <domain> @<ip>
  ```

- **DC01** (Challenge Lab 0 - Secura) — 53/tcp `Simple DNS Plus`, domain `secura.yzx`. [[OSCP/Challange Labs/Challange 0 - Secura/Scans/192.168.114.97 - dc01|DC01 scan]]

  ```shell
  dig axfr secura.yzx @<ip>
  ```

- **Hutch** (PG AD) — 53/tcp `Simple DNS Plus`, domain `hutch.offsec`. [[OSCP/Proving Grounds/Active Directory/Hutch/Port Scan|Port Scan]]

  ```shell
  dig axfr hutch.offsec @<ip>
  ```

- **Internal** (PG Windows) — 53/tcp `Microsoft DNS 6.0.6001` (Server 2008). [[OSCP/Proving Grounds/Windows/Internal/Port Scan|Port Scan]]

  ```shell
  dig axfr <domain> @<ip>
  ```

- **Walla** (PG Linux) — 53/tcp `tcpwrapped`, no usable DNS service. [[OSCP/Proving Grounds/Linux/Walla/Port Scan|Port Scan]]

  ```shell
  nmap <ip> -p 53 -sV -sC
  ```
