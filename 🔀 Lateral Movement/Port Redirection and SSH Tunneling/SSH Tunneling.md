# SSH Tunneling

## When

You have SSH access to a host that can reach something you cannot reach directly: a service bound to its loopback, an internal subnet, or a port blocked by a firewall.

## Goal

Turn the SSH connection into a transport for other traffic, so your tool can reach the internal service as if it were local.

## How it works

Four modes. The direction decides which one you need.

| Mode | Flag | Listens on | Use when |
| --- | --- | --- | --- |
| Local | `-L` | **your** machine | one service on the pivot's side |
| Dynamic | `-D` | **your** machine | many hosts/ports, SOCKS |
| Remote | `-R` | **the pivot** | the pivot can only make outbound connections |
| Remote dynamic | `-R <port>` | **the pivot** | SOCKS on the pivot, no destination |
| ProxyJump | `-J` | nowhere | you only need a shell or a file copy |

```text
-L  your_port  →  [ssh]  →  pivot  →  target:port
-D  your_port  →  [ssh]  →  pivot  →  any target:port   (SOCKS)
-R  pivot_port →  [ssh]  →  you    →  target:port
```

> **Where you run the command matters.** `-L` and `-D` are run **from your machine**, connecting to the pivot. `-R` is run **from the pivot**, connecting back to you. Getting this backwards is the most common mistake.

> The destination (`host:hostport`) is always resolved **by the SSH server**, not by the machine running `ssh`. `127.0.0.1` in the destination means the pivot's loopback.

## Prerequisite

You need SSH access to the pivot — a password, a key, or a shell where you can run `ssh`.

```shell
ssh <user>@<pivot>
```

> If you only have a reverse shell, upgrade it to a TTY first: `python3 -c 'import pty; pty.spawn("/bin/bash")'`. Without a TTY, `ssh` cannot prompt for a password.

> No SSH on the pivot? Use [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Ligolo-ng|Ligolo-ng]] or [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Chisel|Chisel]].

## ProxyJump

The simplest option: no tunnel, no proxychains, just a shell on the internal host.

```shell
ssh -J <user>@<jump-host> <user>@<internal-host>
```

> `-J` connects to the jump host, then opens a second SSH connection from there to the internal host. The jump host needs SSH access and a route to the internal host; it does not need `nc` or `socat`.

```shell
ssh -J <user>@<jump-host>:<port> <user>@<internal-host>
```

> Add `:<port>` when the jump host listens on a non-standard SSH port.

```shell
scp -J <user>@<jump-host> <file> <user>@<internal-host>:/tmp/
```

> `-J` works with `scp` and `sftp` too, so you can move files through the jump host without a tunnel.

> Multiple hops: `-J user@hop1,user@hop2`. Each hop is tried in order.

> Use it when you only need a shell or a file copy. Use `-L`/`-D` when you need to reach a service with a tool that cannot run over SSH.

## Local port forwarding

Run **from your machine**. Opens a port on your machine that forwards to a destination reachable from the pivot.

```shell
ssh -N -L [bind_address:]local_port:dest_host:dest_port <user>@<pivot>
```

```shell
# service on the pivot's own loopback
ssh -N -L 127.0.0.1:8000:127.0.0.1:8080 <user>@<pivot>
```

```shell
# service on another host the pivot can reach
ssh -N -L 127.0.0.1:5432:10.4.50.215:5432 <user>@<pivot>
```

> `-N` means no shell, tunnel only. Without it you get an interactive session and the tunnel dies when you close it.

> `dest_host` is resolved **by the pivot**. `127.0.0.1` is the pivot's loopback; `10.4.50.215` is reached from the pivot.

```shell
curl http://127.0.0.1:8000
psql -h 127.0.0.1 -p 5432 -U <user>
```

> Your tool connects to `127.0.0.1:<local_port>` on **your** machine. Not to the pivot, not to the destination.

### Binding to all interfaces

```shell
ssh -N -L 0.0.0.0:8000:127.0.0.1:8080 <user>@<pivot>
```

> By default `-L` binds to loopback only, which is what you want. `0.0.0.0` exposes the port to your local network — useful only when another machine must use the tunnel.

> **`GatewayPorts` is not the setting here.** For `-L`, the listening socket is on the **client**, so the relevant option is `GatewayPorts` in **`ssh_config`** (client side), and an explicit bind address overrides it anyway. `sshd_config` has nothing to do with `-L`. See the `-R` section for where `sshd_config GatewayPorts` actually applies.

## Service hidden behind 127.0.0.1

The most common case: a service listening only on the pivot's loopback.

```shell
# on your machine
ssh -N -L 127.0.0.1:8000:127.0.0.1:8080 <user>@<pivot>
```

```shell
curl http://127.0.0.1:8000
```

> The destination `127.0.0.1:8080` is the **pivot's** loopback, not yours. That is the whole point: the pivot can reach it, you cannot.

```shell
# from the pivot, expose the service to the pivot's own network
ssh -N -L 0.0.0.0:8000:127.0.0.1:8080 <user>@<ssh-server>
```

> Run this **on the pivot** when a third host must reach the service. The bind is on the pivot, so `0.0.0.0` is meaningful there.

> `-D` (SOCKS) is for reaching many hosts and ports, not a single known service. `-R` is the reverse case: bind on your machine when the pivot only has outbound traffic.

## Dynamic port forwarding

Run **from your machine**. Opens a SOCKS proxy on your machine; every connection through it is resolved from the pivot.

```shell
ssh -N -D 127.0.0.1:1080 <user>@<pivot>
```

> `-D` without an address binds to loopback, which is what proxychains needs. `-D 0.0.0.0:1080` exposes the SOCKS proxy to your network — unnecessary and less safe.

```shell
ss -ntplu | grep 1080
```

```shell
# /etc/proxychains4.conf — last line
socks5 127.0.0.1 1080
```

```shell
proxychains nxc smb <internal-ip> -u <user> -p '<pass>'
proxychains nmap -sT -Pn -p 445 <internal-ip>
```

> The SOCKS proxy is on **your** machine, so proxychains points at `127.0.0.1`. Pointing it at the pivot is wrong: the pivot is not running a SOCKS server.

> `nmap` over proxychains needs `-sT`. A SYN scan does not work through a SOCKS proxy.

> Lower `tcp_read_time_out` and `tcp_connect_time_out` in `/etc/proxychains4.conf` so dead hosts fail fast instead of hanging.

## Remote port forwarding

Run **from the pivot**. Opens a port on **your** machine that forwards to a destination reachable from the pivot. Use it when the pivot can only make outbound connections.

```shell
# on your machine: an SSH server must be running
sudo systemctl start ssh
sudo ss -ntplu | grep :22
```

```shell
# on the pivot
ssh -N -R [bind_address:]port:dest_host:dest_port <your-user>@<your-ip>
```

```shell
ssh -N -R 127.0.0.1:2345:10.4.50.215:5432 kali@192.168.118.4
```

> Binds `127.0.0.1:2345` **on your machine**, forwards to `10.4.50.215:5432` resolved **from the pivot**.

```shell
# on your machine
psql -h 127.0.0.1 -p 2345 -U <user>
```

> Connect to `127.0.0.1:<port>` on your machine.

### GatewayPorts — this is where it applies

```text
sshd_config GatewayPorts no              default: -R binds loopback only on the server
sshd_config GatewayPorts yes             force wildcard
sshd_config GatewayPorts clientspecified let the client choose the bind address
```

> For `-R`, the listening socket is on the **server** (your machine), so the setting lives in **`sshd_config`** on that server. With the default `no`, `-R 0.0.0.0:2345:...` silently falls back to loopback.

> This is the opposite of `-L`, where the socket is on the client and `ssh_config` applies. Do not mix them up.

## Remote dynamic port forwarding

Run **from the pivot**. Opens a SOCKS proxy on **your** machine, with no destination specified.

```shell
# on the pivot
ssh -N -R 9998 <your-user>@<your-ip>
```

> `-R <port>` **without** `:host:hostport` is the dynamic form: it opens a SOCKS proxy on your machine at `127.0.0.1:9998`.

> Requires **OpenSSH client 7.6 or later** (October 2017) on the pivot. Only the client matters — the server version is irrelevant.

```shell
# on your machine
ss -ntplu | grep 9998
```

```shell
# /etc/proxychains4.conf
socks5 127.0.0.1 9998
```

```shell
proxychains nmap -sT -Pn -p 445 <internal-ip>
```

> This is the SSH equivalent of `chisel client R:socks`, and it needs no binary on the pivot beyond `ssh` itself.

## Useful options

```text
-N                  no shell, tunnel only
-f                  background after authentication
-L [bind:]port:h:p  local forward
-R [bind:]port:h:p  remote forward
-R port             remote dynamic (SOCKS on the server)
-D [bind:]port      dynamic (SOCKS on the client)
-J user@host[:port] ProxyJump
-o Option=value     any ssh_config option inline
-v                  verbose, for debugging a tunnel that does not come up
```

```shell
ssh -N -f -L 127.0.0.1:8000:127.0.0.1:8080 <user>@<pivot>
```

> `-f` backgrounds the tunnel so your terminal stays free. Combine with `-N`.

```shell
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:8000:127.0.0.1:8080 <user>@<pivot>
```

> Without `ExitOnForwardFailure`, ssh stays connected even when the forward fails to bind — and you debug a tunnel that was never there.

## Common mistakes

```text
Running -L on the pivot        → it must run from your machine
Running -R on your machine     → it must run from the pivot
No -N                          → you get a shell, the tunnel dies with it
Connecting to the pivot's IP   → with -L you connect to 127.0.0.1:<local_port>
Destination 127.0.0.1          → that is the pivot's loopback, not yours
GatewayPorts in sshd_config    → wrong for -L; it applies to -R
-D 0.0.0.0:1080                → exposes SOCKS; loopback is enough for proxychains
proxychains pointing at pivot  → the SOCKS proxy is on your machine
nmap -sS over proxychains      → SYN scan does not work, use -sT
-R 0.0.0.0 without GatewayPorts → silently falls back to loopback
Remote dynamic on OpenSSH <7.6 → not supported, use -R per port
No TTY on the pivot            → ssh cannot prompt for a password
```

## Next

| Finding | Go to |
| --- | --- |
| Port reachable through the tunnel | run the tool against `127.0.0.1:<local_port>` |
| Need a full subnet, no proxychains | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Ligolo-ng\|Ligolo-ng]] |
| No SSH on the pivot | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Port Forwarding with Linux\|Port Forwarding with Linux]] · [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Port Forwarding with Windows\|Port Forwarding with Windows]] |
| Only HTTP egress | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/HTTP Tunneling/HTTP Tunneling\|HTTP Tunneling]] |
| Internal host reachable | [[OSCP/TTP/🛰️ Network Services/Index\|Network Services]] |

## Related

- [[OSCP/TTP/🔀 Lateral Movement/Playbook|Playbook]]
- [[OSCP/TTP/🔀 Lateral Movement/Checklist|Checklist]]
- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/SSH|SSH]]
- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Proxychains|Proxychains]]
- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/sshuttle|sshuttle]]
- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Ligolo-ng|Ligolo-ng]]

## Seen in

- **Nukem** (PG Linux) — `ssh -L 5901:127.0.0.1:5901 commander@nukem` to reach a VNC server bound to loopback, then `vncviewer localhost:5901`. [[OSCP/Proving Grounds/Linux/Nukem/Pivoting & Privilege Escalation|Pivoting & Privilege Escalation]]
- **Nickel** (PG Windows) — `ssh -L 8080:127.0.0.1:80 ariah@nickel` to bypass the firewall and reach an internal web app, then RCE through `curl 'http://localhost:8080/?whoami'`. [[OSCP/Proving Grounds/Windows/Nickel/Privilege Escalation|Privilege Escalation]]
- **DEMO** (Challenge Lab 2 - Relia) — `ssh -N -L 127.0.0.1:8000:127.0.0.1:8000 -i id_ecdsa -p 2222 anita@192.168.141.246`, then `nmap localhost -p 8000 -sC -sV` and `gobuster` against `127.0.0.1:8000`. [[OSCP/Challange Labs/Challange 2 - Relia/Penetration Test/External/192.168.X.246 DEMO/Exploit/Local Port Forwarding|Local Port Forwarding]]

## References

- https://man.openbsd.org/ssh.1
- https://man.openbsd.org/ssh_config#GatewayPorts
- https://man.openbsd.org/sshd_config#GatewayPorts
- https://www.openssh.com/txt/release-7.6
