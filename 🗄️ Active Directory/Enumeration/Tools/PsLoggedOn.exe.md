# PsLoggedOn

## When

You have a shell on a Windows host and need to know who is logged on to a machine, locally or through a share.

## Goal

Find a privileged user's session on a host, then dump LSASS there and reuse the credentials.

## Enumeration

```cmd
.\PsLoggedOn.exe \\<ip>
.\PsLoggedOn.exe -accepteula \\<ip>
```

> `-accepteula` skips the EULA prompt, which otherwise blocks a non-interactive shell.

```cmd
.\PsLoggedOn.exe \\<hostname>
```

> Use the hostname when possible: the tool reads the remote registry, and the IP can resolve to a different name.

## False positives

```text
Remote Registry service not running   → "Users logged on locally" is empty or wrong
Access denied                          → you are not local admin on the target
Only "NT AUTHORITY\SYSTEM"             → no interactive user, nothing to steal
```

> The tool reads `HKU` through the Remote Registry service. If that service is stopped, the result is incomplete, not empty. Always cross-check with `nxc smb <ip> --sessions` or `Get-NetSession`.

## Next

| Finding | Go to |
| --- | --- |
| Domain Admin session | [[OSCP/TTP/🗄️ Active Directory/Credential Access/LSASS\|LSASS]] dump |
| Local admin session | dump LSASS, reuse the hash |
| No session | try another host, or wait for a logon |
| Need a domain-wide view | `Find-DomainUserLocation` in [[Powerview.ps1\|Powerview.ps1]] |

## Related

- [[OSCP/TTP/🗄️ Active Directory/Enumeration/Index|Enumeration]]
- [[Powerview.ps1|Powerview.ps1]]
- [[OSCP/TTP/🗄️ Active Directory/Credential Access/LSASS|LSASS]]
