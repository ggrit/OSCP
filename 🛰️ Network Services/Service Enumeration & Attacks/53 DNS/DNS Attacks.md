# DNS Attacks

## Overview

| # | Attack | Needs | Result |
|---|--------|-------|--------|
| 1 | Zone transfer (AXFR) | `allow-transfer` open | every hostname in the zone |
| 2 | Subdomain / hostname bruteforce | wordlist | vhosts, staging, internal panels |
| 3 | Record enumeration | nothing | admin email, mail servers, AD DCs |
| 4 | Version disclosure | `version.bind` not hidden | server version → CVEs |
| 5 | DNS tunneling / exfiltration | foothold | data channel |
| 6 | AD-specific | AD-integrated DNS | zone read, SYSTEM on the DC |

## 1. Zone transfer (AXFR)

Misconfigured `allow-transfer` returns the whole zone: internal hostnames, IPs, MX, TXT.

```shell
dig axfr <domain> @<dns-ip>
host -t AXFR <domain> <dns-ip>
```

## 2. Subdomain / hostname bruteforce

When AXFR is closed, enumerate names with a wordlist. Finds vhosts, staging, internal panels.

```shell
dnsenum --dnsserver <dns-ip> --enum -p 0 -s 0 -f <wordlist> <domain>
dnsrecon -d <domain> -D <wordlist> -t brt
```

```shell
for sub in $(cat /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt); do
  dig $sub.<domain> @<dns-ip> | grep -v ';\|SOA' | sed -r '/^\s*$/d' | grep $sub | tee -a <output>
done
```

## 3. Record enumeration

TXT (SPF, DKIM, tokens), SOA (admin email), NS (provider), SRV (AD DCs), ANY.

```shell
dig any <domain> @<dns-ip>
dig soa <domain> @<dns-ip>
dig srv _ldap._tcp.dc._msdcs.<domain> @<dns-ip>
```

## 4. Version disclosure

```shell
dig CH TXT version.bind <dns-ip>
```

## 5. DNS tunneling / exfiltration

Not an attack on the service: a channel to exfiltrate data inside DNS queries. Post-exploitation only.

> Full note: [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/HTTP Tunneling/DNS Tunneling|DNS Tunneling]].

## 6. AD-specific

- `adidnsdump` — read the AD-integrated zone without elevated rights.
- `DnsAdmins` abuse — load a DLL into the DNS service and get SYSTEM on the DC.

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/53 DNS/DNS|DNS]] — main note
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/53 DNS/dig|dig]]
- [[Virtual Hosts|Virtual Hosts]]
