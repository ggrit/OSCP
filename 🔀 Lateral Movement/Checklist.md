---
aliases: [Lateral Movement Checklist, Pivoting Checklist, Pivot Checklist]
tags: [oscp, lateral, checklist, enumeration]
---
# Pivoting Checklist

> One page, to run every time you need to reach something you cannot reach directly. Tick each box, note the finding, move on. Exploitation is in [[OSCP/TTP/🔀 Lateral Movement/Playbook|Playbook]].

## How to use

```text
1. Answer the three questions before touching a tool
2. Tick the box only when you have read the output
3. Verify the tunnel BEFORE you attack through it
4. Time-box: 15 minutes to get a working tunnel, or change technique
```

> The most common failure is not the wrong tool: it is attacking through a tunnel that was never verified. A tunnel that silently fails costs more time than no tunnel.

## 0. The three questions

```text
1. What do I have on the pivot?     SSH? a shell? only HTTP out? only DNS out?
2. What do I need to reach?         one port? many ports? a whole subnet?
3. Can the pivot reach it at all?   test from the pivot, not from Kali
```

| Answer | Technique |
| --- | --- |
| **A shell on the pivot, need a subnet or many ports** | **Ligolo-ng** — first choice |
| A shell on the pivot, need one port | Ligolo-ng, or `socat` if present |
| SSH + one port | `ssh -L` |
| SSH + many ports | `ssh -D` + proxychains |
| SSH + a whole subnet | `sshuttle` |
| SSH + a shell on the internal host | `ssh -J` |
| No SSH, Linux, socat present | `socat` |
| No SSH, Windows, ssh.exe present | `ssh.exe -R <port>` — remote dynamic, no upload |
| No SSH, Windows, no ssh.exe | Plink `-R`, or `netsh portproxy` (admin) |
| Only HTTP egress | Chisel |
| Only DNS egress | dnscat2 |

> **Ligolo-ng first.** Static binary, no `socat` on the target, no `proxychains`, no SSH. SSH wins only when it is already open, because it needs no upload.

> `socat` is on Kali by default but **not** on every target: `which socat` on the pivot before planning around it.

## 1. Enumerate the pivot host

```shell
ip addr
ip route
ss -ntplu
```

- [ ] Every interface and its subnet — the internal one is the target
- [ ] The route to the internal subnet — is there a gateway, or is it directly attached?
- [ ] Services listening on `127.0.0.1` — those are reachable only from the host
- [ ] A second NIC you did not expect → that is the pivot

```shell
cat /etc/hosts
cat /etc/resolv.conf
arp -a
```

- [ ] Internal hostnames → names to resolve later
- [ ] DNS server → often the domain controller
- [ ] ARP entries → hosts the pivot has already talked to

```shell
hostname
whoami
id
```

- [ ] Which user you are on the pivot — decides whether you can bind privileged ports
- [ ] Root on the pivot? → you can use `-L 0.0.0.0:` and low ports

> On Windows: `ipconfig /all`, `route print`, `netstat -ano`, `arp -a`.

## 2. Confirm reachability from the pivot

```shell
nc -zv <target-ip> <port>
```

```shell
timeout 1 bash -c "echo >/dev/tcp/<target-ip>/<port>" 2>/dev/null && echo open
```

- [ ] The port answers **from the pivot** — not from Kali
- [ ] If it does not answer from the pivot, no tunnel will fix it: the target is down or filtered

```shell
for i in $(seq 1 254); do nc -zv -w 1 10.10.10.$i 445; done
```

- [ ] Subnet sweep done when the pivot has no nmap
- [ ] Several ports in one pass: `for p in 22 80 445 3389; do ... done`

> `-z` scans without sending data, `-w 1` waits one second. Slow but works with nothing but `nc`.

## 3. Set up the tunnel

Pick the technique from the table, then open its note. The commands live there, not here — one copy, so it cannot drift.

| Situation | Technique | Note | The point that makes it fail |
| --- | --- | --- | --- |
| A shell on the pivot, subnet or many ports | **Ligolo-ng** — first choice | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Ligolo-ng\|Ligolo-ng]] | `nmap -sT`: the agent is unprivileged, a SYN scan becomes `connect()` |
| A shell on the pivot, one port | Ligolo-ng, or `socat` if present | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Socat\|Socat]] | `TCP-LISTEN` takes a **port**, not an IP — use `bind=` |
| SSH, one port | `ssh -L` | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/SSH\|SSH]] | the destination is resolved **by the pivot** |
| SSH, many ports | `ssh -D` + proxychains | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/SSH\|SSH]] · [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Proxychains\|Proxychains]] | proxychains points at `127.0.0.1`, not at the pivot |
| SSH, whole subnet | `sshuttle` | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/sshuttle\|sshuttle]] | needs root on Kali and Python3 on the server |
| SSH, shell on an internal host | `ssh -J` | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/SSH\|SSH]] | no tunnel, no proxychains |
| No SSH, Linux, socat present | `socat` | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Socat\|Socat]] | `which socat` first — not on every target |
| No SSH, Windows, ssh.exe present | `ssh.exe -R <port>` | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/SSH\|SSH]] — `On Windows` | client **7.6+** for remote dynamic |
| No SSH, Windows, no ssh.exe | Plink `-R`, or `netsh` | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Plink\|Plink]] · [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Netsh\|Netsh]] | Plink has no remote dynamic; netsh needs `iphlpsvc` |
| Only HTTP egress | Chisel | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Chisel\|Chisel]] | **pivot = client**, Kali = server |
| Only DNS egress | dnscat2 | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/dnscat2\|dnscat2]] | needs authoritative DNS, or direct UDP/53 |

Then tick these before moving on:

- [ ] Technique chosen from the table, not from habit
- [ ] The note for that technique open — commands copied from there, not from memory
- [ ] `which <tool>` on the pivot when the tool may be missing (`socat`, `ssh`, `python3`)
- [ ] Direction confirmed: `-L` and `-D` run **from Kali**, `-R` runs **from the pivot**
- [ ] Binary transferred if the technique needs one (Chisel, Ligolo-ng, Plink, dnscat2)
- [ ] Windows pivot: `ssh.exe` checked before uploading anything

> **Why no commands here.** Each technique has a dedicated note with the full syntax, the options and its own `Common mistakes`. Duplicating them here meant fixing every error twice — the Chisel `R:socks` mistake was in both places. The note is the source; this page only routes to it.

## 4. Verify the tunnel

```shell
ss -ntplu | grep <local-port>
```

```shell
nmap -Pn -p <port> 127.0.0.1
```

- [ ] Local forward: the port is open **on Kali**
- [ ] Ligolo / sshuttle: the **internal IP** answers directly
- [ ] `curl` or `nc` confirms the service, not just the port
- [ ] If nothing answers, the problem is the route, not the target

> Do not attack until the port answers. This is the box most often skipped.

## 5. Attack through the tunnel

```shell
proxychains <command>
```

- [ ] `nmap` over proxychains needs `-sT` — a SYN scan does not work through a proxy
- [ ] `-Pn` — internal hosts often drop ICMP
- [ ] Lower `tcp_read_time_out` and `tcp_connect_time_out` in `/etc/proxychains4.conf` to fail fast
- [ ] Ligolo-ng: no proxychains, use the internal IP directly

```shell
proxychains nxc smb <range> -u <user> -p '<pass>'
```

- [ ] Credentials reused across the internal range
- [ ] Every new host added to the notes with its ports

## 6. Reverse shells through a pivot

```text
Ligolo-ng:  listener_add --addr 0.0.0.0:4444 --to 127.0.0.1:4444
Chisel:     chisel client <ip>:<port> 4444:127.0.0.1:4444   → pivot listens, Kali receives
SSH:        ssh -R 127.0.0.1:4444:127.0.0.1:4444 <user>@<kali>
```

- [ ] Listener running on Kali
- [ ] **Chisel: forward form, not `R:`** — `R:` makes Kali listen, a reverse shell needs the pivot to listen
- [ ] The internal host can reach the pivot
- [ ] Callback IP is one the internal host can actually route to
- [ ] If it cannot reach the pivot, the shell must call back to an address the pivot forwards

## 7. Cleanup

```powershell
netsh interface portproxy show all
netsh interface portproxy delete v4tov4 listenport=<listen-port> listenaddress=0.0.0.0
netsh advfirewall firewall delete rule name="pivot-<listen-port>"
```

> `delete` needs both `listenport` and `listenaddress` — the same pair used to add the rule. `del` is accepted as a shorthand, but the address is not optional.

- [ ] Port forwards removed on Windows pivots
- [ ] Firewall rules removed
- [ ] Ligolo agent stopped, TUN interface deleted: `sudo ip link delete ligolo`
- [ ] No tunnel left running when you move to another host

> Cleanup is not cosmetic: a leftover `portproxy` or firewall rule is a change to the target that you must document, and it can break the next step.

## Findings summary

| Found | Next |
| --- | --- |
| Second NIC on the pivot | sweep that subnet from the pivot |
| Service on `127.0.0.1` | `ssh -L` to it |
| SSH access on the pivot | `ssh -L`, `-D`, `-J`, or `sshuttle` |
| No SSH, Linux pivot, socat present | `socat` |
| No SSH, Linux pivot, no socat | Ligolo-ng |
| No SSH, Windows pivot, ssh.exe present | `ssh.exe -R <port>` — SOCKS on Kali |
| No SSH, Windows pivot, no ssh.exe | Plink `-R`, or `netsh portproxy` |
| Only HTTP out | Chisel |
| Only DNS out | dnscat2 |
| Need the whole subnet | Ligolo-ng |
| Internal host reachable | [[OSCP/TTP/🛰️ Network Services/Index\|Network Services]] |
| Internal AD network | [[OSCP/TTP/🗄️ Active Directory/Index\|AD Index]] |

## Next

| Situation | Go to |
| --- | --- |
| Tunnel works | attack the internal host |
| Tunnel does not work | [[OSCP/TTP/🔀 Lateral Movement/Playbook\|Playbook]] — verify the tunnel |
| Need a tool on the pivot | [[OSCP/TTP/🧩 Pre-exploitation/File Transfer/Linux\|File Transfer — Linux]] · [[OSCP/TTP/🧩 Pre-exploitation/File Transfer/Windows\|Windows]] |
| Shell on the pivot | [[OSCP/TTP/🔐 Post-exploitation/Index\|Post-exploitation]] |

## Related

- [[OSCP/TTP/🔀 Lateral Movement/Playbook|Playbook]] — the procedure
- [[OSCP/TTP/🔀 Lateral Movement/Index|Index]] — the router
- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/SSH Tunneling|SSH Tunneling]]
- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Port Forwarding with Linux|Port Forwarding with Linux]]
- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Port Forwarding with Windows|Port Forwarding with Windows]]
- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Ligolo-ng|Ligolo-ng]]
- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Chisel|Chisel]]
- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Proxychains|Proxychains]]
- [[OSCP/TTP/Conventions|Conventions]]

## Seen in

- **LOGIN** (Challenge Lab 2 - Relia) — Ligolo-ng pivot into the internal network: TUN interface, `proxy -selfcert`, `agent.exe -connect`, then `session` → `ifconfig` → `tunnel_start` → `ip route add`. [[OSCP/Challange Labs/Challange 2 - Relia/Penetration Test/External/192.168.X.191 LOGIN/Exploit/Pivoting with Ligolo-ng|Pivoting with Ligolo-ng]]
- **WEB02** (Challenge Lab 1 - MedTech) — Chisel transferred with `certutil`, then `proxychains nxc smb` across `172.16.128.10-14` and `172.16.128.82-83`. [[OSCP/Challange Labs/Challange 1 - MedTech/Information Gathering/External/192.168.X.121 WEB02/Tunneling|Tunneling]]
