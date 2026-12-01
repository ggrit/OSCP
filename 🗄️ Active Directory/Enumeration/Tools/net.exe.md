# net.exe

List users, groups, computers, shares and sessions of the domain, and read the details of a single object.

## Enumeration

### Domain users

```cmd
net user /domain
net user <user> /domain
```

> The first lists every domain user, the second shows one account: groups, last logon, password expiry, account flags.

### Domain groups

```cmd
net group /domain
net group "<group>" /domain
```

> The second lists the members of the group. `Domain Admins`, `Enterprise Admins` and `Domain Controllers` are the ones worth checking first.

### Domain computers

```cmd
net group "Domain Computers" /domain
```

> Lists the machine accounts. For a full list with operating systems, use `Get-NetComputer` or `nxc ldap --computers`.

### Local groups on the host

```cmd
net localgroup
net localgroup administrators
net localgroup "Remote Management Users"
```

> `administrators` tells you who is local admin on this host. `Remote Management Users` tells you who can use WinRM.

### Shares

```cmd
net share
net view \\<host>
```

> `net share` lists the shares of the local host, `net view` the shares of a remote one. `ADMIN$`, `C$` and `IPC$` are the default administrative shares.

### Sessions and logged-on users

```cmd
net session
```

> Shows the sessions to the local host. For who is logged on, use `PsLoggedOn` or `nxc smb --sessions`.

### Password policy

```cmd
net accounts
net accounts /domain
```

> `net accounts /domain` gives the lockout threshold and duration: check it before any spray.

## Attacks

### Add a user to a group

```cmd
net group "<group>" <user> /add /domain
net group "<group>" <user> /del /domain
```

> Needs the right to modify the group. Useful after `AddMember` in BloodHound. `/del` removes the membership — the cleanup step after you have used the access.

### Change a password

```cmd
net user <user> <newpass> /domain
```

> Needs `ForceChangePassword` or `GenericAll` on the target, or Domain Admin.

### Map a share

```cmd
net use \\<host>\<share>
net use \\<host>\<share> /user:<domain>\<user> <pass>
```

> Mounts a share with different credentials. Useful to test a credential without a full shell.

## Next

| Finding | Go to |
| --- | --- |
| Group members | check for nested groups and privileged accounts |
| Local admin on the host | dump LSASS, then move again |
| Share with files | read it, look for credentials |
| Password policy | spray within the lockout threshold |
| Need more detail | [[OSCP/TTP/🗄️ Active Directory/Enumeration/Index\|Enumeration]] |

## Related

- [[OSCP/TTP/🗄️ Active Directory/Enumeration/Index|Enumeration]]
- [[Powerview.ps1|Powerview.ps1]]
- [[LDAPSearch.ps1|LDAPSearch.ps1]]
