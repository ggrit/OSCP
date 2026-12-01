# Proxychains

## When

You have a SOCKS proxy running — from `ssh -D`, `ssh -R <port>`, Chisel `R:socks`, or Ligolo-ng — and a tool that does not speak SOCKS natively.

## Goal

Force any TCP tool through the SOCKS proxy, so it reaches hosts and ports that are only visible from the pivot.

## How it works

`proxychains` intercepts the `connect()` calls of the program it launches and redirects them through the SOCKS proxy configured in `/etc/proxychains4.conf`.

```text
proxychains <tool>  →  SOCKS proxy  →  pivot  →  internal host:port
```

> It works by `LD_PRELOAD`, so it only affects dynamically linked programs. A statically linked binary ignores it.

## Configuration

```shell
sudo vim /etc/proxychains4.conf
```

```text
# at the end of the file
socks5 127.0.0.1 1080
```

> **`127.0.0.1`, not the pivot's IP.** In every common OSCP setup the SOCKS proxy is created **on Kali** — `ssh -D` binds locally, `ssh -R <port>` binds on the server (Kali), Chisel `R:socks` binds on Kali. So proxychains connects to loopback.

```text
socks5 <pivot-ip> <port>
```

> Only when the SOCKS proxy is running **on the pivot** and reachable from Kali — for example `ssh -D 0.0.0.0:1080` executed **on the pivot**. That is the exception, not the default. If proxychains hangs, check which side the proxy is on before changing anything else.

### Which port

| Proxy created by | Runs on | proxychains line |
| --- | --- | --- |
| `ssh -D 1080 user@pivot` (from Kali) | Kali | `socks5 127.0.0.1 1080` |
| `ssh -R 9998 kali@kali` (from pivot) | Kali | `socks5 127.0.0.1 9998` |
| `chisel client <kali> R:socks` (from pivot) | Kali | `socks5 127.0.0.1 1080` |
| `ssh -D 0.0.0.0:1080` (on the pivot) | pivot | `socks5 <pivot-ip> 1080` |

```shell
ss -ntplu | grep <port>
```

> Confirm the proxy is listening and on which interface before editing the config.

## Usage

```shell
proxychains <command>
```

> `proxychains` must be the **outer** command. `sudo nmap ...` does not go through the proxy; `sudo proxychains nmap ...` does.

```shell
proxychains nxc smb <internal-ip> -u <user> -p '<pass>'
proxychains smbclient -L //<internal-ip>/ -U '<user>%<pass>'
proxychains curl http://<internal-ip>/
```

```shell
sudo proxychains nmap -sT -Pn -p 445 <internal-ip>
```

> `-sT` is mandatory: a SYN scan (`-sS`) builds raw packets and cannot go through a SOCKS proxy. `-Pn` because internal hosts often drop ICMP.

```shell
proxychains nmap -sT -Pn -p 22,80,445,3389 <internal-ip>
```

> Scanning a whole subnet through a SOCKS proxy is slow. Scan the ports you care about, not `-p-`.

## Quiet mode

```shell
proxychains -q <command>
```

> `-q` suppresses the `|S-chain|-<>-|` lines. Use it when the tool's own output matters.

## Timeouts

```text
tcp_read_time_out 15000
tcp_connect_time_out 8000
```

> Lower these in `/etc/proxychains4.conf` so dead hosts fail fast instead of hanging for the default 15 seconds each. On a subnet sweep this is the difference between minutes and hours.

## Common mistakes

```text
socks5 <pivot-ip>            → the proxy is usually on Kali: use 127.0.0.1
sudo nmap instead of         → proxychains must be the outer command
  sudo proxychains nmap
nmap -sS over proxychains    → SYN scan cannot traverse SOCKS, use -sT
No -Pn                       → internal hosts drop ICMP, the scan reports them down
Static binary                → LD_PRELOAD does not apply, the tool bypasses the proxy
Scanning -p- through SOCKS   → hours; scan the ports you need
Proxy not listening          → check `ss -ntplu` before editing the config
```

## Next

| Finding | Go to |
| --- | --- |
| Proxy works, tool reaches the host | attack the internal service |
| Need a full subnet, no proxychains | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Ligolo-ng\|Ligolo-ng]] |
| Need to create the SOCKS proxy | [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/SSH Tunneling\|SSH Tunneling]] · [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Chisel\|Chisel]] |

## Related

- [[OSCP/TTP/🔀 Lateral Movement/Playbook|Playbook]]
- [[OSCP/TTP/🔀 Lateral Movement/Checklist|Checklist]]
- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/SSH Tunneling|SSH Tunneling]]
- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Chisel|Chisel]]
- [[OSCP/TTP/🔀 Lateral Movement/Port Redirection and SSH Tunneling/Tools/Ligolo-ng|Ligolo-ng]]

## References

- https://github.com/rofl0r/proxychains-ng
- https://man.openbsd.org/ssh.1
