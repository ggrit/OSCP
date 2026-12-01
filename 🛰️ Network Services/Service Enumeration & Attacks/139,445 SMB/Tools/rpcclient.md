# rpcclient

## Login

```shell
rpcclient -U <user> <ip>                 # authenticated (prompts for password)
rpcclient -U <domain>/<user>%<password> <ip>
rpcclient -U "" <ip>                     # anonymous (null session)
rpcclient -U'%' <ip>                     # anonymous, alternative syntax
```

> `rpcclient` speaks MS-RPC over SMB (445). Anonymous sessions still work on many hosts and DCs.

## Enumeration

```text
srvinfo                  # server information
enumdomains              # all domains in the network
querydominfo             # domain, server and user info
netshareenumall          # all available shares
netsharegetinfo <share>  # info about a specific share
enumdomusers             # all domain users
enumdomgroups            # all domain groups
queryuser <RID>          # info about a specific user
querygroup <RID>         # info about a specific group
querygroupmem <RID>      # members of a group
queryusergroups <RID>    # groups of a user
querydispinfo            # users with description field
getdompwinfo             # password policy (lockout!)
```

## One-shot commands

Instead of an interactive session, run a single command with `-c`:

```shell
rpcclient -U "" <ip> -c "enumdomusers"
rpcclient -U "" <ip> -c "queryuser 0x3e8"
rpcclient -U "" <ip> -c "getdompwinfo"
```

> When the target is a DC, add `-W <domain>` (or use `-U <domain>/<user>%<pass>`) so the queries hit the right domain.

## Most useful on the exam

Authenticated write/abuse operations. These need valid credentials with enough rights (often domain admin or an account with delegated rights).

```shell
# Change a user's password (needs rights over the account, e.g. DA/reset password delegation)
rpcclient -U '<domain>/<user>%<password>' <ip> -c 'setuserinfo2 <target_user> 23 <NewPassword!123>'

# Or interactively, then:
setuserinfo2 <target_user> 23 <NewPassword!123>
```

> `23` is the `UserInfo` level for `UserInfo23`, which carries `userPassword`. It works as a password **reset** (no need to know the old one) if you have the rights — the classic way to take over a user found in `enumdomusers`. It also works over `smbpasswd`-style flows on the DC.

```shell
# Create a new domain user (domain admin only)
rpcclient -U '<domain>/<user>%<password>' <ip> -c 'createdomuser <newuser>'
# then set its password
rpcclient -U '<domain>/<user>%<password>' <ip> -c 'setuserinfo2 <newuser> 23 <NewPassword!123>'
# and add it to a group (Domain Admins = RID 512)
rpcclient -U '<domain>/<user>%<password>' <ip> -c 'addusertogroup <newuser_rid> 512'
```

```shell
# Query / change account properties
setuserinfo <user> <level> <value>   # low level info (e.g. 2 = description)
queryuser <user>                     # confirm the change
queryusergroups <RID>                # confirm group membership
```

```text
lookupnames <user>           # resolve name -> SID (useful to get the RID)
lookupsids <SID>             # resolve SID -> name (from BloodHound/SIDs)
lsaquery                     # domain SID
getusrdompwinfo <RID>        # per-user password policy
enumprivs                    # privileges available in the session
getusername                  # current user context
```

> `lsaquery` is the cheap way to confirm the session is actually talking to the DC's domain before moving on to password resets.

> `lsaquery`, `getsid`, `queryuser` on protected accounts and `enumprivs` are the quick checks that tell you whether you really have elevated rights over RPC before spending time on `secretsdump`.

## Brute force RIDs

```shell
for i in $(seq 500 1100); do rpcclient -N -U "" <ip> -c "queryuser 0x$(printf '%x\n' $i)" | grep "User Name\|user_rid\|group_rid" && echo ""; done
```

> Faster alternative: `nxc smb <ip> -u '' -p '' --rid-brute 4000`.

## Common errors

- `NT_STATUS_LOGON_FAILURE` — wrong credentials or anonymous disabled.
- `NT_STATUS_ACCESS_DENIED` — session works but the query needs higher rights.
- `NT_STATUS_CONNECTION_REFUSED` — 445 closed or SMB blocked.
- `NT_STATUS_PASSWORD_RESTRICTION` — new password violates the policy (`getdompwinfo`); try longer / more complex.

> `setuserinfo2` fails on DCs with `NT_STATUS_ACCESS_DENIED` when the session lacks the *Reset Password* right on the target OU — in that case use `net rpc password <user> <newpass> -U '<domain>/<user>%<pass>' -S <ip>` or `nxc smb <ip> -u <user> -p <pass> -M chpasswd -o USER=<target> NEWPASS=<newpass>`.

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/SMB|SMB]] — main note
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Attacks/SMB Attacks|SMB Attacks]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/NetExec|NetExec (nxc)]]
