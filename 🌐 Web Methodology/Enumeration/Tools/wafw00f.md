# wafw00f

## When

Requests behave strangely: 403 on payloads that should work, different responses for the same path, or a page that looks like a block page.

## Goal

Identify the WAF in front of the application, so you know which payloads are likely filtered and which encoding to try.

## Usage

```shell
wafw00f http://<ip>
wafw00f -a http://<ip>
wafw00f -l
```

> `-a` tests every signature instead of stopping at the first match. `-l` lists the supported WAFs.

```shell
wafw00f http://<ip> -o recon/waf.txt
```

## Useful flags

```text
-a          test all signatures
-l          list supported WAFs
-o <file>   write the result
-v          verbose
```

> A detected WAF changes the approach, not the target: try case variation, URL encoding, comment insertion, or a different parameter. It does not mean the vulnerability is absent.

## Next

| Finding | Go to |
| --- | --- |
| WAF detected | try encoding and case bypasses in the payload notes |
| 403 on every payload | [[OSCP/TTP/🌐 Web Methodology/Exploitation/HTTP Verb Tampering\|HTTP Verb Tampering]] |
| Block page only on some paths | [[OSCP/TTP/🌐 Web Methodology/Enumeration/Directory & Files\|Directory & Files]] |

## Related

- [[OSCP/TTP/🌐 Web Methodology/Enumeration/Fingerprinting|Fingerprinting]]
- [[OSCP/TTP/🌐 Web Methodology/Enumeration/Tools/whatweb|whatweb]]
