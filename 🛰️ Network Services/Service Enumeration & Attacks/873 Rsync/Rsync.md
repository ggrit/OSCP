# Rsync — 873

## Goal

Modules, files, writable paths. A readable module is loot, not a detail.

## Enumeration

### Footprinting

```shell
nmap <ip> -p 873 -sV                      # rsync version
nmap <ip> -p 873 --script rsync*          # all rsync scripts
```

### Module enumeration

```shell
nc -nv <ip> 873                           # banner and module list
rsync rsync://<ip>/                       # list modules
rsync -av --list-only rsync://<ip>/<module>   # list files in a module
```

### Sync to our host

```shell
rsync -av rsync://<ip>/<module> ./<local-dir>
rsync -av rsync://<ip>/<module>/ ./<local-dir>   # contents only
```

> If the server uses SSH, add `-e ssh` or `-e "ssh -p<port>"`.

## Attacks

Full list with commands: [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/873 Rsync/Rsync Attacks|Rsync Attacks]].

| # | Attack | Dedicated note |
|---|--------|----------------|
| 1 | Anonymous module read | — |
| 2 | Sensitive data in modules | — |
| 3 | Writable module → SSH key or cron | — |

## Dangerous Settings

```shell
read only = no            # module is writable
auth users = <user>       # authentication required (if absent, anonymous)
secrets file = <path>     # password file for auth users
hosts allow = <ip>        # allowed clients (if absent, everyone)
```

## Next

| Finding | Go to |
| --- | --- |
| Credentials / keys | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index\|Password Attacks]] |
| Writable module | `authorized_keys`, cron, webshell |
| Web root in module | upload a shell |

## Seen in

- **WEBSRV1** (Assembling the Pieces) — `rsync` over SSH in a staging script found in the Git history, with the password in clear. [[OSCP/Assembling the Pieces/Beyond/WEBSRV1/Root Enumeration|Root Enumeration]]

  ```shell
  sshpass -p '<pass>' rsync <user>@<ip>:/current_webapp/ /srv/www/wordpress/
  ```

- **BACKUP** (Challenge Lab 2 - Relia) — `rsync` over SSH in a backup script, credentials in clear. [[OSCP/Challange Labs/Challange 2 - Relia/Penetration Test/Internal/172.16.X.19 BACKUP/Exploit/Privilege Escalation|Privilege Escalation]]

  ```shell
  sshpass -p '<pass>' rsync <user>@<ip>:/etc/ /opt/backup/etc/
  ```
