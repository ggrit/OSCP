# IMAP Attacks

## Overview

| # | Attack | Needs | Result |
|---|--------|-------|--------|
| 1 | Credential reuse / password spraying | creds from other services | mailbox access |
| 2 | Mailbox reading | valid creds | emails, attachments, internal info |
| 3 | Cleartext sniffing | network position | credentials |
| 4 | Weak TLS | old server | finding, possible downgrade |

## 1. Credential reuse / password spraying

IMAP has no user enumeration by default, but a valid pair from another service (SMB, web, LDAP) often works.

```shell
curl -k 'imaps://<ip>' --user <user>:<pass> -v
```

```shell
nxc imap <ip> -u <user.list> -p '<password>' --continue-on-success
```

## 2. Mailbox reading

Once authenticated, read the mailbox: emails often contain credentials, internal hostnames, or attachments.

```shell
nc <ip> 143
1 LOGIN <user> <pass>
1 LIST "" *
1 SELECT INBOX
1 FETCH 1 all
1 LOGOUT
```

## 3. Cleartext sniffing

Port 143 sends `LOGIN` in clear. From a pivot you already control, passive capture can reveal credentials.

```shell
tcpdump -i <iface> -A 'tcp port 143'
```

> Passive capture only. Active network attacks (ARP spoofing, MITM) are prohibited on the OSCP+ exam.

## 4. Weak TLS

Port 993 with old Dovecot/OpenSSL often supports SSLv2/SSLv3. Useful as a finding, and sometimes for downgrade.

```shell
nmap <ip> -p 993 --script ssl-enum-ciphers
```

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/143,993 IMAP/IMAP|IMAP]] — main note
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/143,993 IMAP/IMAP Commands|IMAP Commands]]
- [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index|Index]]
