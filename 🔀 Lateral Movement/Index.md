---
aliases: [Lateral Movement, Pivoting, Pivot Index]
tags: [oscp, lateral, moc]
---
# Index

**Rule:** pick the pivot from what you have, not from what you know. SSH access, a Linux host without SSH, and HTTP-only egress lead to three different tools.

## Exam

Pivoting is how you reach the internal network after the first foothold. On a standalone set it is usually not needed; on the AD set it is how you reach a DC that only answers internally.

```text
1. What do I have on the pivot host?   SSH? a shell? only HTTP out?
2. What do I need to reach?            one port? many? a whole subnet?
3. Set up the tunnel, then VERIFY it before attacking
```

> Verify the tunnel with a known-open port before you point a scanner at the internal range. A tunnel that silently fails costs more time than no tunnel.

## The playbook

[[OSCP/TTP/🔀 Lateral Movement/Playbook|Playbook]] — choose the technique, order of work, verify the tunnel, reverse shells through a pivot, common mistakes.

[[OSCP/TTP/🔀 Lateral Movement/Checklist|Checklist]] — the same ground as a tick-list: the three questions, pivot enumeration, reachability, tunnel setup per technique, verification, cleanup.

## Choose by situation

| Situation | Use |
| --- | --- |
| **A shell on the pivot, need a subnet or many ports** | **[[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Ligolo-ng\|Ligolo-ng]]** — first choice |
| A shell on the pivot, need one port | Ligolo-ng, or `socat` if it is already on the host |
| SSH access, need one port | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/SSH Tunneling\|SSH Tunneling]] — `ssh -L` |
| SSH access, need many ports | `ssh -D` + [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Proxychains\|Proxychains]] |
| SSH access, need a whole subnet | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/sshuttle\|sshuttle]] |
| SSH access, shell on an internal host | `ssh -J` (ProxyJump) |
| No SSH, Linux host, socat present | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Port Forwarding with Linux\|Port Forwarding with Linux]] — socat |
| No SSH, Windows host | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Port Forwarding with Windows\|Port Forwarding with Windows]] — ssh.exe, Plink, netsh |
| Only HTTP egress | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/HTTP Tunneling/HTTP Tunneling\|HTTP Tunneling]] — Chisel |
| Only DNS egress | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/HTTP Tunneling/DNS Tunneling\|DNS Tunneling]] — dnscat2 |

> **Ligolo-ng first.** Static binary, no `socat` on the target, no `proxychains`, no SSH: `nmap` and `nxc` reach the internal IPs directly. SSH is the only option that beats it when SSH is already open, because it needs no upload at all.

## Techniques

| Note | What it does |
| --- | --- |
| [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/SSH Tunneling\|SSH Tunneling]] | local, remote, dynamic forwarding |
| [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Port Forwarding with Linux\|Port Forwarding with Linux]] | socat, only if already installed |
| [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Port Forwarding with Windows\|Port Forwarding with Windows]] | ssh.exe `-R`, Plink, netsh `portproxy` |
| [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/HTTP Tunneling/HTTP Tunneling\|HTTP Tunneling]] | Chisel over HTTP |
| [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/HTTP Tunneling/DNS Tunneling\|DNS Tunneling]] | dnscat2 over DNS |

## Tools

| Tool | Use |
| --- | --- |
| [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/SSH\|SSH]] | `-L`, `-R`, `-D`, `-J`, config |
| [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Socat\|Socat]] | relay a port without SSH |
| [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Chisel\|Chisel]] | tunnel over HTTP, SOCKS |
| [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Ligolo-ng\|Ligolo-ng]] | full IP tunnel, no proxychains |
| [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Proxychains\|Proxychains]] | force a tool through a SOCKS proxy |
| [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/sshuttle\|sshuttle]] | VPN-like over SSH |
| [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Plink\|Plink]] | SSH client for Windows |
| [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Netsh\|Netsh]] | `portproxy` on Windows |
| [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/SSH\|SSH]] | `-L`, `-R`, `-D`, `-J`, config, `ssh.exe` on Windows |
| [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/dnscat2\|dnscat2]] | DNS tunnel |

## Next

| Have | Go to |
| --- | --- |
| Internal host reachable | [[OSCP/TTP/🛰️ Network Services/Index\|Network Services]] — scan and attack it |
| AD internal network | [[OSCP/TTP/🗄️ Active Directory/Index\|AD Index]] |
| Shell on the pivot host | [[OSCP/TTP/🔐 Post-exploitation/Privilege Escalation/Linux/Playbook\|Linux privesc]] · [[OSCP/TTP/🔐 Post-exploitation/Privilege Escalation/Windows/Playbook\|Windows privesc]] |

## Related

- [[OSCP/TTP/Conventions|Conventions]] — note types and skeletons
- [[OSCP/TTP/Exam Playbook|Exam Playbook]] — first 15 minutes
- [[OSCP/TTP/🛰️ Network Services/Index|Network Services Index]]
