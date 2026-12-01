# Rdesktop

## Connect

```shell
rdesktop <ip>[:<port>]
rdesktop -u <user> -p '<pass>' <ip>
rdesktop -u <user> -p '<pass>' -d <domain> <ip>
rdesktop -u <user> -p - <ip>              # ask password interactively (not in shell history)
```

## Display

```shell
rdesktop -u <user> -p '<pass>' -g 1600x900 <ip>   # window size
rdesktop -u <user> -p '<pass>' -g 90% <ip>        # % of screen
rdesktop -u <user> -p '<pass>' -f <ip>            # fullscreen (Ctrl+Alt+Enter to toggle)
```

## Keyboard

```shell
rdesktop -u <user> -p '<pass>' -k it <ip>         # layout (it, en-us, ...)
```

## Clipboard and shared folder

```shell
rdesktop -u <user> -p '<pass>' -r clipboard:CLIPBOARD <ip>
rdesktop -u <user> -p '<pass>' -r disk:share=/tmp/share <ip>   # mounted as \\tsclient\share
```

## Common errors

| Message | Fix |
| --- | --- |
| `ERROR: recv: Connection reset by peer` | target requires NLA — use xfreerdp |
| `ERROR: CredSSP required by server` | NLA only — use xfreerdp |
| `ERROR: connect: Connection refused` | wrong port, or RDP filtered |
| `ERROR: Failed to open display` | no X display — use xfreerdp with `/f` or a VNC session |

## Notes

- `rdesktop` is older than `xfreerdp`: depending on the version it can fail against targets that require NLA. In that case use [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3389 RDP/Tools/xfreerdp|xfreerdp]].
- Pass-the-hash (`/pth`) is only available in `xfreerdp`.

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3389 RDP/RDP|RDP]] — main note
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3389 RDP/RDP Attacks|RDP Attacks]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3389 RDP/Tools/xfreerdp|xfreerdp]]
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3389 RDP/Tools/Remmina|Remmina]]
