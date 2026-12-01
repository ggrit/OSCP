# arjun

## When

A page takes parameters but you only know one or two, and you suspect hidden ones (`?debug=`, `?admin=`, `?file=`).

## Goal

Discover hidden GET/POST/JSON parameters, then test them with the techniques in `Exploitation/`.

## Usage

```shell
arjun -u http://<ip>/page
arjun -u http://<ip>/page -m POST
arjun -u http://<ip>/page -m JSON
arjun -u http://<ip>/api -m POST --headers "Content-Type: application/json"
```

```shell
arjun -u http://<ip>/page -w <wordlist>
arjun -u http://<ip>/page -t 10 -oJ recon/arjun.json
```

> Default method is GET. `-m POST` sends form data, `-m JSON` sends a JSON body. `-t` sets threads; keep it low on fragile apps.

## Useful flags

```text
-u <url>           target
-m GET|POST|JSON   HTTP method
-w <wordlist>      custom parameter wordlist
-t <n>             threads
-oJ <file>         JSON output
--headers <h>      extra headers, e.g. cookies
--stable           slower but fewer false positives
```

> Arjun compares responses with and without each parameter. A parameter that changes the response length or status is reported: verify it by hand before trusting it.

## Next

| Finding | Go to |
| --- | --- |
| `file=`, `page=`, `include=` | [[OSCP/TTP/🌐 Web Methodology/Exploitation/File Inclusion\|File Inclusion]] |
| `url=`, `webhook=` | [[OSCP/TTP/🌐 Web Methodology/Exploitation/SSRF\|SSRF]] |
| `id=`, `search=` | [[OSCP/TTP/🌐 Web Methodology/Exploitation/SQL Injection/SQL Injection\|SQL Injection]] |
| Reflected parameter | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Cross-Site Scripting\|Cross-Site Scripting]] |

## Related

- [[OSCP/TTP/🌐 Web Methodology/Enumeration/Tools/ffuf|ffuf]]
- [[OSCP/TTP/🌐 Web Methodology/Enumeration/Index|Enumeration Procedure]]
