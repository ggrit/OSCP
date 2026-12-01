---
aliases: [nmap, nMap, Port Scanning]
tags: [oscp, recon, nmap]
---
# nMap

Port scanner. The goal is a complete list of open ports, then a service scan on those ports only.

## Host Discovery

```shell
nmap -sn <ip>/24 -oA recon/ping          # ping sweep, no port scan
nmap -sn -PS22,80,443 <ip>/24            # TCP SYN ping when ICMP is filtered
```

> On the exam, a host that does not answer ping is still in scope: use `-Pn`.

## TCP

```shell
# Full TCP
sudo nmap -sS -p- -n -T4 -vvv -oA recon/name-tcp <ip>
sudo nmap -Pn -sS -p- -n -T4 -vvv -oA recon/name-tcp <ip>   # no ping (Windows/AD, host down)

# Extract open ports from the previous scan
ports=$(awk '/^[[:digit:]]/ && /open/{split($1,a,"/"); print a[1]}' recon/tcp.nmap | paste -sd,)
echo "$ports"

# Version + default scripts on open ports only
sudo nmap -sS -Pn -sC -sV -n -p "$ports" -oA recon/name-svc <ip>
```

> FQDN in the output → add it to `/etc/hosts`.

## UDP

*Usually SNMP.*

```shell
sudo nmap -sU -n -p 53,69,123,137,161,162 --open -oA recon/udp <ip>
sudo nmap -sU -n --top-ports 50 --open -oA recon/udp50 <ip>
```

> UDP is slow: no `--min-rate`, and `open|filtered` is not open. Confirm with the service tool.

| UDP | Service | Next |
| --- | --- | --- |
| 161, 162 | SNMP | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/161,162-UDP SNMP/SNMP\|SNMP]] — try `public` / `private` |
| 69 | TFTP | `tftp <ip>` → get files |
| 53 | DNS | queries only; **AXFR is TCP 53** → [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/53 DNS/DNS\|DNS]] |
| 137 | NetBIOS | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/SMB\|SMB]] |

## Scripts (NSE)

```shell
locate nmap/scripts | grep smb           # find scripts by service
nmap <ip> -p <port> --script <script>    # run one script
nmap <ip> -p <port> --script <service>*  # run every script for a service
nmap <ip> -p <port> --script-help <script>   # what a script does
```

```shell
cd /usr/share/nmap/scripts
cat script.db | grep '"<category"'       # list scripts by category
# categories: default, safe, vuln, external, discovery, auth, version, brute, exploit
nmap <ip> -sV --script <category>        # run a whole category
nmap <ip> -sV --script <path/to/script.nse>   # run a script by absolute path
```

## Banner Grabbing

```shell
nc -nv <ip> <port>
curl -I http://<ip>
```

## Tips

- `-T4` is fine on the exam; `-T5` drops packets.
- `-oA` saves `.nmap`, `.xml` and `.gnmap`: keep them, they are your evidence.
- Scan all ports first, then `-sC -sV` only on the open ones: much faster.
- `-sS` needs root; without it nmap falls back to `-sT`.
- `--reason` shows why a port is reported open.

## Next

| Finding | Go to |
| --- | --- |
| Open port | [[OSCP/TTP/🛰️ Network Services/Index\|Index]] |
| Looks like a DC (88/389/445/636) | [[OSCP/TTP/🗄️ Active Directory/Playbook\|Assumed Breach]] |
| FQDN / hostname | `/etc/hosts`, then [[Virtual Hosts\|Virtual Hosts]] |
