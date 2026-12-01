# enum4linux-ng

Python rewrite of `enum4linux` on top of Impacket. Same job, but works over SMB2/3, handles Kerberos and hashes, and exports YAML/JSON. **Default choice** on modern hosts.

## Quick run

```shell
enum4linux-ng -A <ip>                      # all: users, groups, shares, policy, OS, RID cycle
enum4linux-ng -A <ip> -C                   # + share contents
enum4linux-ng -A <ip> -u <user> -p <pass>  # authenticated
enum4linux-ng -A <ip> -u '' -p ''          # anonymous (null session)
```

> `-A` = "all simple enumeration". Add `-s` if the host only speaks SMB1.

## Individual checks

```shell
enum4linux-ng -U <ip>                      # users
enum4linux-ng -G <ip>                      # groups
enum4linux-ng -S <ip>                      # shares
enum4linux-ng -P <ip>                      # password policy (lockout!)
enum4linux-ng -O <ip>                      # OS / host info
enum4linux-ng -L <ip>                      # LDAP enumeration
enum4linux-ng -C <ip>                      # share contents
enum4linux-ng -r <ip>                      # RID cycling
enum4linux-ng -R 500-2000 <ip>             # custom RID range
```

## Options

```shell
enum4linux-ng -u <user> -p <pass> <ip>     # credentials
enum4linux-ng -u <user> -H <nthash> <ip>   # pass the hash
enum4linux-ng -k <ip>                      # Kerberos (needs KRB5CCNAME)
enum4linux-ng -d <domain> <ip>             # domain
enum4linux-ng -w <workgroup> <ip>          # workgroup
enum4linux-ng -s <ip>                      # force SMB1
enum4linux-ng -o <file> <ip>               # export (auto json/yaml from extension)
enum4linux-ng -f json <ip>                 # output format
enum4linux-ng -v <ip>                      # verbose
enum4linux-ng -t 30 <ip>                   # timeout (seconds)
```

## Reading the output

```text
[+] Server supports SMB2 and SMB3
[+] Session established
[+] Target OS: Windows Server 2019
[+] Domain: MEGACORP
[+] Users: 42
[+] Getting user list via SAMR
[+] Getting password policy
[+] Lockout threshold: 5
```

- `Session established` — anonymous or creds accepted; everything after is valid.
- `Lockout threshold` — **read before spraying**.
- `[+] Users: N` — full list follows; feed it to `nxc smb --pass-pol` / spraying.

## enum4linux vs enum4linux-ng

| | enum4linux | enum4linux-ng |
|---|---|---|
| Language | Perl | Python (Impacket) |
| SMB2/3 | weak | native |
| Pass the Hash | no | `-H` |
| Kerberos | partial | `-k` |
| Export | text log | YAML / JSON |
| Speed | slow | faster |

## Common errors

- `Connection refused` — 445 closed.
- `SMB1 not supported` — drop `-s`, the tool auto-negotiates SMB2/3.
- Nothing enumerated but `smbclient -L` works — anonymous disabled; retry with creds.

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/SMB|SMB]] — main note
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Attacks/SMB Attacks|SMB Attacks]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/enum4linux|enum4linux]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/rpcclient|rpcclient]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/NetExec|NetExec (nxc)]]
