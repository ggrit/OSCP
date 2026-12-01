# kerbrute

**Enumerate users and spray passwords through Kerberos**, which is quieter than SMB and often not rate-limited the same way.

## Usage

```shell
kerbrute userenum -d <domain> --dc <dc-ip> users.txt
```

> Tests each username with an AS-REQ. A valid user returns `VALID USERNAME`; a non-existent one returns `USER_NOT_FOUND`. No credentials needed.

```shell
kerbrute passwordspray -d <domain> --dc <dc-ip> users.txt '<password>'
```

> One password against the whole list. Check the lockout policy first: `nxc smb <dc> --pass-pol`.

```shell
kerbrute bruteuser -d <domain> --dc <dc-ip> <wordlist> <user>
kerbrute bruteforce -d <domain> --dc <dc-ip> <userlist> <passlist>
```

> `bruteuser` attacks one account with many passwords, `bruteforce` combines both lists. Both are noisy and risk lockout: use them only when the policy allows it.

## Useful flags

```text
-d <domain>        domain name
--dc <ip>          domain controller
-o <file>          output file
-v                 verbose
--delay <ms>       delay between attempts
--safe             stop on the first lockout warning
```

> `--safe` is worth using on the exam: it stops before locking accounts.

## Next

| Finding | Go to |
| --- | --- |
| Valid usernames | spray them, or check for AS-REP roastable accounts |
| Valid credential | `nxc smb <range>` to find where it is admin |
| Pre-auth disabled | [[AS-REP Roasting\|AS-REP Roasting]] |
| Lockout policy | [[Password Spraying\|Password Spraying]] |

## Related

- [[Password Spraying|Password Spraying]]
- [[OSCP/TTP/🗄️ Active Directory/Enumeration/Index|Enumeration]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/Tools/NetExec|nxc]]

## References

- https://github.com/ropnop/kerbrute
