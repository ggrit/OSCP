---
aliases: [Windows port scan, Windows recon]
tags: [oscp, recon]
---
# From Windows

Host discovery and port scanning from a Windows host, without nmap. Use this after a Windows foothold (or the AD assumed-breach workstation).

## Host discovery

```cmd
arp -a                                     # hosts already talked to
net view /domain                           # hosts in the domain
net view \\<host> /all                     # shares on a host
nbtstat -A <ip>                            # NetBIOS name of a host
```

```powershell
Resolve-DnsName <host>
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.<domain>
Get-ADComputer -Filter * | Select Name, DNSHostName    # needs RSAT
```

## Port check

```powershell
Test-NetConnection -ComputerName <ip> -Port 445
Test-NetConnection -ComputerName <ip> -Port 445 -InformationLevel Quiet   # True/False only
```

```powershell
# Several ports on one host
445,139,135,5985 | ForEach-Object { "$_ : " + (Test-NetConnection <ip> -Port $_ -InformationLevel Quiet) }
```

```powershell
# Raw TCP connect, faster than Test-NetConnection in a loop
$t = New-Object Net.Sockets.TcpClient
$t.Connect('<ip>', 445)                    # throws if closed
$t.Connected
$t.Close()
```

```powershell
# Sweep a /24 on one port
1..254 | ForEach-Object {
  $c = New-Object Net.Sockets.TcpClient
  if ($c.ConnectAsync("<subnet>.$_", 445).Wait(200)) { "$_" }
  $c.Close()
}
```

## DNS

```cmd
nslookup <host>
nslookup -type=SRV _ldap._tcp.dc._msdcs.<domain>
nslookup <host> <dns-ip>
```

## Notes

- `Test-NetConnection` is slow: one call per port. Use `-InformationLevel Quiet` in loops.
- A full 1–1024 scan from PowerShell is too slow for the exam. Scan the ports you care about, or use nmap from Kali through a tunnel: [[OSCP/TTP/🛰️ Network Services/Host Discovery & Port Scanning/nMap|nMap]].
- `net view` needs 445 reachable; if only 139 is open, the legacy NetBIOS session still works.
- `Get-ADComputer` needs the AD module (RSAT) or a domain-joined host with PowerShell remoting.
- Output of `net` commands is localized: on non-English systems the column headers differ.

## Next

| Finding | Go to |
| --- | --- |
| Open port | [[OSCP/TTP/🛰️ Network Services/Index\|Index]] |
| SMB shares | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/SMB from Windows\|SMB from Windows]] |
| Domain info | [[OSCP/TTP/🗄️ Active Directory/Playbook\|Assumed Breach]] |

LOLBins: [[LOLBins|LOLBins]]
