# LDAPSearch.ps1

## When

You have a shell on a domain-joined Windows host, no PowerView, and you need to query AD with plain .NET classes.

## Goal

Run raw LDAP queries from PowerShell without uploading a framework: users, groups, computers, and the members of a specific group.

## Enumeration

### The function

Save as `LDAPSearch.ps1`, then load it. Dot-sourcing is the usual way:

```powershell
. .\LDAPSearch.ps1
```

> The dot at the start loads the function into the current session. Running `.\LDAPSearch.ps1` alone executes the file and the function disappears.

Alternative, if you prefer the module syntax:

```powershell
Import-Module .\LDAPSearch.ps1
```

> `Import-Module` works on a `.ps1` that contains only a function, but it can fail on a restrictive execution policy. In that case use the dot-sourcing form above, or start PowerShell with `-ep bypass`.

```powershell
function LDAPSearch {
    param (
        [string]$LDAPQuery
    )

    $PDC = [System.DirectoryServices.ActiveDirectory.Domain]::GetCurrentDomain().PdcRoleOwner.Name
    $DistinguishedName = ([adsi]'').distinguishedName

    $DirectoryEntry = New-Object System.DirectoryServices.DirectoryEntry("LDAP://$PDC/$DistinguishedName")

    $DirectorySearcher = New-Object System.DirectoryServices.DirectorySearcher($DirectoryEntry, $LDAPQuery)

    return $DirectorySearcher.FindAll()
}
```

> It resolves the PDC and the base DN at runtime, so it works on any domain-joined host without editing the script.

### Query values

`samAccountType` (decimal):

```text
805306368   user
805306369   machine
805306370   trust
268435456   group
536870912   alias
```

`objectClass`:

```text
user, computer, group, organizationalUnit, groupPolicyContainer, trustedDomain
```

## Attacks

### List users

```powershell
LDAPSearch -LDAPQuery "(samAccountType=805306368)"
```

```powershell
LDAPSearch -LDAPQuery "(samAccountType=805306368)" | select -ExpandProperty properties | select samaccountname,description,lastlogon
```

> The second form prints readable columns instead of raw objects. `description` often contains passwords.

### List computers

```powershell
LDAPSearch -LDAPQuery "(samAccountType=805306369)" | select -ExpandProperty properties | select name,operatingsystem
```

### List groups

```powershell
LDAPSearch -LDAPQuery "(objectCategory=group)" | select -ExpandProperty properties | select cn,description
```

### Members of every group

```powershell
foreach ($group in $(LDAPSearch -LDAPQuery "(objectCategory=group)")) {
    Write-Host "`nGroup:" $group.properties.cn
    $group.properties.member
}
```

> Prints each group with its members. Useful to spot nested groups and privileged memberships.

### Members of a specific group

```powershell
$group = LDAPSearch -LDAPQuery "(&(objectCategory=group)(cn=Domain Admins))"
$group.properties.member
```

> Replace `Domain Admins` with the group you want. The members are returned as distinguished names.

### Accounts with an SPN (Kerberoastable)

```powershell
LDAPSearch -LDAPQuery "(&(objectCategory=user)(servicePrincipalName=*))" | select -ExpandProperty properties | select samaccountname,serviceprincipalname
```

> Next: [[OSCP/TTP/🗄️ Active Directory/Credential Access/Kerberoasting|Kerberoasting]].

### Accounts without pre-authentication (AS-REP roastable)

```powershell
LDAPSearch -LDAPQuery "(&(objectCategory=user)(userAccountControl:1.2.840.113556.1.4.803:=4194304))" | select -ExpandProperty properties | select samaccountname
```

> `4194304` is `DONT_REQ_PREAUTH`. Next: [[AS-REP Roasting|AS-REP Roasting]].

## Next

| Finding | Go to |
| --- | --- |
| Account with an SPN | [[OSCP/TTP/🗄️ Active Directory/Credential Access/Kerberoasting\|Kerberoasting]] |
| Pre-auth disabled | [[AS-REP Roasting\|AS-REP Roasting]] |
| Password in `description` | try it on every host |
| Need more than LDAP | [[OSCP/TTP/🗄️ Active Directory/Enumeration/Index\|Enumeration]] |

## Related

- [[OSCP/TTP/🗄️ Active Directory/Enumeration/Index|Enumeration]]
- [[Powerview.ps1|Powerview.ps1]]
- [[Notes Theory|Notes Theory]]
