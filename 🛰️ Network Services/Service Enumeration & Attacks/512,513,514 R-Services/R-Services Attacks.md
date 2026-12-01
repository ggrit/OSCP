# R-Services Attacks

## Overview

| # | Attack | Needs | Result |
|---|--------|-------|--------|
| 1 | Trusted host abuse | entry in `/etc/hosts.equiv` or `.rhosts` | shell without password |
| 2 | User enumeration | `rusers` / `rwho` | valid usernames |
| 3 | Credential reuse (rexec) | creds from other services | command execution |

## 1. Trusted host abuse

If your IP (or `+`) is trusted, `rsh` and `rlogin` do not ask for a password.

```shell
rlogin <ip> -l <user>
rsh <ip> -l <user> <command>
```

> Check `/etc/hosts.equiv` and `~/.rhosts` after a foothold: a `+` entry trusts every host.

## 2. User enumeration

```shell
rusers -al <ip>
rwho
```

## 3. Credential reuse (rexec)

`rexec` sends username and password in clear. Reuse credentials found elsewhere.

```shell
rexec <ip> -l <user> -p <pass> <command>
```

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/512,513,514 R-Services/R-Services|R-Services]] — main note
- [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index|Index]]
