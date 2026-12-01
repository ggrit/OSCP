# onesixtyone

## Community string bruteforce

```shell
onesixtyone -c /usr/share/seclists/Discovery/SNMP/common-snmp-community-strings.txt <ip>
onesixtyone -c <wordlist> -i <hosts.txt>          # multiple hosts
```

> Fast, but only tests community strings. Use `snmpwalk` afterwards to read the tree.

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/161,162-UDP SNMP/SNMP|SNMP]] — main note
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/161,162-UDP SNMP/SNMP Attacks|SNMP Attacks]]
