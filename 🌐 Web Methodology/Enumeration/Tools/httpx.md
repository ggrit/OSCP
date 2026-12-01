# httpx

## When

You have a list of hosts or subdomains and need to know which ones serve HTTP, on which port, with which title and technology.

## Goal

Probe many targets at once and keep only the live web services, with status code, title and server.

## Usage

```shell
httpx -l hosts.txt -o recon/httpx.txt
httpx -l hosts.txt -ports 80,443,8080,8443 -title -status-code -tech-detect
```

```shell
# from a single host, all common web ports
httpx -u <ip> -ports 80,443,8000,8080,8443,3000 -title -status-code
```

```shell
# subdomain enumeration piped in
subfinder -d <domain> -silent | httpx -silent -title -status-code -tech-detect
```

> `-l` reads a file, `-u` a single target. `-silent` prints only the results, which makes it usable in a pipe.

## Useful flags

```text
-l <file>          list of targets
-u <target>        single target
-p / -ports        ports to probe
-title             page title
-status-code       HTTP status
-tech-detect       technology fingerprint
-web-server        server header
-location          redirect target
-follow-redirects  follow 3xx
-tls-grab          certificate details
-o <file>          output file
-silent            results only
```

> `-tech-detect` uses the same signatures as wappalyzer: it is a fast first pass, not a replacement for manual fingerprinting.

## Next

| Finding | Go to |
| --- | --- |
| Live web service | [[OSCP/TTP/🌐 Web Methodology/Enumeration/Fingerprinting\|Fingerprinting]] |
| Interesting title | open it, then [[OSCP/TTP/🌐 Web Methodology/Enumeration/Directory & Files\|Directory & Files]] |
| Technology detected | [[OSCP/TTP/🌐 Web Methodology/Enumeration/Find Exploit\|Find Exploit]] |
| Many hosts | [[OSCP/TTP/🌐 Web Methodology/Enumeration/Tools/EyeWitness\|EyeWitness]] |

## Related

- [[OSCP/TTP/🌐 Web Methodology/Enumeration/Tools/whatweb|whatweb]]
- [[OSCP/TTP/🌐 Web Methodology/Enumeration/Tools/nikto|nikto]]
- [[OSCP/TTP/🌐 Web Methodology/Enumeration/Index|Enumeration Procedure]]
