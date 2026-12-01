# WinRM

## When

Port **5985** (HTTP) or **5986** (HTTPS) is open and you have credentials for a user allowed to use WinRM on the target.

## Goal

Get an interactive shell or run commands on the remote host over WinRM.

## How it works

WinRM is the Windows remote management service: it exchanges XML messages over HTTP/HTTPS (SOAP), using the WS-Management protocol. It is the transport behind PowerShell Remoting.

```text
5985  HTTP
5986  HTTPS
```

### Who can use it

```text
Local Administrator on the target        → yes
Member of "Remote Management Users"      → yes
Any other domain user                    → no
```

> Membership is per host. A Domain Admin is not automatically allowed unless they are local admin there.

## Attacks

### 1. evil-winrm (from Kali)

```shell
evil-winrm -i <ip> -u <user> -p '<pass>'
evil-winrm -i <ip> -u <user> -H <ntlm>
```

> Interactive PowerShell with file upload/download (`upload`, `download`), and `-e` to load PowerShell scripts. The most comfortable option from Kali.

```shell
evil-winrm -i <ip> -u <user> -p '<pass>' -s /path/to/scripts
```

> `-s` adds a local directory to the PowerShell path, so you can run your scripts by name.

### 2. NetExec

```shell
nxc winrm <ip> -u <user> -p '<pass>'
nxc winrm <ip> -u <user> -H <ntlm> -x "whoami"
```

> `(Pwn3d!)` confirms the user can use WinRM. `-x` runs cmd, `-X` runs PowerShell.

### 3. winrs (from a Windows host)

```cmd
winrs -r:<target> -u:<domain>\<user> -p:<pass> "whoami"
```

> One command, no interactive session. Use the hostname for Kerberos, the IP for NTLM.

### 4. PowerShell Remoting (from a Windows host)

```powershell
$username = '<domain>\<user>'
$password = '<pass>'
$secureString = ConvertTo-SecureString $password -AsPlaintext -Force
$credential = New-Object System.Management.Automation.PSCredential $username, $secureString

New-PSSession -ComputerName <target> -Credential $credential
Enter-PSSession -Session (Get-PSSession)
```

> `New-PSSession` creates the session, `Enter-PSSession` attaches to it. Without `-Credential` it uses your current user.

```powershell
Invoke-Command -ComputerName <target> -Credential $credential -ScriptBlock { whoami }
```

> Runs one command without an interactive session.

### 5. With a Kerberos ticket

```powershell
Enter-PSSession -ComputerName <host>.<domain>
```

> After `kerberos::ptt` or `Rubeus ptt`, no credential is needed. Use the **hostname**: with an IP, Windows falls back to NTLM and the ticket is ignored.

## Common mistakes

```text
Access denied with valid creds   → user not in Remote Management Users or local admin
5985 filtered                    → WinRM not enabled; use SMB or WMI instead
Kerberos ticket ignored          → connected by IP instead of hostname
evil-winrm fails, nxc works      → wrong auth type; try -H with the hash
```

## Next

| Finding | Go to |
| --- | --- |
| Shell on the host | enumerate, then dump LSASS |
| WinRM blocked | [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/WMI\|WMI]] or [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/DCOM\|DCOM]] |
| Need a hash | [[OSCP/TTP/🗄️ Active Directory/Credential Access/LSASS\|LSASS]] |
| Have a ticket | [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/Pass The Ticket\|Pass The Ticket]] |

## Related

- [[OSCP/TTP/🔐 Post-exploitation/Privilege Escalation/Windows/Tools/evil-winrm|evil-winrm]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/5985,5986 WinRM/WinRM|WinRM — service enumeration]]
- [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/WMI|WMI]]
- [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/DCOM|DCOM]]
- [[OSCP/TTP/🗄️ Active Directory/Playbook|Assumed Breach]]
