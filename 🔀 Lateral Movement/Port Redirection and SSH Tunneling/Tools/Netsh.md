# Netsh

## When

You have a shell on a **Windows** host that can reach a service you cannot reach directly, and you need the host itself to listen and forward. No SSH, no binary to upload.

## Goal

Create a persistent TCP port forward on the Windows host with `netsh interface portproxy`, so a port on the pivot relays to an internal service.

## How it works

`portproxy` is a kernel-level TCP relay implemented by the **IP Helper** service (`iphlpsvc`). The Windows host listens on `listenaddress:listenport` and forwards every connection to `connectaddress:connectport`.

```text
Kali  →  pivot:<listenport>  →  iphlpsvc  →  <connectaddress>:<connectport>
```

> `connectaddress` is resolved **by the Windows host**, not by Kali. `127.0.0.1` there means the pivot's own loopback.

> **TCP only.** There is no UDP equivalent. For UDP use [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Chisel|Chisel]] or [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Ligolo-ng|Ligolo-ng]].

## Prerequisites

```powershell
whoami /groups | find "S-1-5-32-544"
```

> **Administrator is required.** `portproxy` fails without an elevated token, and UAC may block it even when you are in the Administrators group.

```powershell
sc query iphlpsvc
```

> The **IP Helper** service must be running. If it is stopped, the rule is accepted but **nothing listens** — no error, no warning. This is the most common silent failure.

```powershell
sc start iphlpsvc
```

## Syntax

```text
netsh interface portproxy add v4tov4
    [listenport=]<port>
    [connectaddress=]<IPv4|hostname>
    [connectport=]<port>
    [listenaddress=]<IPv4|hostname>
    [protocol=]tcp
```

> All four values are needed in practice. `protocol=tcp` is the only supported value and can be omitted.

## Add a forward

```powershell
netsh interface portproxy add v4tov4 listenport=4455 listenaddress=0.0.0.0 connectport=445 connectaddress=10.10.10.20 protocol=tcp
```

> `listenaddress=0.0.0.0` listens on **every** interface, which is what you need when you connect from Kali. A specific IP limits the listener to that interface.

```powershell
netsh interface portproxy add v4tov4 listenport=3389 listenaddress=0.0.0.0 connectport=3389 connectaddress=127.0.0.1
```

> A service bound to the pivot's own loopback: `connectaddress=127.0.0.1` is the pivot, not Kali.

## Verify

```powershell
netsh interface portproxy show all
```

```text
Listen on ipv4:             Connect to ipv4:

Address         Port        Address         Port
--------------- ----------  --------------- ----------
0.0.0.0         4455        10.10.10.20     445
```

> The rule exists. This does **not** prove anything is listening — check the next command.

```powershell
netstat -ano | findstr ":4455"
```

> A `LISTENING` line means `iphlpsvc` picked up the rule. Nothing here means the service is stopped, or the port is already taken.

```powershell
netsh interface portproxy show v4tov4
```

> Same as `show all`, restricted to IPv4-to-IPv4 rules.

## Open the firewall

```powershell
netsh advfirewall firewall add rule name="pivot-4455" protocol=TCP dir=in localip=0.0.0.0 localport=4455 action=allow
```

> Without this rule the port is **filtered from Kali** even though `portproxy` is configured correctly. This is the step most often forgotten.

```powershell
New-NetFirewallRule -DisplayName "pivot-4455" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 4455 -Profile Private,Domain,Public
```

> PowerShell equivalent, when `netsh advfirewall` is restricted by policy.

## Use it from Kali

```shell
ssh <user>@<pivot-ip> -p 4455
```

```shell
smbclient -p 4455 -L //<pivot-ip>/ -U '<user>%<pass>'
```

> Connect to the **pivot's IP** on the listen port. Unlike `ssh -L`, there is no local port on Kali: the pivot is the listener.

## Cleanup

```powershell
netsh interface portproxy delete v4tov4 listenport=4455 listenaddress=0.0.0.0
```

> `delete` needs both `listenport` and `listenaddress` — the same pair you used to add it.

```powershell
netsh advfirewall firewall delete rule name="pivot-4455"
```

```powershell
Remove-NetFirewallRule -DisplayName "pivot-4455"
```

```powershell
netsh interface portproxy reset
```

> **`reset` deletes every portproxy rule on the host**, including ones that existed before you arrived. Use `delete` for your own rule; `reset` only when you are certain.

> Cleanup is not cosmetic: a leftover rule and firewall exception are changes to the target that must appear in the report.

## Dump and restore

```powershell
netsh interface portproxy dump
```

> Prints the current rules as `netsh` commands. Useful to record the original state before you change anything, and to restore it afterwards.

## Common mistakes

```text
No Administrator              → the command fails, UAC may block it
iphlpsvc stopped              → rule accepted, nothing listens, no error
listenaddress=<specific IP>   → only that interface listens; use 0.0.0.0
Firewall rule missing         → port filtered from Kali despite a correct rule
connectaddress=127.0.0.1      → that is the pivot's loopback, not Kali
Expecting UDP                 → portproxy is TCP only
delete without listenaddress  → the rule is not removed
reset instead of delete       → wipes every rule on the host
Connecting to 127.0.0.1       → connect to the pivot's IP, there is no local port
```

## Next

| Finding | Go to |
| --- | --- |
| Port answers from Kali | attack the internal service |
| Nothing listens | `sc query iphlpsvc`, then `sc start iphlpsvc` |
| Need a SOCKS proxy, not one port | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Chisel\|Chisel]] |
| `ssh.exe` available on the pivot | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/SSH\|ssh.exe]] — no admin needed |
| Need a full subnet | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Ligolo-ng\|Ligolo-ng]] |

## Related

- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Port Forwarding with Windows|Port Forwarding with Windows]] — the procedure, with the choice between ssh.exe, Plink and netsh
- [[OSCP/TTP/🔀 Lateral Movement/Playbook|Playbook]]
- [[OSCP/TTP/🔀 Lateral Movement/Checklist|Checklist]]
- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Plink|Plink]]
- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/SSH|SSH]] — `ssh.exe` on Windows

## References

- https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh-interface
- https://learn.microsoft.com/en-us/windows-server/networking/technologies/netsh/netsh-interface-portproxy
