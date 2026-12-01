# IMAP Commands

```text
1 LOGIN <user> <pass>       # authenticate
1 LIST "" *                 # list all mailboxes
1 LSUB "" *                 # list subscribed mailboxes
1 SELECT INBOX              # open a mailbox
1 FETCH <id> all            # read a message
1 FETCH <id> body[text]     # read the body only
1 CREATE "INBOX"            # create a mailbox
1 DELETE "INBOX"            # delete a mailbox
1 RENAME "ToRead" "Important"   # rename a mailbox
1 CLOSE                     # expunge deleted messages
1 LOGOUT                    # close the session
```

> Every command is prefixed with a tag (`1`). The server answers `1 OK`, `1 NO` or `1 BAD`.

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/143,993 IMAP/IMAP|IMAP]] — main note
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/143,993 IMAP/IMAP Attacks|IMAP Attacks]]
