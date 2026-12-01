# IMAP — 143, 993

## Goal

Banner, capabilities, valid credentials, mailbox contents. A readable mailbox is loot, not a detail.

## Enumeration

### Footprinting

```shell
nmap <ip> -p 143,993 -sC -sV          # banner, capabilities, TLS cert
nmap <ip> -p 143,993 --script imap*   # all imap scripts (ls $(locate nmap/scripts) | grep imap)
```

### Interact

```shell
nc <ip> 143                           # plaintext
ncat <ip> 143
openssl s_client -connect <ip>:993 -crlf -quiet   # IMAPS (implicit TLS)
openssl s_client -connect <ip>:143 -starttls imap # STARTTLS upgrade
curl -k 'imaps://<ip>' --user <user>:<pass>       # quick auth test
curl -k 'imaps://<ip>' --user <user>:<pass> -v    # cert, banner, version
```

```text
1 LOGIN <user> <pass>       # authenticate
1 LIST "" *                 # list mailboxes
1 SELECT INBOX              # open a mailbox
1 FETCH <id> all            # read a message
1 FETCH <id> body[text]     # read the body only
1 LOGOUT                    # close the session
```

> Full command list: [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/143,993 IMAP/IMAP Commands|IMAP Commands]].

### Local configuration (after foothold)

```shell
cat /etc/dovecot/conf.d/10-auth.conf      # auth settings
cat /etc/dovecot/conf.d/10-mail.conf      # mailbox location
```

## Attacks

Full list with commands: [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/143,993 IMAP/IMAP Attacks|IMAP Attacks]].

| # | Attack | Dedicated note |
|---|--------|----------------|
| 1 | Credential reuse / password spraying | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index\|Password Attacks]] |
| 2 | Mailbox reading | — |
| 3 | Cleartext sniffing | — |
| 4 | Weak TLS | — |

## Dangerous Settings

```shell
auth_debug              # enables all authentication debug logging
auth_debug_passwords    # logs the submitted passwords and scheme
auth_verbose            # logs unsuccessful authentication attempts and reasons
auth_verbose_passwords  # passwords used for auth are logged (may be truncated)
auth_anonymous_username # username used when logging in with ANONYMOUS SASL
```

## From Windows

```powershell
Test-NetConnection -Port 143 <ip>
```

## Next

| Finding | Go to |
| --- | --- |
| Valid credentials | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index\|Password Attacks]] |
| Mailbox contents | credentials, internal hostnames, attachments |
| Weak TLS | report finding |

## Seen in

- **MAIL** (Challenge Lab 2 - Relia) — 143/tcp `hMailServer imapd`. [[OSCP/Challange Labs/Challange 2 - Relia/Penetration Test/External/192.168.X.189 MAIL/Recon/Port Scan|Port Scan]]

  ```shell
  nmap <ip> -p 143 -sC -sV
  ```

- **MAILSRV1** (Assembling the Pieces) — 143/tcp `hMailServer imapd`. [[OSCP/Assembling the Pieces/Beyond/MAILSRV1/Port Scan|Port Scan]]

  ```shell
  nmap <ip> -p 143 -sC -sV
  ```

- **Payday** (PG Linux) — 143/tcp and 993/tcp `Dovecot imapd`, SSLv2 supported. [[OSCP/Proving Grounds/Linux/Payday/Port Scan|Port Scan]]

  ```shell
  nmap <ip> -p 143,993 --script ssl-enum-ciphers
  ```

- **MAIL** (Challenge Lab 2 - Relia) — 143/tcp `hMailServer imapd`, same host as the open relay. [[OSCP/Challange Labs/Challange 2 - Relia/Penetration Test/External/192.168.X.189 MAIL/Recon/Port Scan|Port Scan]]

  ```shell
  nmap <ip> -p 143 -sV -sC
  ```
