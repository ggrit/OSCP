# braa

## Fast OID enumeration

```shell
braa <community>@<ip>:.1.3.6.*                    # walk a subtree
braa <community>@<ip>:1.3.6.1.2.1.1.*             # system subtree
```

> Faster than `snmpwalk` on large ranges. Use it when you already know the community string.

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/161,162-UDP SNMP/SNMP|SNMP]] — main note
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/161,162-UDP SNMP/SNMP Attacks|SNMP Attacks]]
