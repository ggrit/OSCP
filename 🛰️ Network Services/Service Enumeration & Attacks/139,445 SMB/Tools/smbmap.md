# smbmap

## Enumeration

```shell
smbmap -H <ip>                            # shares and permissions
smbmap -H <ip> -u guest -p ""             # anonymous (guest)
smbmap -H <ip> -u '' -p ''                # anonymous (null session)
smbmap -H <ip> -u <user> -p <password>
smbmap -H <ip> -u <domain>/<user> -p <password>
```

## Recursive listing

```shell
smbmap -H <ip> -u <user> -p <pass> -r <share>     # list a share
smbmap -H <ip> -u <user> -p <pass> -R <share>     # recursive
smbmap -H <ip> -u <user> -p <pass> -r <share> -A  # show file details
```

## Download and upload

```shell
smbmap -H <ip> -u <user> -p <pass> --download "<share>\<file>"
smbmap -H <ip> -u <user> -p <pass> --upload <file> "<share>\<file>"
```

> A downloaded `.exe` / `.config` / `.txt` usually holds the credentials you need: [[OSCP/TTP/🧩 Pre-exploitation/Binary Inspection/Binary Inspection|Binary Inspection]].

## Pass the Hash

```shell
smbmap -H <ip> -u <user> --hash <nthash>
```

## Other options

```shell
smbmap -H <ip> -u <user> -p <pass> -d <domain>    # domain
smbmap -H <ip> -u <user> -p <pass> -P <port>      # non-standard port
smbmap -H <ip> -u <user> -p <pass> --no-banner
```

## Reading the output

```text
Disk      Permissions   Comment
----      -----------   -------
ADMIN$    NO ACCESS     Remote Admin
C$        NO ACCESS     Default share
IPC$      READ ONLY     Remote IPC
transfer  READ, WRITE
```

- `READ` — you can list and download.
- `WRITE` — you can upload (webshell, payload).
- `NO ACCESS` — share exists but you have no rights.

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/SMB|SMB]] — main note
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Attacks/SMB Attacks|SMB Attacks]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/smbclient|smbclient]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/rpcclient|rpcclient]]
