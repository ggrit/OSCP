# Remmina

## Connect

```shell
remmina -c rdp://<user>@<ip>[:<port>]
remmina -c <file>.remmina                 # saved profile
```

## GUI profile settings

```text
Protocol: RDP
Server: <ip>[:<port>]
Username / Password / Domain
Resolution: "Use client resolution" or a custom size
Share folder: maps a local folder on the target (\\tsclient\...)
Security protocol negotiation: Automatic, or NLA / TLS / RDP if the connection fails
Ignore certificate: skip the certificate warning (like /cert:ignore in xfreerdp)
```

## Useful options

```text
Admin session: enable "Console" in the advanced settings
Clipboard: enabled by default, toggle in the profile
Reconnect: "Reconnect automatically" in the profile
```

## Common errors

| Message | Fix |
| --- | --- |
| `Unable to connect to RDP server` | wrong port, or RDP filtered |
| `Authentication failure` | wrong user/password/domain |
| certificate warning | enable "Ignore certificate" |
| connection drops after login | try NLA or TLS explicitly |

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3389 RDP/RDP|RDP]] — main note
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3389 RDP/RDP Attacks|RDP Attacks]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3389 RDP/Tools/xfreerdp|xfreerdp]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3389 RDP/Tools/Rdesktop|Rdesktop]]
