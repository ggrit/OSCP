# Socat

## When

You need to relay a port through a host that can reach it, and there is no SSH. `socat` is already on Kali; check the pivot before relying on it.

```shell
which socat
```

> Not installed by default on many targets. If it is missing, use [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Ligolo-ng|Ligolo-ng]] instead of uploading it.

## How it works

`socat` connects **two addresses**: everything read from the first is written to the second, and back.

```text
socat <address1> <address2>
```

> Each address is `TYPE:parameters,option,option`. The two addresses are independent — one listens, the other connects.

## Syntax

```text
TCP-LISTEN:<port>          listen on a TCP port
TCP:<host>:<port>          connect to a host and port
UDP-LISTEN:<port>          listen on UDP
UDP:<host>:<port>          send to a host and port
EXEC:<command>             run a command
OPEN:<file>                read or write a file
```

> **`TCP-LISTEN` takes a port, not an IP.** The bind address is a separate option: `bind=<ip>`. Writing `TCP-LISTEN:192.168.1.5` is an error — socat reads it as a port number.

## Relay a TCP port

```shell
socat TCP-LISTEN:4455,fork,reuseaddr TCP:10.10.10.20:445
```

> Listens on port `4455` on the pivot and forwards to `10.10.10.20:445`, resolved **from the pivot**.

- `fork` — handle more than one connection. Without it socat serves one and exits.
- `reuseaddr` — rebind immediately after a restart, instead of waiting for `TIME_WAIT`.

```shell
socat -ddd TCP-LISTEN:4455,fork,reuseaddr TCP:10.10.10.20:445
```

> `-ddd` is verbose: useful the first time, noisy afterwards.

## Bind address

```shell
socat TCP-LISTEN:4455,bind=127.0.0.1,fork,reuseaddr TCP:10.10.10.20:445
```

> `TCP-LISTEN` binds to **all interfaces by default**. `bind=127.0.0.1` restricts it to loopback — what you want when you reach the pivot through an SSH tunnel or SOCKS proxy.

## UDP

```shell
socat UDP-LISTEN:161,fork,reuseaddr UDP:10.10.10.20:161
```

> Same model for SNMP, DNS, TFTP. `fork` works with UDP but forks per source address, so a scanner creates many children — `reuseaddr` matters here.

## Shell on connect

```shell
socat TCP-LISTEN:4444,reuseaddr,fork EXEC:/bin/bash,pty,stderr,setsid,sigint,sane
```

> A bind shell: whoever connects to 4444 gets bash. `pty` allocates a pseudo-terminal, so you get job control and a usable prompt.

```shell
socat TCP-LISTEN:4444,reuseaddr,fork EXEC:"bash -li",pty,stderr,setsid,sigint,sane
```

> `-l` login shell, `-i` interactive.

## File transfer

```shell
# receiver
socat TCP-LISTEN:9000,reuseaddr,fork OPEN:<file>,creat,append
```

```shell
# sender
socat TCP:<receiver-ip>:9000 OPEN:<file>
```

> `OPEN:<file>` is the file address; a bare filename works too. There is no `FILE:` address in socat.

> `creat,append` creates the file if missing and appends, so a retried transfer does not truncate what already arrived.

## Options

```text
fork                  handle multiple connections
reuseaddr             rebind a port in TIME_WAIT
bind=<ip>             bind to a specific interface (default: all)
EXEC:<command>        run a command per connection
pty                   allocate a pseudo-terminal
stderr                send stderr to the client
setsid                new session, so the shell survives
sigint, sane          terminal handling for an interactive shell
OPEN:<file>,creat     create the file if missing
OPEN:<file>,append    append instead of truncate
-ddd                  verbose
```

## Common mistakes

```text
TCP-LISTEN:<ip>          → it takes a port; use bind=<ip>
TCP:<host> without port  → the destination needs host:port
No fork                  → one connection, then socat exits
No reuseaddr             → "address already in use" on restart
FILE:<file>              → not an address, use OPEN:<file>
bind=0.0.0.0             → redundant, all interfaces is the default
socat not on the target  → check `which socat`, else use Ligolo-ng
Destination 127.0.0.1    → that is the pivot's loopback, not yours
```

## Next

| Finding | Go to |
| --- | --- |
| Port reachable through the relay | connect to `<pivot-ip>:<listen-port>` |
| Need a full subnet | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Ligolo-ng\|Ligolo-ng]] |
| SSH available | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/SSH\|SSH]] |
| The full procedure | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Port Forwarding with Linux\|Port Forwarding with Linux]] |

## Related

- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Port Forwarding with Linux|Port Forwarding with Linux]]
- [[OSCP/TTP/🔀 Lateral Movement/Playbook|Playbook]]
- [[OSCP/TTP/🔀 Lateral Movement/Checklist|Checklist]]
- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Ligolo-ng|Ligolo-ng]]

## References

- https://man7.org/linux/man-pages/man1/socat.1.html
