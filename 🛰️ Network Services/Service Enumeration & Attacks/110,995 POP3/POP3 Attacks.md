# POP3 Attacks

## Overview

| # | Attack | Needs | Result |
|---|--------|-------|--------|
| 1 | Credential reuse / password spraying | creds from other services | mailbox access |
| 2 | Mailbox reading | valid creds | emails, attachments, internal info |
| 3 | Cleartext sniffing | network position | credentials |
| 4 | Weak TLS | old server | finding, possible downgrade |

## 1. Credential reuse / password spraying

POP3 has no user enumeration by default, but a valid pair from another service (SMB, web, LDAP) often works. Test it with `curl` or `nc`.

```shell
curl -k 'pop3://<ip>' --user <user>:<pass> -v
```

```shell
nxc pop3 <ip> -u <user.list> -p '<password>' --continue-on-success
```

## 2. Mailbox reading

Once authenticated, read the mailbox: emails often contain credentials, internal hostnames, or attachments.

```shell
nc <ip> 110
USER <user>
PASS <pass>
LIST
RETR 1
```

## 3. Cleartext sniffing

Port 110 sends `USER`/`PASS` in clear. From a pivot you already control, passive capture can reveal credentials.

```shell
tcpdump -i <iface> -A 'tcp port 110'
```

> Passive capture only. Active network attacks (ARP spoofing, MITM) are prohibited on the OSCP+ exam.

## 4. Weak TLS

Port 995 with old Dovecot/OpenSSL often supports SSLv2/SSLv3. Useful as a finding, and sometimes for downgrade.

```shell
nmap <ip> -p 995 --script ssl-enum-ciphers
```

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/110,995 POP3/POP3|POP3]] — main note
- [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index|Index]]
