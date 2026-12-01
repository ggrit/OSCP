# R-Services — 512, 513, 514

## Goal

Trusted hosts, valid users, remote shell. A trusted entry is loot, not a detail.

## Enumeration

### Footprinting

```shell
nmap <ip> -p 512,513,514 -sV              # rsh, rlogin, rexec
nmap <ip> -p 512,513,514 --script rservices*   # all r-services scripts
```

### Interact

```shell
rlogin <ip> -l <user>                     # login (trusted host)
rsh <ip> -l <user> <command>              # run a command
rexec <ip> -l <user> -p <pass> <command>  # needs credentials
rwho                                      # authenticated users on the LAN
rusers -al <ip>                           # like rwho, more detail
```

### Local configuration (after foothold)

```shell
cat /etc/hosts.equiv                      # trusted hosts (no authentication)
cat ~/.rhosts                             # per-user trusted hosts
```

## Attacks

Full list with commands: [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/512,513,514 R-Services/R-Services Attacks|R-Services Attacks]].

| # | Attack | Dedicated note |
|---|--------|----------------|
| 1 | Trusted host abuse | — |
| 2 | User enumeration | — |
| 3 | Credential reuse (rexec) | — |

## Dangerous Settings

```shell
# /etc/hosts.equiv
+                    # trust every host (no authentication)
+ <user>             # trust <user> from every host

# ~/.rhosts
+                    # trust every host for this user
```

## Services

| Command | Daemon | Port | Transport | Description |
| --- | --- | --- | --- | --- |
| `rcp` | `rshd` | 514 | TCP | Copy files between hosts, no warning on overwrite |
| `rsh` | `rshd` | 514 | TCP | Remote shell without login, relies on `/etc/hosts.equiv` and `.rhosts` |
| `rexec` | `rexecd` | 512 | TCP | Run commands remotely, needs username/password in clear |
| `rlogin` | `rlogind` | 513 | TCP | Remote login, like telnet but Unix only |

## Next

| Finding | Go to |
| --- | --- |
| Trusted host | `rsh` / `rlogin` as the trusted user |
| Valid users | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index\|Password Attacks]] |
| Clear-text credentials | reuse on SSH, SMB, web |

## Seen in

- No machine in the vault uses R-Services yet. The only matches are `--rhosts` in Metasploit and `hosts.equiv` in the R-Services note itself, not a target.
