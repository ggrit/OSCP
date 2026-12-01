# snmpwalk

## Query the OID tree

```shell
snmpwalk -v2c -c public <ip>                      # whole tree
snmpwalk -v2c -c public <ip> 1.3.6.1.2.1.1        # single subtree
snmpwalk -v2c -c public -Oa <ip>                  # hex → ASCII
snmpwalk -v1 -c public <ip>                       # SNMPv1
```

## Useful subtrees

```shell
snmpwalk -v2c -c public <ip> 1.3.6.1.2.1.1        # system: sysDescr, sysName
snmpwalk -v2c -c public <ip> 1.3.6.1.2.1.25.4.2.1.2   # processes
snmpwalk -v2c -c public <ip> 1.3.6.1.2.1.25.6.3.1.2   # installed software
```

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/161,162-UDP SNMP/SNMP|SNMP]] — main note
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/161,162-UDP SNMP/SNMP Attacks|SNMP Attacks]]
