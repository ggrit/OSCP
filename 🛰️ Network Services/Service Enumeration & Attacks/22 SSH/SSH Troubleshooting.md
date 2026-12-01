# SSH Troubleshooting

## Common failures

| Message | Fix |
| --- | --- |
| `UNPROTECTED PRIVATE KEY FILE` | `chmod 600 id_rsa` |
| `Too many authentication failures` | `-o IdentitiesOnly=yes` |
| `Permission denied (publickey)` | Password auth off — need a key, not hydra |
| `Permission denied (password)` | Wrong user/pass, or lockout |
| Key works, wrong user | Try every user you have; the key is bound to `authorized_keys` |

## Useful options

```shell
ssh -v <user>@<ip>                        # verbose: see which auth methods are offered
ssh -o IdentitiesOnly=yes -i <key> <user>@<ip>   # use only this key
ssh -o PreferredAuthentications=password <user>@<ip>   # force password auth
ssh -p <port> <user>@<ip>                 # non-standard port
```

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/22 SSH/SSH|SSH]] — main note
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/22 SSH/SSH Attacks|SSH Attacks]]
