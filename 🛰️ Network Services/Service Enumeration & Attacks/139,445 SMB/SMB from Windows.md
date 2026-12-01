# SMB from Windows

## When

You have a shell on a Windows host (foothold, RDP, WinRM) and need to enumerate SMB from the inside: shares, users, sessions, policy, and reachable hosts.

## Shares and sessions

```cmd
net view \\<host> /all                     # shares on a remote host
net view /domain:<domain>                  # hosts in the domain
net use \\<host>\<share>                   # connect (prompts for creds)
net use \\<host>\<share> /user:<domain>\<user> <password>
net use                                    # current connections
net use \\<host>\<share> /delete           # disconnect
```

```powershell
Get-SmbShare                               # local shares
Get-SmbSession                             # active SMB sessions
Get-SmbConnection                          # outbound connections
Get-SmbMapping                             # mapped drives
```

## Users, groups and policy

```cmd
net user                                   # local users
net user <user> /domain                    # domain user details
net group "Domain Admins" /domain          # members of a domain group
net localgroup administrators              # local admins
net accounts /domain                       # password policy (lockout!)
```

```powershell
Get-LocalUser
Get-LocalGroupMember -Group Administrators
Get-ADUser -Filter * -Properties *         # needs RSAT / AD module
Get-ADGroupMember -Identity "Domain Admins"
```

## File access

```cmd
dir \\<host>\<share>                       # list share contents
copy \\<host>\<share>\<file> .             # download
copy <file> \\<host>\<share>\              # upload
```

```powershell
New-PSDrive -Name X -PSProvider FileSystem -Root \\<host>\<share> -Credential $cred
Get-ChildItem X:\ -Recurse
```

## Inspect an interesting binary

A `.exe` (or `.bat`, `.ps1`, `.config`) found on a share is often the intended way in: it holds hardcoded credentials, a service account, or a domain name.

```shell
# from Linux, after downloading it with smbclient/get or impacket-smbserver
file <file>
strings -e l <file>          # -e l = UTF-16LE: the flag that matters on Windows binaries
strings <file>               # ASCII / UTF-8, run both
```

> Full procedure — packed binaries, .NET decompiling, configs, and what to do with a hit: [[OSCP/TTP/🧩 Pre-exploitation/Binary Inspection/Binary Inspection|Binary Inspection]].

## Remote execution

```powershell
Invoke-Command -ComputerName <host> -ScriptBlock { whoami } -Credential $cred
```

```cmd
wmic /node:<host> process call create "cmd.exe /c whoami"
```

> For WMI specifics see [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/135 WMI/WMI|WMI]].

## SMB version and signing

```powershell
Get-SmbServerConfiguration | Select EnableSMB1Protocol, RequireSecuritySignature
Get-SmbClientConfiguration | Select RequireSecuritySignature
```

```cmd
reg query HKLM\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters /v SMB1
```

## Host discovery from Windows

```cmd
net view /domain:<domain>                  # domain hosts
arp -a                                     # local ARP cache
nbtstat -A <ip>                            # NetBIOS name of a host
```

```powershell
Test-NetConnection -ComputerName <host> -Port 445
Resolve-DnsName <host>
```

## Notes

- `net view` and `net use` need 445 reachable. If only 139 is open, the legacy NetBIOS session still works but is slower and often blocked.
- `net accounts /domain` before any spray: lockout policy decides how many attempts you can make.
- `Get-ADUser` / `Get-ADGroupMember` need the AD module (RSAT) or a domain-joined host with PowerShell remoting.
- Output of `net` commands is localized: on non-English systems the column headers differ.
- On a share, always download and `strings -e l` every small `.exe`/`.config`/`.txt`: hardcoded service-account passwords are a standard PG/OSCP path (Nagoya `ResetPassword.exe` → `svc_helpdesk`). Procedure: [[OSCP/TTP/🧩 Pre-exploitation/Binary Inspection/Binary Inspection|Binary Inspection]].

## Seen in

- **Nagoya** (PG AD) — `ResetPassword.exe` pulled from an SMB share; `strings -e l` leaked `svc_helpdesk` and its password. [[OSCP/Proving Grounds/Active Directory/Nagoya/recon/Initial Access|Initial Access]]
- **WEB02** (Challenge Lab 1 - MedTech) — internal SMB enumeration from the foothold, then `wmiexec` to FILES02. [[OSCP/Challange Labs/Challange 1 - MedTech/Information Gathering/External/192.168.X.121 WEB02/Lateral Movement|Lateral Movement]]

  ```shell
  proxychains nxc smb <range> -u '<domain>\<user>' -p <pass> --shares
  ```

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/SMB|SMB]] — main note (Linux side)
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/smbclient|smbclient]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/smbmap|smbmap]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/rpcclient|rpcclient]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/NetExec|NetExec]]
