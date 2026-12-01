# sshuttle

## When

You have SSH access to a Linux host that can reach an internal subnet, and you want that subnet routable from Kali without configuring a proxy per tool.

## Goal

Create a transparent tunnel over SSH, so `nmap`, `smbclient`, `impacket` and browsers reach the internal IPs directly.

## Requirements

```text
Root on the SSH client (Kali)        # sshuttle creates routes and a firewall rule
Python3 on the SSH server            # the remote side runs a small helper
SSH access to the host               # password or key
```

> Unlike `ssh -D`, no `proxychains` is needed: traffic is routed at the IP level.

## Usage

```shell
sshuttle -r <user>@<host> <subnet>/<CIDR>
```

> Routes the whole subnet through the SSH host. Example: `sshuttle -r user@10.10.10.5 172.16.1.0/24`.

```shell
sshuttle -r <user>@<host> 172.16.1.0/24 10.4.0.0/16
```

> Multiple subnets in one command.

```shell
sshuttle -r <user>@<host> 172.16.1.0/24 --dns
```

> `--dns` also forwards DNS queries, so internal hostnames resolve.

```shell
sshuttle -r <user>@<host> 172.16.1.0/24 -x 172.16.1.10
```

> `-x` excludes a host or subnet from the tunnel.

## Through a pivot

When the SSH server is only reachable through another host, forward the port first and point sshuttle at it.

```shell
# on the pivot: forward local 2222 to the internal host's SSH
socat TCP-LISTEN:2222,fork TCP:<internal-host>:22
```

```shell
# on Kali
sshuttle -r <user>@<pivot-ip>:2222 <internal-subnet>/24
```

> `-r user@host:port` accepts a non-standard SSH port. This is the case where sshuttle replaces a chain of `-L` forwards.

## Useful flags

```text
-r <user>@<host>[:port]   SSH server
<subnet>/<CIDR>           subnet to route
--dns                     forward DNS too
-x <subnet>               exclude from the tunnel
-l <local-ip>             bind address for the local listener
-v                        verbose
--no-latency-control      faster, less stable on slow links
```

## Verify

```shell
ip route
```

```shell
nmap -Pn -p 445 172.16.1.10
```

> If the internal host answers, the tunnel works. `-Pn` because internal hosts often block ping.

## Common mistakes

```text
"Failed to flush caches"     → run as root
No route to the subnet       → wrong CIDR, or the SSH host cannot reach it
DNS does not resolve         → add --dns
sshuttle exits immediately   → Python3 missing on the SSH server
Slow but working             → try --no-latency-control
```

## Next

| Finding | Go to |
| --- | --- |
| Internal host reachable | scan it, then attack as usual |
| Need a reverse shell back | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Ligolo-ng\|Ligolo-ng]] with `listener_add` |
| Only one port needed | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/SSH Tunneling\|SSH Tunneling]] with `-L` |
| No SSH, only HTTP | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/HTTP Tunneling/HTTP Tunneling\|HTTP Tunneling]] |

## Related

- [[OSCP/TTP/🔀 Lateral Movement/Playbook|Playbook]]
- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/SSH Tunneling|SSH Tunneling]]
- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Ligolo-ng|Ligolo-ng]]
- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Proxychains|Proxychains]]

## References

- https://github.com/sshuttle/sshuttle
