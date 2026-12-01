# dig

## Basic queries

```shell
dig <domain>                              # A record
dig <domain> @<dns-ip>                    # query a specific server
dig +short <domain>                       # only the answer
dig -x <ip>                               # reverse lookup (PTR)
```

## Record types

```shell
dig any <domain> @<dns-ip>                # all records (may hide some)
dig ns <domain> @<dns-ip>                 # nameservers
dig soa <domain> @<dns-ip>                # admin email, serial, refresh
dig mx <domain> @<dns-ip>                 # mail servers
dig txt <domain> @<dns-ip>                # SPF, DKIM, verification tokens
dig srv _ldap._tcp.dc._msdcs.<domain> @<dns-ip>   # AD domain controllers
```

## Zone transfer and version

```shell
dig axfr <domain> @<dns-ip>               # AXFR zone transfer
dig CH TXT version.bind <dns-ip>          # BIND version
```

## Useful flags

```shell
+short          # answer only
+noall +answer  # answer section only
+trace          # follow the delegation chain
+norecurse      # ask the server without recursion
```

> `@<dns-ip>` forces the query to a specific server. Without it, `dig` uses the resolver in `/etc/resolv.conf`.

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/53 DNS/DNS|DNS]] — main note
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/53 DNS/DNS Attacks|DNS Attacks]]
