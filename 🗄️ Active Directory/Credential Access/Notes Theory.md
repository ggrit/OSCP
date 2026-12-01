# Notes Theory

## When

You need to understand *why* an AD attack works, or you are stuck and the commands are not enough. This is the reference note, not the playbook.

> The playbook is [[OSCP/TTP/🗄️ Active Directory/Playbook|Assumed Breach]]. This note explains the mechanisms behind it.

## Theory to attack

| Mechanism | What it enables |
| --- | --- |
| NTLM challenge-response | [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/Pass the Hash\|pass-the-hash]], [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/NTLM Relay\|relay]] |
| Kerberos TGT encrypted with `krbtgt` | Golden Ticket |
| Kerberos TGS encrypted with the service hash | Kerberoasting, Silver Ticket |
| AS-REP returned without pre-auth | AS-REP Roasting |
| Service trusts the PAC in the ticket | Silver Ticket, no DC contact |
| DRS replication API | DCSync |
| LSASS holds hashes and tickets | credential dumping |
| ACLs on AD objects | GenericAll, WriteDACL, ForceChangePassword |
| Certificates issued by a CA | ADCS abuse, Shadow Credentials |

## NTLM authentication

The client authenticates to the server by **IP address**, not by hostname.

1. Client computes the `NTLM hash` of the password.
2. Client sends the `username` to the application server.
3. Server sends a `nonce` (challenge).
4. Client sends the `response`: the nonce encrypted with the NTLM hash.
5. Server forwards `response`, `username` and `nonce` to the DC.
6. DC encrypts the nonce with the user's NTLM hash and compares it to the response.
7. Authentication approved.

> The password never crosses the network, only the hash-derived response. That is why **pass-the-hash** works: the server cannot tell a hash from a password.

> NTLM is used when you connect by IP. Kerberos needs a hostname: this is why a ticket is ignored when the target is written as an IP.

## Kerberos authentication

A ticket system. The client talks to the **KDC** on the DC, not to the application server.

### 1. Logon: `AS-REQ` / `AS-REP`

**`AS-REQ`** (client → DC): a timestamp encrypted with a key derived from the user's password.

**`AS-REP`** (DC → client): a **session key** and a **TGT**.

```text
Session key   encrypted with the user's hash
TGT           user info, domain, timestamp, client IP, session key
              encrypted with the krbtgt NTLM hash
```

> If pre-authentication is disabled, the DC returns the `AS-REP` without the `AS-REQ` proof: that is **AS-REP Roasting**. The AS-REP is encrypted with the user's hash, so it can be cracked offline.

### 2. Resource access: `TGS-REQ` / `TGS-REP`

**`TGS-REQ`** (client → DC): username and timestamp encrypted with the session key, the resource name, and the encrypted TGT.

The KDC then:

1. decrypts the TGT with the secret key only it knows;
2. extracts the session key and uses it to decrypt username and timestamp;
3. checks that the TGT timestamp is valid, that the username matches the TGT, and that the client IP matches.

**`TGS-REP`** (DC → client) contains three parts:

```text
1. service name            encrypted with the session key from the TGT
2. session key for the service   encrypted with the session key from the TGT
3. service ticket          username, group membership, session key
                           encrypted with the SERVICE ACCOUNT password hash
```

> The service ticket is encrypted with the service account hash. That is **Kerberoasting**: request a TGS for an SPN and crack it offline.

> It is also the **Silver Ticket**: with the service hash you can forge that ticket yourself, with any group membership, and the service accepts it without asking the DC.

### 3. Application access: `AP-REQ`

**`AP-REQ`** (client → application): username and timestamp encrypted with the session key, plus the service ticket.

The application:

1. decrypts the service ticket with the service account hash;
2. extracts username and session key;
3. decrypts the username from the `AP-REQ` with that session key;
4. accepts the request if the two usernames match, then applies permissions from the group memberships in the ticket.

> The service trusts the group memberships written in the ticket. That is why a forged Silver Ticket with `Domain Admins` inside works, as long as PAC validation is off.

## Cached credentials

Hashes are stored in the **Local Security Authority Subsystem Service** (`LSASS`) memory.

```powershell
.\mimikatz.exe
privilege::debug                  # engage SeDebugPrivilege
sekurlsa::logonpasswords          # hashes of logged-on users, including remote logons
sekurlsa::tickets                 # Kerberos tickets in memory
```

> Needs SYSTEM or local administrator. See [[OSCP/TTP/🗄️ Active Directory/Credential Access/LSASS|LSASS]] for the full set of dump methods.

## AD CS

**Active Directory Certificate Services** exchanges digital certificates between authenticated users and trusted resources. If the server is a **Certification Authority (CA)**, it can issue and revoke certificates.

Certificates can be marked with a **non-exportable private key**. Mimikatz can still use them:

```powershell
crypto::capi
crypto::cng
```

> ADCS abuse (ESC1-ESC8, Shadow Credentials) is one of the highest-yield paths in a real domain: a single misconfigured template is Domain Admin in one request. Enumerate it in the first pass, not as a last resort. See [[OSCP/TTP/🗄️ Active Directory/Playbook|Assumed Breach]] for the enumeration command.

## LDAP and AD structure

### Organizational Units

An **OU** is a container used to store objects in the domain, like a folder in a file system. All AD objects have attributes. The DC is the hub: it stores OUs, objects and their attributes.

> Targets: high-privileged groups, Domain Admins, Enterprise Admins.

### LDAP

**Lightweight Directory Access Protocol**: the protocol used to talk to AD. It is not exclusive to AD.

```text
LDAP://HostName[:PortNumber][/DistinguishedName]
```

| Part | Meaning |
| --- | --- |
| `HostName` | the domain, e.g. `corp.com` |
| `PortNumber` | optional, only if not the default (389, or 636 for LDAPS) |
| `DistinguishedName` | the path of the object inside the directory |

A domain can have multiple DCs. The **Primary Domain Controller (PDC)** holds the `PdcRoleOwner` property, and there is only one per domain. Query the PDC for the most up-to-date data.

### Distinguished Name

The DN is read from right to left:

```text
CN=Stephanie,CN=Users,DC=corp,DC=com
```

| Component | Meaning |
| --- | --- |
| `DC` | Domain Component, the top of the LDAP tree |
| `CN` | Common Name, the identifier of an object |
| `OU` | Organizational Unit, a container |

> `DC=corp,DC=com` is the base DN of the domain. Every query starts from there.

## Related

- [[OSCP/TTP/🗄️ Active Directory/Playbook|Assumed Breach]] — the playbook
- [[OSCP/TTP/🗄️ Active Directory/Credential Access/Kerberoasting|Kerberoasting]]
- [[AS-REP Roasting|AS-REP Roasting]]
- [[DCSync|DCSync]]
- [[Silver Ticket|Silver Ticket]]
- [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/Golden Ticket|Golden Ticket]]
