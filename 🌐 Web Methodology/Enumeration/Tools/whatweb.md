# whatweb

Fingerprint a web server: CMS, framework, server version, headers.

## Basic

```shell
whatweb http://<ip>
whatweb -a 3 http://<ip>                  # aggressive: more plugins, more noise
whatweb -a 3 --log-brief=recon/whatweb.txt http://<ip>
```

## Useful flags

```text
-a <level>         aggression 1-4 (default 1)
-v                 verbose
--log-brief <file> one line per target
--log-json <file>  JSON output
--user-agent <ua>  custom user agent
```

## Related

- [[OSCP/TTP/🌐 Web Methodology/Enumeration/Fingerprinting|Fingerprinting]]
- [[CMS WordPress|CMS WordPress]]
