# Redis — 6379

## Goal

Version, `requirepass`, keys with creds, dump paths (`dir`, `dbfilename`). An unauthenticated Redis is loot, not a detail.

## Enumeration

### Footprinting

```shell
nmap <ip> -p 6379 -sV
nmap <ip> -p 6379 --script redis*         # redis-info, redis-brute
```

### Interact

```shell
redis-cli -h <ip>
redis-cli -h <ip> -a <password>           # if requirepass is set
```

```text
AUTH <password>     # authenticate
INFO                # version, OS, role, bind addresses
CONFIG GET *        # full config: dir, dbfilename, requirepass
KEYS *              # all keys
GET <key>           # read a key
TYPE <key>          # key type
```

### Local configuration (after foothold)

```shell
cat /etc/redis/redis.conf | grep -v "#" | sed -r '/^\s*$/d'
```

## Attacks

Full list with commands: [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/6379 Redis/Redis Attacks|Redis Attacks]].

| # | Attack | Dedicated note |
|---|--------|----------------|
| 1 | Unauthenticated access | — |
| 2 | Keys with credentials | — |
| 3 | File write → SSH key / cron / webshell | — |
| 4 | Module load → RCE | — |

## Dangerous Settings

```shell
protected-mode no        # accepts connections from any interface
bind 0.0.0.0             # listens on every interface
requirepass <empty>      # no authentication
dir /var/www/html        # writable path for dumps
```

## Next

| Finding | Go to |
| --- | --- |
| Keys with passwords / URLs / sessions | credential reuse |
| Writable `dir` | file write (SSH key, cron, webshell) |
| Version | `searchsploit redis <version>` |

## Seen in

- **Sybaris** (PG Linux) — Redis 5.0.9, unauthenticated, module load from an FTP share. [[OSCP/Proving Grounds/Linux/Sybaris/Redis 6379|Redis 6379]]

  ```shell
  MODULE LOAD /var/ftp/pub/exp.so
  system.exec <cmd>
  ```
