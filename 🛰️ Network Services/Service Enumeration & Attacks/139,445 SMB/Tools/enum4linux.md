# enum4linux

Perl wrapper around `smbclient`, `rpcclient`, `net` and `nmblookup`. One command → users, groups, shares, password policy, OS info. Legacy but still installed everywhere; prefer [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/enum4linux-ng|enum4linux-ng]] when available.

## Quick run

```shell
enum4linux <ip>                            # default: users, shares, groups, policy, OS
enum4linux -a <ip>                         # "all" — same as above plus nmblookup/RID cycling
enum4linux -a <ip> -u <user> -p <pass>     # authenticated
enum4linux -a <ip> -u '' -p ''             # anonymous (null session)
```

## Individual checks

```shell
enum4linux -U <ip>                         # users (RID cycling)
enum4linux -G <ip>                         # groups and members
enum4linux -S <ip>                         # shares
enum4linux -P <ip>                         # password policy (lockout!)
enum4linux -o <ip>                         # OS information
enum4linux -n <ip>                         # NetBIOS name
enum4linux -r <ip>                         # RID cycling (default 500-1100)
enum4linux -R 500-2000 <ip>                # custom RID range
```

## Options

```shell
enum4linux -u <user> -p <pass> <ip>        # credentials
enum4linux -d <domain> <ip>                # domain / workgroup
enum4linux -k <user> <ip>                  # Kerberos auth
enum4linux -w <workgroup> <ip>             # workgroup
enum4linux -v <ip>                         # verbose
enum4linux -l <file> <ip>                  # log to file
enum4linux -M <ip>                         # group members (via rpcclient)
```

## Reading the output

```text
[+] Server 10.10.10.10 allows sessions using username '', password ''
[+] Domain: WORKGROUP
[+] Getting domain SID for 10.10.10.10
[+] Enumerating users using SID S-1-5-21-... and logon username '', password ''
user:[Administrator] rid:[0x1f4]
user:[guest] rid:[0x1f5]
```

- `allows sessions using username ''` — null session, everything below is free.
- `rid:[0x...]` — RID, useful for `rpcclient queryuser <RID>` and SPN/kerberoast targeting.
- `Password Info for Domain` — lockout threshold: **check before spraying**.

## Common errors

- `NT_STATUS_LOGON_FAILURE` — anonymous disabled, retry with credentials.
- Only `[+]` lines with nothing after — SMB1 disabled; use `enum4linux-ng` (it handles SMB2/3 better).

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/SMB|SMB]] — main note
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Attacks/SMB Attacks|SMB Attacks]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/rpcclient|rpcclient]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/smbclient|smbclient]]
