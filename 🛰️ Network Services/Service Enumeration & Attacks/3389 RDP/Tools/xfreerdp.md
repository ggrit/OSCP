# xfreerdp

## Connect

```shell
xfreerdp /v:<ip> /u:<user> /p:'<pass>' /d:<domain> /cert:ignore
xfreerdp /v:<ip>:<port> /u:<user> /p:'<pass>' /cert:ignore
xfreerdp /v:<ip> /u:<user> /cert:ignore          # ask password interactively (not in shell history)
xfreerdp /v:<ip> /u:<user> /p:'<pass>' /d:<domain> /cert:ignore +clipboard /drive:share,/tmp/share /size:1600x900
```

## Pass the Hash

```shell
xfreerdp /v:<ip> /u:<user> /pth:<nthash> /cert:ignore
```

> Needs **Restricted Admin** mode enabled on the target. If it is disabled, enable it from an admin shell:
> `reg add HKLM\System\CurrentControlSet\Control\Lsa /t REG_DWORD /v DisableRestrictedAdmin /d 0x0 /f`

## Useful flags

```text
/drive:share,/tmp/share   # local folder mounted on the target as \\tsclient\share
+clipboard                # shared clipboard
/dynamic-resolution       # resizable window
/size:1600x900            # fixed window size
/f                        # fullscreen
/admin                    # admin (console) session
/sec:nla|tls|rdp          # force the security layer (rdp for legacy targets)
/kbd:layout:0x410         # Italian keyboard
+auto-reconnect           # reconnect on connection drop
/cert:ignore              # skip the certificate warning
```

## Common errors

| Message | Fix |
| --- | --- |
| `ERRCONNECT_CONNECT_TRANSPORT_FAILED` | wrong port, or RDP filtered |
| `ERRCONNECT_LOGON_FAILURE` | wrong user/password/domain |
| `ERRCONNECT_SECURITY_FAILURE` | try `/sec:tls` or `/sec:rdp` |
| certificate warning | add `/cert:ignore` |
| `Account restrictions are preventing this user from signing in` | user not in Remote Desktop Users |

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3389 RDP/RDP|RDP]] — main note
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3389 RDP/RDP Attacks|RDP Attacks]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3389 RDP/Tools/Remmina|Remmina]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3389 RDP/Tools/Rdesktop|Rdesktop]]
