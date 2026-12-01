# NFS — 111, 2049

## Goal

Exports, allowed clients, files. A mounted share is loot, not a detail.

## Enumeration

### Footprinting

```shell
nmap <ip> -p 111,2049 -sC -sV              # rpcinfo: exports, mountd, nfs_acl
nmap <ip> -p 111,2049 --script nfs*        # all nfs scripts (ls $(locate nmap/scripts) | grep nfs)
nmap <ip> -p 111,2049 -sU                  # UDP: rpcbind and nfs often listen there too
```

### Share enumeration

```shell
showmount -e <ip>                          # exported shares and allowed clients
rpcinfo -p <ip>                            # RPC programs and ports (mountd, nfs, nlockmgr)
```

### Mount share

```shell
sudo mount -t nfs <ip>:/<share> ./<local-dir> -o nolock
sudo mount -t nfs <ip>:/ ./<local-dir> -o nolock   # mount all exports
ls -l <local-dir>                          # names resolved via local /etc/passwd
ls -n <local-dir>                          # raw UIDs/GIDs
sudo umount <local-dir>
```

> `-o nolock` avoids the lock daemon, which is often filtered. If the mount hangs, try `-o nolock,vers=3`.

### Local configuration (after foothold)

```shell
cat /etc/exports                           # shares, options, allowed clients
```

## Attacks

Full list with commands: [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/111,2049 NFS/NFS Attacks|NFS Attacks]].

| # | Attack | Dedicated note |
|---|--------|----------------|
| 1 | Unauthenticated mount | — |
| 2 | UID/GID impersonation | — |
| 3 | `no_root_squash` → root | — |
| 4 | Writable share → SSH key or cron | — |
| 5 | Sensitive data in exports | — |

## Dangerous Settings

```shell
rw              # read and write permissions
insecure        # ports above 1024 will be used
nohide          # a filesystem mounted below an export is exported on its own
no_root_squash  # files created by root keep UID/GID 0
```

## Next

| Finding | Go to |
| --- | --- |
| Writable share | `authorized_keys`, cron, webshell |
| Credentials / keys | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index\|Password Attacks]] |
| `no_root_squash` | SUID binary → root |

## Seen in

- **Sorcerer** (PG Linux) — 111/tcp `rpcbind`, 2049/tcp `nfs_acl`, `mountd` on 34625. [[OSCP/Proving Grounds/Linux/Sorcerer/Port Scan|Port Scan]]

  ```shell
  showmount -e <ip>
  ```

- **AuthBy** (PG Windows) — 111/udp and 2049/udp `open|filtered`, no TCP NFS. [[OSCP/Proving Grounds/Windows/AuthBy/Port Scan|Port Scan]]

  ```shell
  nmap <ip> -p 111,2049 -sU
  ```

- **QuackerJack** (PG Linux) — 111/tcp `rpcbind` only, no NFS export. [[OSCP/Proving Grounds/Linux/QuackerJack/Port Scan|Port Scan]]

  ```shell
  rpcinfo -p <ip>
  ```

- **Snookums** (PG Linux) — 111/tcp `rpcbind` only, no NFS export. [[OSCP/Proving Grounds/Linux/Snookums/Port Scan|Port Scan]]

  ```shell
  rpcinfo -p <ip>
  ```
