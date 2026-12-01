# NFS Attacks

## Overview

| # | Attack | Needs | Result |
|---|--------|-------|--------|
| 1 | Unauthenticated mount | client IP allowed | read every file |
| 2 | UID/GID impersonation | mounted share | read/write as file owner |
| 3 | `no_root_squash` → root | export with `no_root_squash` | root on the target |
| 4 | Writable share → SSH key or cron | writable export | login / code execution |
| 5 | Sensitive data in exports | mounted share | creds, keys, configs |

## 1. Unauthenticated mount

NFS has no authentication: if the client IP is allowed, the share mounts. Read everything, then look for credentials, SSH keys, configs, backups.

```shell
showmount -e <ip>
sudo mount -t nfs <ip>:/<share> ./mnt -o nolock
```

## 2. UID/GID impersonation

The server trusts the UID sent by the client. Create a local user with the same UID as a file owner to read or write it.

```shell
ls -n ./mnt                                # note the UID/GID
sudo useradd -u <uid> -M temp && sudo su temp
```

## 3. `no_root_squash` → root on the target

If the export has `no_root_squash`, files created as root on the client keep UID 0 on the server. Drop a SUID binary and run it from the target.

```shell
# on the client, inside the mounted share
cp /bin/bash ./bash && chmod +s ./bash
# on the target
./bash -p
```

## 4. Writable share → SSH key or cron

If the share is writable and maps to a home directory or a web root, write `authorized_keys` or a web shell.

```shell
mkdir -p ./mnt/.ssh && cp id_rsa.pub ./mnt/.ssh/authorized_keys
```

## 5. Sensitive data in exports

Common finds: `id_rsa`, `.bash_history`, `wp-config.php`, database dumps, backup archives, `shadow` copies.

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/111,2049 NFS/NFS|NFS]] — main note
- [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index|Index]]
