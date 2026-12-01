# Bloodhound

## When

You have domain credentials and need the shortest path to Domain Admin. BloodHound collects the domain graph and shows which edges you can abuse.

## Goal

Collect the data, load it in BloodHound, mark what you own, and read the shortest path to a privileged account.

## Collection

### From Kali (preferred)

```shell
bloodhound-python -d <domain> -u <user> -p '<pass>' -ns <dc-ip> -c All
```

> `-ns` must point at the **DC**, not at a target host: this is the most common reason for an empty graph. The command writes a ZIP in the current directory.

```shell
bloodhound-python -d <domain> -u <user> -p '<pass>' -ns <dc-ip> -c All --zip
```

> `--zip` produces a single archive ready to upload. Without it you get several JSON files.

### From the target (SharpHound)

```powershell
Get-Help Invoke-BloodHound
Invoke-BloodHound -CollectionMethod All -OutputDirectory <path> -OutputPrefix "audit"
```

> Use it when `bloodhound-python` is blocked or when you need a session from inside the domain. `-CollectionMethod All` includes sessions and ACLs; `-Loop` keeps collecting in the background.

> Full SharpHound reference: [[OSCP/TTP/🗄️ Active Directory/Enumeration/Tools/SharpHound|SharpHound]].

### Do not re-collect everything

- **One full collection at the start** with `bloodhound-python -c All --zip`. Users, groups, computers, ACLs, GPOs and trusts come from the DC: SharpHound would return the same graph.
- **Do not repeat the full collection** after getting a shell on a host. It costs 10–20 minutes and adds nothing.
- **Mark every new host as Owned.** That, not a new collection, is what makes new paths appear.

**Re-collect only sessions**, and only when you need them:

```powershell
Invoke-BloodHound -CollectionMethod Session
```

```shell
nxc smb <ip> -u <user> -p '<pass>' --sessions
```

> Sessions are dynamic: a Domain Admin who logs on after your first collection is not in the old graph. This is the only part worth refreshing.

> SharpHound full collection is worth it only when `bloodhound-python` returned no sessions (RPC filtered), or when the host sees a subnet Kali cannot reach.

## Load and use

```shell
sudo neo4j start
bloodhound
```

> Neo4j is the graph database behind BloodHound. The default credentials are `neo4j:neo4j` on `http://localhost:7474`; change them on first login.

```text
Upload Data → select the ZIP → wait for the import
```

### Mark as Owned

```text
Right-click the user or computer → Mark as Owned
```

> Mark your initial user and every host where you have local admin. BloodHound only computes shortest paths **from owned objects**: without this the graph looks empty of routes.

### Built-in queries

- **Shortest Paths to Domain Admins from Owned Principals**
- Find Workstations where Domain Users can RDP
- Find Servers where Domain Users can RDP
- Find Computers where Domain Users are Local Admin
- Find Principals with DCSync Rights

> Start from the first one. The others answer specific questions once you have a foothold.

### Custom queries (Cypher)

```text
MATCH (m:Computer) RETURN m
MATCH (m:User) RETURN m
MATCH p = (c:Computer)-[:HasSession]->(m:User) RETURN p
```

> The third query shows active sessions: a Domain Admin session on a workstation is a direct path.

## Reset the admin password

```shell
sudo bloodhound-stop
sudo env bhe_recreate_default_admin=true bloodhound-start
```

> Only needed when you cannot log in to the BloodHound interface. It recreates the default admin account.

## Next

| Finding | Go to |
| --- | --- |
| `Kerberoastable` | [[OSCP/TTP/🗄️ Active Directory/Credential Access/Kerberoasting\|Kerberoasting]] |
| `AS-REP Roastable` | [[AS-REP Roasting\|AS-REP Roasting]] |
| `DCSync` rights | [[DCSync\|DCSync]] |
| `HasSession` of a privileged user | [[OSCP/TTP/🗄️ Active Directory/Credential Access/LSASS\|LSASS]] dump |
| Full playbook | [[OSCP/TTP/🗄️ Active Directory/Playbook\|Assumed Breach]] |

## Related

- [[OSCP/TTP/🗄️ Active Directory/Enumeration/Tools/SharpHound|SharpHound]]
- [[OSCP/TTP/🗄️ Active Directory/Enumeration/Index|Enumeration]]
- [[OSCP/TTP/🗄️ Active Directory/Playbook|Assumed Breach]]
