# POP3 — 110, 995

## Goal

Banner, capabilities, valid credentials, mailbox contents. A readable mailbox is loot, not a detail.

## Enumeration

### Footprinting

```shell
nmap <ip> -p 110,995 -sC -sV          # banner, capabilities, TLS cert
nmap <ip> -p 110,995 --script pop3*   # all pop3 scripts (ls $(locate nmap/scripts) | grep pop3)
```

### Interact

```shell
nc <ip> 110                           # plaintext
ncat <ip> 110
openssl s_client -connect <ip>:995 -crlf -quiet   # POP3S (implicit TLS)
openssl s_client -connect <ip>:110 -starttls pop3 # STARTTLS upgrade
curl -k 'pop3://<ip>' --user <user>:<pass> -v     # quick auth test
```

```text
USER <user>         # identify the user
PASS <pass>         # authenticate
STAT                # number of messages
LIST                # message numbers and sizes
RETR <id>           # download a message
DELE <id>           # mark a message for deletion
CAPA                # server capabilities
RSET                # undo deletions
QUIT                # close the session
```

### Local configuration (after foothold)

```shell
cat /etc/dovecot/conf.d/10-auth.conf      # auth settings
cat /etc/dovecot/conf.d/10-mail.conf      # mailbox location
```

## Attacks

Full list with commands: [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/110,995 POP3/POP3 Attacks|POP3 Attacks]].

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
Test-NetConnection -Port 110 <ip>
```

## Next

| Finding | Go to |
| --- | --- |
| Valid credentials | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index\|Password Attacks]] |
| Mailbox contents | credentials, internal hostnames, attachments |
| Weak TLS | report finding |

## Seen in

- **MAIL** (Challenge Lab 2 - Relia) — 110/tcp `hMailServer pop3d`, capabilities `UIDL TOP USER`. [[OSCP/Challange Labs/Challange 2 - Relia/Penetration Test/External/192.168.X.189 MAIL/Recon/Port Scan|Port Scan]]

  ```shell
  nmap <ip> -p 110 -sC -sV
  ```

- **MAILSRV1** (Assembling the Pieces) — 110/tcp `hMailServer pop3d`, capabilities `USER TOP UIDL`. [[OSCP/Assembling the Pieces/Beyond/MAILSRV1/Port Scan|Port Scan]]

  ```shell
  nmap <ip> -p 110 -sC -sV
  ```

- **Payday** (PG Linux) — 110/tcp and 995/tcp `Dovecot pop3d`, SSLv2 supported, expired 2008 cert. [[OSCP/Proving Grounds/Linux/Payday/Port Scan|Port Scan]]

  ```shell
  nmap <ip> -p 110,995 --script ssl-enum-ciphers
  ```

- **Snookums** (PG Linux) — 21/tcp `vsftpd 3.0.2` with anonymous login on the same host; POP3 not exposed. [[OSCP/Proving Grounds/Linux/Snookums/Port Scan|Port Scan]]

  ```shell
  nmap <ip> -p 110,995 -sV -sC
  ```
