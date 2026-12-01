# SMTP — 25, 465, 587

## Goal

Banner, open relay, users via VRFY/EXPN/RCPT TO. A valid user list is loot, not a detail.

## Enumeration

### Footprinting

```shell
nmap <ip> -p 25,465,587 -sV -sC           # banner, commands, TLS
nmap <ip> -p 25,465,587 --script smtp*    # all smtp scripts (ls $(locate nmap/scripts) | grep smtp)
nmap <ip> -p 25 --script smtp-open-relay -v
nmap <ip> -p 25 --script smtp-open-relay,smtp-commands,smtp-enum-users
```

### Interact

```shell
nc -nv <ip> 25
telnet <ip> 25                            # start with HELO or EHLO
openssl s_client -connect <ip>:465        # SMTPS (implicit TLS)
openssl s_client -connect <ip>:587 -starttls smtp   # submission (STARTTLS)
```

```text
EHLO <name>         # start the session, list extensions
AUTH PLAIN          # authenticate
MAIL FROM:<addr>    # sender
RCPT TO:<addr>      # recipient
DATA                # start the message body, end with a line containing only "."
RSET                # abort the transaction, keep the connection
VRFY <user>         # check if a mailbox exists
EXPN <list>         # expand a mailing list
NOOP                # keep the connection alive
QUIT                # close the session
```

### User enumeration

```shell
smtp-user-enum -M VRFY -u <user> -t <ip>
smtp-user-enum -M RCPT -U <user.list> -t <ip>
nmap <ip> -p 25 --script smtp-enum-users
msfconsole -q -x "use auxiliary/scanner/smtp/smtp_enum; set RHOSTS <ip>; run"
```

> `VRFY` is often disabled or lies. `RCPT TO` is more reliable but slower.

### Local configuration (after foothold)

```shell
cat /etc/postfix/main.cf | grep -v "#" | sed -r "/^\s*$/d"
```

## Attacks

Full list with commands: [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/25,465,587 SMTP/SMTP Attacks|SMTP Attacks]].

| # | Attack | Dedicated note |
|---|--------|----------------|
| 1 | Open relay | — |
| 2 | User enumeration | — |
| 3 | Phishing through the server | [[OSCP/Assembling the Pieces/Beyond/Phishing\|Phishing]] |
| 4 | Version exploits | — |

## Dangerous Settings

```shell
# Open relay configuration
mynetworks = 0.0.0.0/0     # anyone can relay mail through the server
# With this setting the server can send fake emails
# Another possibility is to spoof the sender and read the reply
```

## From Windows

```powershell
Test-NetConnection -Port 25 <ip>
dism /online /Enable-Feature /FeatureName:TelnetClient
telnet <ip> 25
```

## Next

| Finding | Go to |
| --- | --- |
| Valid users | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index\|Password Attacks]] · spray against SSH/WinRM |
| Open relay | report finding, rarely a foothold |
| Version | `searchsploit <server> <version>` |

## Seen in

- **MAIL** (Challenge Lab 2 - Relia) — hMailServer on 25/587, open relay (8/16) and user enumeration. [[OSCP/Challange Labs/Challange 2 - Relia/Penetration Test/External/192.168.X.189 MAIL/Recon/Recon|Recon]]

  ```shell
  nmap <ip> -p 25,587 --script smtp-open-relay,smtp-commands,smtp-enum-users
  ```

- **MAILSRV1** (Assembling the Pieces) — hMailServer on 25/587, used as authenticated relay for phishing. [[OSCP/Assembling the Pieces/Beyond/MAILSRV1/Port Scan|Port Scan]]

  ```shell
  swaks -t <victim@domain> --from <sender@domain> --attach @config.Library-ms --server <ip> --body @body.txt --header "Subject: Staging Script" --suppress-data -ap
  ```

  > Attachment chain: [[OSCP/TTP/🧩 Pre-exploitation/Client-side Attacks/Abusing Windows Library Files|Abusing Windows Library Files]]

- **ClamAV** (PG Linux) — Sendmail 8.13.4 on 25, open relay (13/16). [[OSCP/Proving Grounds/Linux/ClamAV/SMTP|SMTP]]

  ```shell
  nmap <ip> -p 25 --script "smtp*"
  ```

- **Walla** (PG Linux) — Postfix on 25 with `VRFY` enabled, user enumeration with `smtp-user-enum`. [[OSCP/Proving Grounds/Linux/Walla/SMTP|SMTP]]

  ```shell
  smtp-user-enum -M VRFY -U <user.list> -t <ip>
  ```

- **Bratarina** (PG Linux) — OpenSMTPD 2.0.0 on 25. [[OSCP/Proving Grounds/Linux/Bratarina/Port Scanning|Port Scanning]]

  ```shell
  nmap <ip> -p 25 -sV -sC
  ```

- **WK01** (Challenge Lab 2 - Relia) — hMailServer used as authenticated relay for the phishing email. [[OSCP/Challange Labs/Challange 2 - Relia/Penetration Test/Internal/172.16.X.14 WK01/Exploit/Phishing Mail|Phishing Mail]]

  ```shell
  swaks -t <victim@domain> --from <sender@domain> --attach @config.Library-ms --server <ip> --body @body.txt --suppress-data -ap
  ```

  > Attachment chain: [[OSCP/TTP/🧩 Pre-exploitation/Client-side Attacks/Abusing Windows Library Files|Abusing Windows Library Files]]
