# smbclient

## Share enumeration

```shell
smbclient -L //<ip> -U <user>             # list shares as a user
smbclient -N -L //<ip>                    # anonymous (null session)
smbclient -L //<ip> -U <user> -p <port>   # non-standard port
```

## Connect to a share

```shell
smbclient //<ip>/<share> -U <user>        # prompts for password
smbclient //<ip>/<share> -U <domain>/<user>%<password>
smbclient -N //<ip>/<share>               # anonymous
smbclient //<ip>/<share> -U <user> --password=<password>
```

## Commands inside the share

```text
ls                  # list files
cd <dir>            # change directory
pwd                 # current remote directory
get <file>          # download
mget <pattern>      # download multiple
put <file>          # upload
mput <pattern>      # upload multiple
mkdir <dir>         # create directory
rm <file>           # delete file
recurse ON          # enable recursion for mget/mput
prompt OFF          # no confirmation for mget/mput
!<cmd>              # run a local command
help                # list all commands
exit                # quit
```

## Useful one-liners

```shell
smbclient //<ip>/<share> -U <user> -c "ls"                 # run a command and exit
smbclient //<ip>/<share> -U <user> -c "get <file>"
smbclient //<ip>/<share> -U <user> -c "recurse ON; mget *" # download everything
```

## Pass the Hash

```shell
smbclient //<ip>/<share> -U <user> --pw-nt-hash <nthash>
```

## Common errors

- `NT_STATUS_LOGON_FAILURE` — wrong credentials or anonymous disabled.
- `NT_STATUS_ACCESS_DENIED` — share exists but you lack permission.
- `NT_STATUS_BAD_NETWORK_NAME` — share does not exist.
- `protocol negotiation failed` — try `-m SMB2` or `-m NT1` (SMBv1).

> Downloaded a `.exe` or `.config`? Read it before running anything: [[OSCP/TTP/🧩 Pre-exploitation/Binary Inspection/Binary Inspection|Binary Inspection]].

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/SMB|SMB]] — main note
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Attacks/SMB Attacks|SMB Attacks]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/smbmap|smbmap]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/rpcclient|rpcclient]]
