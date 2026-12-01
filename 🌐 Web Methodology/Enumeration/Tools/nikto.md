# nikto

## When

A web server is up and you want a quick list of known issues, dangerous files and outdated components before manual testing.

## Goal

Get low-hanging findings and version hints in one pass, then verify them by hand.

## Usage

```shell
nikto -h http://<ip>
nikto -h https://<ip> -ssl -k
nikto -h http://<ip> -p 8080,8443
nikto -h http://<ip> -Tuning 123bde
nikto -h http://<ip> -o recon/nikto.txt -Format txt
```

> `-Tuning` selects the test categories: `1` interesting files, `2` misconfiguration, `3` disclosure, `b` software identification, `d` injection, `e` remote retrieval. Without it, nikto runs everything and is noisy.

## Useful flags

```text
-h <host>          target, with scheme and port
-ssl               force SSL
-k                 disable certificate checks
-p <ports>         multiple ports
-Tuning <string>   test categories
-o <file>          output file
-Format txt|html   output format
-useproxy <url>    send through Burp
```

> Nikto is noisy and often wrong: every finding needs manual confirmation. Use it for ideas, not as proof.

## Next

| Finding | Go to |
| --- | --- |
| Interesting path | [[OSCP/TTP/🌐 Web Methodology/Enumeration/Directory & Files\|Directory & Files]] |
| Version | [[OSCP/TTP/🌐 Web Methodology/Enumeration/Find Exploit\|Find Exploit]] |
| CMS detected | [[OSCP/TTP/🌐 Web Methodology/Enumeration/CMS WordPress\|CMS WordPress]] |

## Related

- [[OSCP/TTP/🌐 Web Methodology/Enumeration/Fingerprinting|Fingerprinting]]
- [[OSCP/TTP/🌐 Web Methodology/Enumeration/Tools/whatweb|whatweb]]
