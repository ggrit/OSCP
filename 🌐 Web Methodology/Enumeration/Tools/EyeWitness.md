# EyeWitness

## When

You have a list of hosts or URLs from a scan and need to see what each one is, without opening them one by one.

## Goal

Take a screenshot of every web service, so you can spot the admin panel, the login form or the default page at a glance.

## Usage

```shell
eyewitness --web -f urls.txt -d recon/eyewitness
```

```shell
# from an nmap XML
eyewitness --web -x recon/scan.xml -d recon/eyewitness
```

```shell
# single target
eyewitness --web -u http://<ip> -d recon/eyewitness
```

> `-f` takes a file with one URL per line, `-x` reads an nmap XML and extracts the web ports automatically. `-d` is the output directory.

## Useful flags

```text
--web              web mode (default)
-f <file>          file with URLs
-x <nmap.xml>      parse an nmap XML
-u <url>           single URL
-d <dir>           output directory
--timeout <n>      per-page timeout in seconds
--threads <n>      parallel requests
--resolve          resolve hostnames before the request
--no-prompt        never ask for input
```

> The report is an HTML file in the output directory: open it and sort by title or by status code. It is the fastest way to triage 20 hosts.

## Next

| Finding | Go to |
| --- | --- |
| Login form | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Authentication & Access Control\|Authentication & Access Control]] |
| Admin panel | try default credentials |
| Known app | [[OSCP/TTP/🌐 Web Methodology/Enumeration/Fingerprinting\|Fingerprinting]] |
| Upload form | [[OSCP/TTP/🌐 Web Methodology/Exploitation/File Upload\|File Upload]] |

## Related

- [[OSCP/TTP/🌐 Web Methodology/Enumeration/Fingerprinting|Fingerprinting]]
- [[OSCP/TTP/🌐 Web Methodology/Enumeration/Tools/whatweb|whatweb]]
- [[OSCP/TTP/🌐 Web Methodology/Enumeration/Tools/nikto|nikto]]
