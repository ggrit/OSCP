# SMB — 139/445

## Goal

Shares, users, policy, files, version. A listable share is loot, not a detail.

## Enumeration

### Footprinting

```shell
nmap <ip> -p 139,445 -sV -sC              # version, signing, OS, hostname
nmap <ip> -p 139,445 --script smb*        # all smb scripts (ls $(locate nmap/scripts) | grep smb)
```

### Share enumeration

```shell
smbclient -L //<ip> -U <user>             # list shares as a user
smbclient //<ip>/<share> -U <user>        # connect to a share
smbclient -N -L //<ip>/                   # anonymous (null session)
smbclient -N //<ip>/<share>               # anonymous connect
smbclient -p <port> -L //<ip>/ -U <user> --password=<password>

smbmap -H <ip>                            # shares and permissions
smbmap -H <ip> -u '' -p ''                # anonymous
smbmap -H <ip> -r <share>                 # recursive listing
smbmap -H <ip> --download "<share>\<file>"
smbmap -H <ip> --upload <file> "<share>\<file>"

nxc smb <ip> -u '' -p '' --shares         # anonymous share list
nxc smb <ip> -u <user> -p <pass> --shares
```

### User and group enumeration

```shell
rpcclient -U "" -N <ip>                   # anonymous (can still enum users)
rpcclient -U "" <ip>                      
rpcclient -U <user> <ip>
```

```text
srvinfo                  # server information
enumdomains              # all domains in the network
querydominfo             # domain, server and user info
netshareenumall          # all available shares
netsharegetinfo <share>  # info about a specific share
enumdomusers             # all domain users
queryuser <RID>          # info about a specific user
querygroup <group_rid>   # info about a group
```

```shell
nxc smb <ip> -u '' -p '' --users          # domain users
nxc smb <ip> -u '' -p '' --groups         # domain groups
nxc smb <ip> -u '' -p '' --rid-brute 4000 # brute force RIDs
nxc smb <ip> -u '' -p '' --pass-pol       # password policy (lockout!)
nxc smb <ip> -u '' -p '' --loggedon-users # who is logged on
nxc smb <ip> -u '' -p '' --sessions       # active sessions
nxc smb <ip> -u '' -p '' --local-groups   # local groups
nxc smb <ip> -u '' -p '' --computers      # computer accounts
```

### Host and policy enumeration

```shell
nxc smb <ip>                              # hostname, domain, OS, signing
nxc smb <ip> -u '' -p '' --gen-relay-list <targets.txt>   # hosts without signing
nxc smb <ip> -u '' -p '' --shares --users --groups --pass-pol   # one shot
enum4linux -a <ip>                        # users, groups, shares, policy (Perl, legacy)
enum4linux-ng -A <ip>                     # same, SMB2/3 + JSON/YAML export
enum4linux-ng -A <ip> -C                  # + share contents
enum4linux-ng -A <ip> -u <user> -p <pass> # authenticated (also -H <nthash>)
nbtscan -r <ip>/24                        # NetBIOS names on the subnet
```

### Brute force user RIDs

```shell
for i in $(seq 500 1100); do rpcclient -N -U "" <ip> -c "queryuser 0x$(printf '%x\n' $i)" | grep "User Name\|user_rid\|group_rid" && echo ""; done
impacket-samrdump <ip>
nxc smb <ip> -u '' -p '' --rid-brute 4000
```

### Local configuration (after foothold)

```shell
cat /etc/samba/smb.conf | grep -v "#\|\;"
```

## Attacks

Full list with commands: [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Attacks/SMB Attacks|SMB Attacks]].

| # | Attack | Dedicated note |
|---|--------|----------------|
| 1 | Anonymous access (null session) | — |
| 2 | Readable share → credentials (binary / config) | [[OSCP/TTP/🧩 Pre-exploitation/Binary Inspection/Binary Inspection\|Binary Inspection]] |
| 3 | Writable share → webshell | — |
| 4 | Password spraying | [[Password Spraying\|Password Spraying]] |
| 5 | Pass the Hash | [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/Pass the Hash\|Pass the Hash]] |
| 6 | Remote command execution | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Attacks/SMB Remote Execution\|SMB Remote Execution]] |
| 7 | SAM dump | [[DCSync\|DCSync]] (domain) |
| 8 | Forced authentication / NTLM relay (incl. URI attack) | [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/NTLM Relay\|NTLM Relay]] |
| 9 | MS17-010 (EternalBlue) | — |

## Dangerous Settings

```shell
browseable = yes        # allow listing shares
read only = no          # allow creation and modification of files
writable = yes          # allow users to create and modify files
guest ok = yes          # allow connecting without a password
enable privileges = yes # honor privileges assigned to specific SID
create mask = 0777      # permissions for newly created files
directory mask = 0777   # permissions for newly created directories
logon script = script.sh # script executed at user login
magic script = script.sh # script executed when the magic script is closed
magic output = script.out # where the magic script output is stored
```

## Common Vulnerabilities

| Vulnerability | Version                    | Check                           | Exploit                                   |
| ------------- | -------------------------- | ------------------------------- | ----------------------------------------- |
| MS17-010      | Windows Server 2008 - 2016 | nmap --script smb-vuln-ms17-010 | msf: exploit(windows/smb/ms17_010_psexec) |

## From Windows

See [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/SMB from Windows|SMB from Windows]] — `net view`, `net use`, `net accounts`, `Get-Smb*`, `Invoke-Command`.

## Next

| Finding | Go to |
| --- | --- |
| Readable `.exe` / `.config` on a share | [[OSCP/TTP/🧩 Pre-exploitation/Binary Inspection/Binary Inspection\|Binary Inspection]] |
| Writable share | webshell / [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Attacks/SMB Attacks\|SMB Attacks]] |
| Creds / hashes | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/5985,5986 WinRM/WinRM\|WinRM]] · [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/Pass the Hash\|Pass the Hash]] |
| Enumerated users | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index\|Password Attacks]] |
| SMBv1 / MS17-010 | only if the version says so — not the OSCP+ default |

## Seen in

- **Bratarina** (PG Linux) — anonymous SMB, `backups` share with `passwd.bak` → usernames. [[OSCP/Proving Grounds/Linux/Bratarina/Enumeration|Enumeration]]

  ```shell
  smbclient -N -L //<ip>/
  smbclient -N //<ip>/backups
  ```

- **Shenzi** (PG Windows) — anonymous SMB, `Shenzi` share with `passwords.txt` → WordPress creds. [[OSCP/Proving Grounds/Windows/Shenzi/Recon|Recon]]

  ```shell
  smbclient -N //<ip>/Shenzi
  ```

- **EXTERNAL** (Challenge Lab 2 - Relia) — anonymous SMB, `transfer` share with `web.config` → DNN DB credentials. [[OSCP/Challange Labs/Challange 2 - Relia/Penetration Test/External/192.168.X.248 EXTERNAL/Recon/Initial Access|Initial Access]]

  ```shell
  smbclient -N -L //<ip>/
  ```

- **WEB02** (Challenge Lab 1 - MedTech) — authenticated SMB across the internal range, then `wmiexec` to FILES02. [[OSCP/Challange Labs/Challange 1 - MedTech/Information Gathering/External/192.168.X.121 WEB02/Lateral Movement|Lateral Movement]]

  ```shell
  proxychains nxc smb <range> -u '<domain>\<user>' -p <pass> --shares
  ```

## Tool: [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/smbclient|smbclient]] · [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/smbmap|smbmap]] · [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/rpcclient|rpcclient]] · [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/enum4linux|enum4linux]] · [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/enum4linux-ng|enum4linux-ng]] · [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/NetExec|NetExec (nxc)]] · [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/Impacket Tools|Impacket Tools]] · [[Responder|Responder]] · [[ntlmrelayx|ntlmrelayx]]
