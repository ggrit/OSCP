# SSH

## When

You have SSH access to a host that can reach something you cannot, and you need a tunnel or a jump.

## The four modes

| Flag | Listens on | Run from | Use |
| --- | --- | --- | --- |
| `-L` | your machine | your machine | one service on the pivot's side |
| `-D` | your machine | your machine | SOCKS, many hosts |
| `-R` | the pivot | the pivot | pivot has outbound only |
| `-J` | nowhere | your machine | shell or file copy through a jump |

> The destination (`host:port`) is always resolved **by the SSH server**, not by the machine running `ssh`.

## Local forward

```shell
ssh -N -L [bind:]local_port:dest_host:dest_port <user>@<pivot>
```

```shell
ssh -N -L 127.0.0.1:8000:127.0.0.1:8080 <user>@<pivot>
```

> Connect to `127.0.0.1:8000` on **your** machine. `127.0.0.1:8080` is the **pivot's** loopback.

## Dynamic (SOCKS)

```shell
ssh -N -D 127.0.0.1:1080 <user>@<pivot>
```

```text
# /etc/proxychains4.conf
socks5 127.0.0.1 1080
```

> The SOCKS proxy is on **your** machine. `nmap` over it needs `-sT`.

## Remote forward

```shell
ssh -N -R 127.0.0.1:4455:127.0.0.1:445 <user>@<kali>
```

> Run **from the pivot**. Kali listens on `127.0.0.1:4455`; the destination is resolved from the pivot.

```shell
ssh -N -R 9998 <user>@<kali>
```

> `-R <port>` with no destination = **remote dynamic**: SOCKS on Kali. Needs OpenSSH client 7.6+ on the pivot.

## ProxyJump

```shell
ssh -J <user>@<jump> <user>@<internal>
```

> No tunnel, no proxychains. Works with `scp -J` and `sftp`. Multiple hops: `-J user@hop1,user@hop2`.

## On Windows

`ssh.exe` is the same OpenSSH client, built into Windows 10 and Server 2019+.

```powershell
where ssh
ssh.exe -V
```

> Path: `%systemdrive%\Windows\System32\OpenSSH\ssh.exe`. **No upload needed** — check it before copying Plink or Chisel to the host.

> **Remote dynamic (`-R <port>`) needs client 7.6 or later.** Only the client version matters; the server is irrelevant.

```powershell
ssh -N -R 9998 <kali-user>@<kali-ip>
```

> Opens a SOCKS proxy on Kali at `127.0.0.1:9998`, exiting through the Windows host. Same syntax as on Linux.

> Full procedure, with the choice between `ssh.exe`, Plink and `netsh`: [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Port Forwarding with Windows|Port Forwarding with Windows]].

## Flags

```text
-N                  no shell, tunnel only
-f                  background after auth
-L [b:]p:h:p        local forward
-R [b:]p:h:p        remote forward
-R p                remote dynamic (SOCKS on the server)
-D [b:]p            dynamic (SOCKS on the client)
-J user@host[:p]    ProxyJump
-o Option=value     any ssh_config option inline
-v                  verbose
```

```shell
ssh -N -f -o ExitOnForwardFailure=yes -L 127.0.0.1:8000:127.0.0.1:8080 <user>@<pivot>
```

> `-f` frees the terminal. `ExitOnForwardFailure` stops ssh from staying up when the forward failed to bind.

## Config

```text
/etc/ssh/ssh_config      client defaults
~/.ssh/config            per-user, wins over the system file
/etc/ssh/sshd_config     server, on the host you connect TO
```

```text
# client: attempt password auth (default yes)
PasswordAuthentication yes
```

```text
# server: accept password logins
PasswordAuthentication yes
```

> The same keyword exists in both files with different meanings. On the **client** it decides whether ssh *offers* a password; on the **server** it decides whether sshd *accepts* one. Editing the wrong file changes nothing.

```text
# server: allow -R to bind non-loopback
GatewayPorts clientspecified
```

> `GatewayPorts` in `sshd_config` governs `-R` only. For `-L` the socket is on the client, so `ssh_config` applies and an explicit bind overrides it.

## Common mistakes

```text
-L run on the pivot        → must run from your machine
-R run on your machine     → must run from the pivot
No -N                      → shell opens, tunnel dies with it
Connecting to pivot IP     → with -L you connect to 127.0.0.1:<local_port>
GatewayPorts for -L        → wrong file; it applies to -R
-D 0.0.0.0:1080            → loopback is enough for proxychains
nmap -sS over SOCKS        → use -sT
No TTY on the pivot        → ssh cannot prompt for a password
```

## Next

| Finding | Go to |
| --- | --- |
| Port open locally | connect to `127.0.0.1:<local_port>` |
| Need the full procedure | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/SSH Tunneling\|SSH Tunneling]] |
| No SSH on the pivot | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Socat\|Socat]] · [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Ligolo-ng\|Ligolo-ng]] |
| Need a full subnet | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Ligolo-ng\|Ligolo-ng]] |

## Related

- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/SSH Tunneling|SSH Tunneling]]
- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Proxychains|Proxychains]]
- [[OSCP/TTP/🔀 Lateral Movement/Playbook|Playbook]]

## References

- https://man.openbsd.org/ssh.1
- https://man.openbsd.org/ssh_config
- https://man.openbsd.org/sshd_config
